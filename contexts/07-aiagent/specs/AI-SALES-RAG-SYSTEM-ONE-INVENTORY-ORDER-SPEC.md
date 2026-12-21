# Spec & Status Report: AI Sales — System One, Hybrid RAG, Inventory Check & Order Draft

- **Status:** Draft (Pending Issue Creation & Approval)
- **Date:** 2026-12-21
- **Bounded Context:** `07-aiagent` (phối hợp `05-deal`, `02-channel`, `04-conversation`)
- **Related ADR:** [`architecture/adr/ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`](../../../architecture/adr/ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md)
- **Related Spec:** [`contexts/07-aiagent/clef-decision-engine-spec.md`](../clef-decision-engine-spec.md)
- **Reference Tenant:** Pin Nam Phương (`01c1c6cb-faff-4dec-a2f5-4c30f9d8d6ee`) trên `.251`

---

## 1. Xác Nhận Kiến Trúc: System One Có 2 Phần (Và Tách Với System Two)

Theo `ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`, kiến trúc AI bán hàng tách làm **2 tầng tư duy** (`System One` + `System Two`), trong đó **`System One`** (`Laya` ONNX trên server `105` + `Jev` shadow benchmark) đảm nhiệm **2 cổng quyết định (2 gates)** trong mỗi lượt hội thoại:

| Tầng | Thành phần | Vị trí triển khai | Vai trò chính |
|---|---|---|---|
| **System One — Cổng 1** | `Pre-RAG Intent / Handoff Router` (`Choice` / `Score` / `Noul`) | `105` (`10.40.96.3:8095`, ONNX `Laya`) | Phân loại ý định (hỏi pin / tồn kho / giá / đặt hàng / khiếu nại), quyết định `NeedRAG`, hoặc chuyển người thật (`HUMAN_TAKEN_OVER`). |
| **System One — Cổng 2** | `Post-Generation Grounding Judge` (`Noul` / `Score`) | `105` (`10.40.96.3:8095`, ONNX `Laya`) | Kiểm chứng câu trả lời của System Two so với dữ liệu RAG/SKU/tồn kho để chặn bịa giá, sai mã pin, sai chính sách (`shadow` → `active`). |
| **System Two** | `GOSO` (LLM Agent) | `251` (`omni-goso`) | Sinh câu trả lời tự nhiên bằng tiếng Việt từ Top-K chunks + Custom CSKH Rules + `CustomerContext` + kết quả Tool. |

> **Nguyên tắc an toàn:** System One **không bao giờ tự viết câu trả lời tự do** và **không bao giờ mở rộng quyền** vượt qua `TierEvaluator` (`Org -> Account -> Conversation`), `replygate`, hay cô lập `tenant_id`.

---

## 2. Tables Report: Hiện Trạng Thực Tế Trên `.251` (2026-12-21)

### 2.1. Bảng đánh giá hiện trạng từng hạng mục

| # | Hạng mục | Code (`omni-core`) | Runtime `.251` / `105` | Trạng thái | Bằng chứng đo trực tiếp |
|---|---|---|---|---|---|
| 1 | Webchat ingest → Debounce → `AutoReplyDispatcher` | Đã wire | Đang chạy | **LIVE** | Hội thoại `250f7cde-...` (`07:47:49` → flush `07:48:31` → `bot` reply `07:48:36`). |
| 2 | Cổng bật AI 3 tầng (`Org → Account → Conversation`) | Đã wire (`evaluator.go`) | Đang khóa mặc định | **CẦN CẤU HÌNH** | `ai_configs.auto_reply_all = f` (8/8 tenant); `channel_accounts.agent_auto_reply` của webchat `4731b3cf-...` = `NULL`. Hiện mới override riêng 1 hội thoại `250f7cde-...`. |
| 3 | System Two (`omni-goso`) | Đã wire (gRPC) | `Up 9 days (healthy)` | **LIVE** | `GenerateReply` trả `200` (`router9` / `max-thinking`, latency ~5.1s). |
| 4 | Hybrid RAG Injector (`RAGContextInjector`) | Đã wire (`wire_agent.go:175-176`) | Đang chạy ở mức tối thiểu | **PARTIAL** | `goso memory: recall candidates=0 injected=0`. |
| 5 | Sync Catalog vào KB (`kb_documents` / `kb_chunks`) | Có worker/route | Thiếu dữ liệu | **PARTIAL (13%)** | Pin Nam Phương có **`91` sản phẩm**, nhưng `kb_documents` mới có **`12` dòng** (`kb_chunks = 12`). `knowledge_documents = 0`, `ai_knowledge_configs = 0`. |
| 6 | Embedding Provider (Vector Search) | Có port `EmbeddingProvider` | Chưa set env | **FALLBACK YẾU** | Startup log: `embedding_model="lexical-only"` (không có semantic vector embedding). |
| 7 | System One — Cổng 1 (Intent / Handoff Router) | Có interface `SystemOneDecider` | Chưa deploy `Laya` trên `105`, chưa set env | **MOCK / SHADOW** | Startup log: `system_one_provider="mock"`, `system_one_mode="shadow"`. |
| 8 | System One — Cổng 2 (Grounding Judge) | Có hook log audit | Chưa chạy thật | **MOCK / SHADOW** | Chưa có dữ liệu decision audit thật để chuyển `shadow` → `active`. |
| 9 | Tool tra cứu sản phẩm / giá theo SKU | Chưa có trong `aiagent/interfaces/mcp` | `ai_agent_tools = 0` | **MISSING** | MCP provider hiện mới có `search_guide`, `search_kb`, `list_agents_providers`, `get_company_profile`. |
| 10 | Tool check tồn kho thực tế (`inventory`/`stock`) | Chưa có | `ai_agent_tools = 0` | **MISSING** | Bot chưa đọc được `stock_quantity` / trạng thái còn hàng khi khách hỏi. |
| 11 | Tool lên đơn hàng (`create_order_draft`) | Chưa có | `ai_agent_tools = 0` | **MISSING** | Bot chưa tạo được đơn nháp / đơn chờ xác nhận từ hội thoại chat. |
| 12 | Upload tài liệu KB (`.xlsx`, `.docx`, `.pdf`, `.md`) & Golden Q&A | Theo Phase 3 ADR | Chưa có dữ liệu | **PENDING** | `ai_guide_documents = 4`, `ai_guide_chunks = 5` (chỉ có hướng dẫn hệ thống). |

---

### 2.2. Bảng kế hoạch cần làm & thứ tự ưu tiên

| Phase | Hạng mục cần làm | Server / Repo | Hành động cụ thể | Kết quả đầu ra (Exit Criteria) | Ưu tiên |
|---|---|---|---|---|---|
| **P0** | Bật auto-reply cấp kênh cho webchat Pin Nam Phương | `.251` DB / UI | Set `channel_accounts.agent_auto_reply = true` cho `4731b3cf-8840-458f-a66b-d503735d7f9b` (giữ nguyên Zalo `Nhân Đoàn = false`). | Khách webchat mới tự được AI trả lời không cần override từng hội thoại. | **P0 (Ngay)** |
| **P1** | Bật **Hybrid RAG thật** + sync đủ 91/91 sản phẩm | `105` + `omni-core` | 1. Xác nhận `pgvector` + extensions trên `105`.<br>2. Set env `EMBEDDING_*` (API provider, lưu `embedding_model` + `embedding_dim`).<br>3. Trigger re-sync toàn bộ `91` sản phẩm vào `kb_documents`/`kb_chunks`.<br>4. Nhập CSKH Profile & Rules (chính sách ship, VAT, đổi trả 1-1, giá sỉ). | `kb_documents >= 91` cho Pin Nam Phương; hỏi "pin remote điều hòa" trả đúng SKU + giá + link `/san-pham/{slug}`. | **P1 (Cao)** |
| **P2** | Triển khai **System One thật (2 cổng)** | `105` + `omni-core` | 1. Deploy `Laya` ONNX sidecar trên `10.40.96.3:8095` (`cpus: 1.5`, `mem_limit: 1536m`).<br>2. Set `SYSTEM_ONE_PROVIDER=laya`, chạy `shadow` 1–2 tuần thu audit log.<br>3. Đánh giá độ chính xác Cổng 1 (Intent/Handoff) và Cổng 2 (Grounding Judge) rồi mới bật `active`. | Log `decision_audit` có dữ liệu thật, không còn `provider=mock`; chặn hallucination giá/chính sách. | **P2 (Cao)** |
| **P3** | Tool **Tra cứu sản phẩm & Check tồn kho** (Read-only) | `omni-core` + `omni-goso` | Thêm MCP/gRPC tool `lookup_products` và `check_product_inventory` đọc từ `deal/catalog` & bảng tồn kho theo `tenant_id`. Wire vào `aiagent/interfaces/mcp` + `omni-goso`. | Bot trả đúng mã pin tương thích, đơn giá niêm yết, `stock_quantity` / còn hàng hay hết hàng theo thời gian thực. | **P1 (Cao)** |
| **P4** | Tool **Tạo đơn nháp (`create_order_draft`)** có guard | `omni-core` + `omni-goso` + `omni-web-next` | Thêm tool tạo đơn trạng thái `draft` / `pending_confirmation` khi đủ: Tên + SĐT (E.164) + Địa chỉ + danh sách `(product_id/sku, qty)`. Idempotency theo `conversation_id + message_id`. Notify staff duyệt trên CRM. | Bot lên đơn nháp an toàn, **không tự trừ kho / không tự chốt đơn**, nhân viên bấm duyệt 1 click. | **P2 (Trung bình)** |
| **P5** | Continuous Learning & Document Upload | `105` + `omni-core` + `omni-web-next` | Worker NSQ `kb.ingest.jobs` (`concurrency=1`) cho `.xlsx`/`.docx`/`.pdf`/`.md` + nút "Save to KB" (Golden Q&A) từ tin nhắn staff trên CRM. | Staff sửa câu trả lời / đẩy bảng giá Excel tự động cập nhật tri thức AI. | **P3** |

---

## 3. Đặc Tả Nhanh Các Tool Bán Hàng Cần Bổ Sung (P3 & P4)

### 3.1. `lookup_products` (Read-only)
- **Input:** `{ query: string, limit?: number (max 10), categorySlug?: string }`
- **Scope:** Bắt buộc lấy `tenant_id` từ ExecutionContext (tuyệt đối không nhận từ LLM). Chỉ trả sản phẩm `is_active = true` / hiển thị storefront.
- **Output:** `[{ id, sku, name, slug, url, price, salePrice, category, tags, shortSpec }]`

### 3.2. `check_product_inventory` (Read-only)
- **Input:** `{ productIds?: string[], skus?: string[] }` (tối đa 10 mã mỗi lượt).
- **Scope:** `tenant_id` từ ExecutionContext.
- **Output:** `[{ productId, sku, name, inStock: boolean, availableQty: number, unitPrice: number, updatedAt }]`
- **Lưu ý:** Nếu `availableQty == 0`, System Two phải báo hết hàng và gợi ý SKU tương đương từ `lookup_products` (nếu có), không được tự bịa thời gian về hàng nếu KB không ghi.

### 3.3. `create_order_draft` (Guarded Write)
- **Điều kiện bắt buộc trước khi LLM được phép gọi:**
  1. Khách đã xác nhận rõ **ý định mua** (System One Cổng 1: `intent = create_order`, confidence ≥ ngưỡng).
  2. Đã có đủ: `customerName`, `phone` (chuẩn E.164), `shippingAddress`, `items[]` (`sku`/`productId`, `quantity >= 1`).
  3. Toàn bộ `items` đã được gọi `check_product_inventory` trong cùng phiên để chốt đúng `unitPrice` (giá **tính lại từ DB server-side**, bỏ qua giá do LLM truyền vào).
- **Hành vi:**
  - Tạo đơn ở trạng thái **`draft` / `pending_confirmation`** (chưa trừ tồn kho vĩnh viễn, chưa gửi thông báo giao hàng).
  - Bắt buộc `idempotency_key = sha256(tenant_id, conversation_id, last_customer_message_id)` để chống tạo trùng đơn khi NSQ retry.
  - Gắn `source = 'ai_auto_reply'`, `conversation_id` vào metadata đơn hàng và bắn notification cho staff duyệt.

---

## 4. Guardrails & Bảo Mật

1. **Tenant Isolation:** Mọi truy vấn RAG (`kb_chunks`), catalog, inventory và order draft bắt buộc lọc `tenant_id` từ context đã xác thực — LLM không được truyền `tenant_id`.
2. **Server-side Price Authority:** Giá sản phẩm và tổng tiền đơn hàng luôn tính lại trực tiếp từ DB `deal/catalog`.
3. **Human-in-the-loop cho ghi dữ liệu:** Bot chỉ tạo `draft` / `pending_confirmation`; đơn thanh toán / giảm giá đặc biệt / xuất kho phải có nhân viên xác nhận (hoặc rule được admin mở tường minh sau này).
4. **Handoff an toàn:** Khi khách khiếu nại, đòi hoàn tiền, hỏi sỉ số lượng lớn vượt ngưỡng, hoặc độ tin cậy thấp → System One Cổng 1 chuyển `HUMAN_TAKEN_OVER` và thông báo staff.

---

## 5. Rủi Ro & Lưu Ý Vận Hành

- **Không đặt container AI/RAG/ONNX lên server `251`** (giữ `251` cho App & Realtime); toàn bộ `pgvector` và `Laya` ONNX đặt trên **`105` (`10.40.96.3`)** với giới hạn CPU/RAM cứng theo `ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`.
- **Giai đoạn chuyển tiếp `shadow` → `active`:** Chỉ bật `SYSTEM_ONE_MODE=active` sau khi thu đủ audit log thật và kiểm chứng tỷ lệ false-positive/false-negative trên chính hội thoại Pin Nam Phương.
