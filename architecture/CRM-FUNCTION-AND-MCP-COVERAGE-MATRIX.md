# Ma Trận Kiểm Toán Function & Độ Phủ MCP Toàn Hệ Thống (10 Bounded Contexts)

> **Mã tài liệu:** `AUDIT-CRM-MCP-COVERAGE-2026-12`  
> **Ngày đối soát:** 2026-12-06  
> **Nguồn đối chiếu:**  
> - `omni-core` nhánh `origin/staging` (quét thực tế tại `internal/<bc>/interfaces/http/` và `internal/<bc>/interfaces/grpc/`)  
> - `omni-web-next` nhánh `main` (`src/components/ai/`, `src/stores/copilot-store.ts`, `src/utils/copilot-action-engine.ts`)  
> - `omni-docs` nhánh `master` (commit nền `20962c91`, tổng hợp 10 BCs tại `contexts/`)  
> **Đặc tả kiến trúc đích:** [`../contexts/07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../contexts/07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (`SPEC-ARCH-MCP-FULL-001`)

---

## 1. Kết Luận Nhanh (Executive Summary)

1. **Về tài liệu Function / Nghiệp vụ (`omni-docs`):**
   - Toàn bộ **10 Bounded Contexts (`01-identity` → `10-content`)** đều đã có đủ 8 tài liệu nền (`README.md`, `business-spec.md`, `domain-spec.md`, `api-mapping.md`, `repository-port.md`, `usecases.md`, `workflows.md`, `test-matrix.md`), với tổng cộng **153 file `.md`** trong `contexts/01..10` (gồm 66 specs mở rộng ngoài bộ 8 chuẩn và 6 tài liệu `legacy-mapping`).
   - Ở góc độ nghiệp vụ & kiến trúc domain, tài liệu đã phủ **~85–90% chức năng** của CRM.
   - **Khoảng trống còn lại về function docs:** Tốc độ bổ sung API mới trên `omni-core` (`1,363 HTTP routes + 20 gRPC/Connect servers` trên `staging`) nhanh hơn tốc độ cập nhật `api-mapping.md` ở một số BC (`10-content` thiếu 10 admin CRUD routes `#2022`; `02-channel` mới bổ sung browser workers `#2028`–`#2031`; `03-customer/api-mapping.md` đang là file index 11 dòng trỏ sang `legacy-mapping/*`; `05-deal`, `06-marketing`, `09-storefront` cần giữ đồng bộ route mới).

2. **Về tầng MCP để AI Chat (GoSO) trên CRM tương tác toàn hệ thống:**
   - **Hiện trạng chỉ phủ < 1% tính năng CRM** và bị chia cắt thành **5 silo rời rạc** (chi tiết ở mục §3 dưới đây).
   - Giao diện CRM Chat (`omni-web-next`) chưa render được `tool_start`/`tool_result` và chưa có `CopilotProposalCard` bấm duyệt trực tiếp cho các action ghi rủi ro cao (`T2`).
   - Do đó bắt buộc xây dựng **Unified CRM MCP Server** (`SPEC-ARCH-MCP-FULL-001`) với **98 MCP tools**, **10 Resources (`crm://...`)** và **6 Prompts** trải đều trên toàn bộ **10 Bounded Contexts**, chạy song song qua **MCP HTTP (`POST /mcp/v1`)** và **Connect-RPC (`GOSOCRMConnectorService`)**.

---

## 2. Bảng Đối Soát Chi Tiết 10 Bounded Contexts

| BC | Package `omni-core` | HTTP Routes Thực Tế (`staging`) | gRPC / Connect Files | Tổng Docs `omni-docs` | Chênh Lệch Docs Function / `api-mapping.md` | MCP Tools Hiện Có (Thực Tế Code) | MCP Tools Quy Hoạch (`SPEC-ARCH-MCP-FULL-001`) | Tài Liệu BC |
|---|---|---:|---:|---:|---|---|---:|---|
| **01** | `internal/identity` | 151 | 1 | 9 | Đủ 8 file chuẩn + auto-provisioning; đã có phần bổ sung entitlements, user-quotas, vault-sync & privacy | **0 tools** | **8 tools** (`crm_identity_*`: `T0`: 7, `T1`: 1) | [`contexts/01-identity/`](../contexts/01-identity/README.md) |
| **02** | `internal/channel` | 270 | 2 | 30 | Rất sâu (Zalo/TG/WA/FB/LINE/Webchat/Camoufox); vừa cập nhật `api-mapping.md` thêm routes Camoufox `browser/*` (`#2028`–`#2031`) & LINE | **0 MCP Server tools** *(lưu ý `browser/mcp_port.go` chỉ là client gọi container Camoufox)* | **12 tools** (`crm_channel_*`: `T0`: 7, `T2`: 4, `T3_MASTER_ORG`: 1) | [`contexts/02-channel/`](../contexts/02-channel/README.md) |
| **03** | `internal/customer` | 197 | 2 | 14 | Nghiệp vụ đủ (Golden Record, RFM, Scoring, Appointments); `api-mapping.md` là index 11 dòng trỏ sang `legacy-mapping/*` | **3 tên rời** (`contact_search`, `zcrm.lookup_customer_lead`, `crm.add_contact_note` + `zcrm.update_lead_status`/`assign_staff`) | **13 tools** (`crm_customer_*`: `T0`: 7, `T1`: 5, `T2`: 1) | [`contexts/03-customer/`](../contexts/03-customer/README.md) |
| **04** | `internal/conversation` | 101 | 2 | 20 | Đầy đủ nhất hệ thống (10 specs + takeover, media, presets, forwarding, reactions, read receipts) | **3 tên rời** (`get_chat_history`, `crm.get_conversation_context`, `message_send`) | **11 tools** (`crm_conversation_*`: `T0`: 5, `T1`: 4, `T2`: 2) | [`contexts/04-conversation/`](../contexts/04-conversation/README.md) |
| **05** | `internal/deal` | 174 | 4 | 11 | Core & Inventory ERP sync đủ; `deal_approvals`, `contracts`, `order-platform` nằm ở ghi chú bổ sung `api-mapping.md` | **3 tên rời** (`crm.create_deal`, `zcrm.propose_quote`, `zcrm.create_crm_order`) | **12 tools** (`crm_deal_*`: `T0`: 6, `T2`: 6) | [`contexts/05-deal/`](../contexts/05-deal/README.md) |
| **06** | `internal/marketing` | 99 | 2 | 13 | Có 3 specs Camoufox Spy / Content Studio / UI rất chi tiết; cập nhật thêm routes `social/posts` trong `api-mapping.md` | **2 tools L1** (`marketing.create_automation_flow`, `marketing.enroll_contact_flow`) | **13 tools** (`crm_marketing_*`: `T0`: 6, `T1`: 3, `T2`: 3, `T1/T2`: 1) | [`contexts/06-marketing/`](../contexts/06-marketing/README.md) |
| **07** | `internal/aiagent` | 216 | 1 | 22 | Phủ Decision, Radar, Inbound Debounce, Copilot RAG, GoSO Bridge; bổ sung spec Unified MCP + cập nhật `POST /mcp/v1` & `copilot/proposals` | **1 tool** (`docs.search_guide`) + skeleton `tools/list` | **9 tools** (`crm_aiagent_*`: `T0`: 7, `T1`: 2) | [`contexts/07-aiagent/`](../contexts/07-aiagent/README.md) |
| **08** | `internal/serviceapi` | 80 | 2 | 12 | Đủ Analytics/Reports/SLA/HMAC/DLQ; cần chuyển 5 REST tools `/api/v1/service/*` thành facade của Unified MCP | **0 tool Analytics** (5 `zcrm.*` đi REST riêng) | **7 tools** (`crm_analytics_*`: `T0`: 7) | [`contexts/08-serviceapi/`](../contexts/08-serviceapi/README.md) |
| **09** | `internal/storefront` | 61 | 4 | 14 | 6 specs chuyên sâu rất chi tiết (BC9, Coupons, Payments, Bank Email, Ecom Lifecycle, Backoffice P&L); `api-mapping.md` ở mức tóm tắt handler | **0 tools** | **8 tools** (`crm_storefront_*`: `T0`: 5, `T2`: 3) | [`contexts/09-storefront/`](../contexts/09-storefront/README.md) |
| **10** | `internal/content` | 14 | 0 | 8 | Vừa bổ sung **10 admin CRUD/publish routes (`#2022`)** vào `api-mapping.md` (trước đó chỉ ghi 4 route public GET) | **0 tools** | **5 tools** (`crm_content_*`: `T0`: 2, `T1`: 1, `T2`: 2) | [`contexts/10-content/`](../contexts/10-content/README.md) |
| **Tổng** | **10 Bounded Contexts** | **1,363** | **20** | **153** | **Function docs hoàn thiện ~85–90%; cần duy trì cập nhật `api-mapping.md` theo các PR feature mới** | **< 1% (3–7 tools/silo, thiếu `tools/call`)** | **98 Tools** (`T0`: 59, `T1`: 16, `T1/T2`: 1, `T2`: 21, `T3`: 1) | [`contexts/`](../contexts/README.md) |

---

## 3. Hiện Trạng 5 Silo MCP/Copilot Cần Hợp Nhất

| # | Silo Hiện Hữu | Số Tool / Trạng Thái | Hạn Chế Lớn Nhất | Phương Án Hợp Nhất (`SPEC-ARCH-MCP-FULL-001`) |
|---|---|---|---|---|
| **1** | `aiagent/interfaces/http/mcp_handler.go` + `domain/mcp/mcp.go` | **3 tools** (`contact_search`, `get_chat_history`, `message_send`) | Chỉ trả `tools/list`, từ chối `tools/call` / `initialize` / `resources/*` bằng `-32601` | Nâng cấp thành MCP Streamable HTTP `2025-03-26` nối trực tiếp `UnifiedToolRegistry` & `UnifiedToolExecutor` |
| **2** | `serviceapi/interfaces/http/mcp_tools_handler.go` | **5 tools** (`zcrm.*`) | Chạy REST `/api/v1/service/*`, chỉ nhận `ServiceCredential` key | Giữ 5 URL làm REST facade, bên trong ủy quyền toàn bộ xuống `UnifiedToolExecutor` |
| **3** | `aiagent/application/copilot/{chat_service,tool_executor}.go` | **7 tools** + regex tiếng Việt cứng | Không gửi MCP schema cho GoSO; không chạy agentic tool-calling đa bước | Mint **MCP Delegation Token (5m)** + đẩy dynamic tools sang GoSO để LLM tự quyết |
| **4** | `api/proto/goso/v1/bridge.proto` (`GOSOCRMConnectorService`) | **0 Go implementation** | Đã sinh code protobuf nhưng chưa có server Connect-RPC trong `omni-core` | Cài đặt `mcp_connector_server.go` cùng `UnifiedToolExecutor` để GoSO gọi over HTTP/2 |
| **5** | `omni-web-next` Copilot Chat UI & Store | `CopilotMessage` không có `toolCalls`/`proposals`; giữ mock cũ | Lệch `ClientContext` (`current_route` vs `active_entity`), chưa bấm `[Duyệt]` proposal được | Chuẩn hóa `ClientContextDTO`, thêm `copilot-tool-timeline.tsx`, `copilot-proposal-card.tsx`, xóa mock |

---

## 4. Lộ Trình Đóng Khoảng Trống Tiếp Theo

1. **Tài liệu & Đồng bộ (Đã xử lý trong đợt này):**
   - Ban hành `SPEC-ARCH-MCP-FULL-001` cho toàn bộ 10 BCs + Ma trận kiểm toán này.
   - Bổ sung routes thực tế vào `contexts/10-content/api-mapping.md`, `contexts/02-channel/api-mapping.md`, `contexts/06-marketing/api-mapping.md`, `contexts/07-aiagent/api-mapping.md`.
   - Khuyến nghị Sprint sau: Gộp bảng route chi tiết từ `03-customer/legacy-mapping/*` và `09-storefront/interfaces/http/*` lên thẳng `api-mapping.md` của 2 BC đó để nhân sự và AI đọc 1 chỗ là đủ.
2. **Triển khai Code (Phase M0 → M5 trong `SPEC-ARCH-MCP-FULL-001 §10`):**
   - Tách thành ~12–15 issues độc lập trên GitHub (`omni-core`), `goso`, và GitLab (`omni-web-next`) theo đúng thứ tự: Kernel/Proto (`M0`) → Unified Engine (`M1`) → Core BCs (`M2`) → Remaining BCs (`M3`) → GoSO Loop (`M4`) → Copilot HITL UI (`M5`).
