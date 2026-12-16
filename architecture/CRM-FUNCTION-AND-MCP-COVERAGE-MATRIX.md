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
   - **Hiện trạng `api-mapping.md` across 10 BCs (Đã đóng 100% khoảng trống ở đợt đồng bộ này):** Toàn bộ 6 file `api-mapping.md` trước đây bị tụt hậu hoặc ở mức index/tóm tắt (`01-identity`, `03-customer`, `04-conversation`, `05-deal`, `08-serviceapi`, `09-storefront`) cùng `02-channel`, `06-marketing`, `07-aiagent`, `10-content` nay đã được nâng cấp đầy đủ Method + Endpoint thực tế khớp với `1,363 HTTP routes + 20 gRPC/Connect servers` trên `omni-core` nhánh `origin/staging`.

2. **Về tầng MCP để AI Chat (GoSO & External Agents) trên CRM tương tác toàn hệ thống:**
   - **Wave 1 (`SPEC-ARCH-MCP-FULL-001` — Đã triển khai trên `omni-core` `staging`):** Đã xây dựng Unified CRM MCP Server bằng Golang (`pkg/mcp/`, `cmd/server/wire_mcp.go`) với **98 MCP tools**, **10 Resources (`crm://...`)** và **6 Prompts** qua `POST /mcp/v1` (JSON-RPC `2025-03-26`) và `GOSOCRMConnectorService` (Connect-RPC), cùng vòng lặp `runAgenticMCPLoop` cho Copilot Chat.
   - **Wave 2 (`SPEC-ARCH-MCP-EXT-002` — Đợt kiểm toán 2026-12-17 phát hiện khoảng trống cần đóng):**
     1. `/mcp/v1` chưa hỗ trợ `X-API-Key` (`ServiceSession`), `GET /mcp/v1` (SSE), `DELETE /mcp/v1` và `Mcp-Session-Id` cho mọi agent ngoài & GoSO runtime; **Auto-Reply AI Agent** (`GenerateReplyHandler`) chưa nối MCP.
     2. **Storefront Product Upload & Catalog:** thiếu MCP tools cho upload media ảnh (`/api/v1/media/upload`), create/update/publish sản phẩm lên storefront, CRUD danh mục, chỉnh stock/pricebook, bulk import/WordPress sync (`POST /api/v1/products/bulk-import` HTTP đang trả `503`).
     3. **Storefront mở rộng & Thực thi kênh thật:** thiếu MCP shipping/COD, admin pages, tạo đơn từ chat; `SendMessage`/`SyncHistory` ở MCP adapter mới ghi DB chứ chưa đẩy ra outbound channel dispatcher thật.
   - **Đặc tả Wave 2:** [`../contexts/07-aiagent/specs/MCP-EXTERNAL-AGENTS-AND-STOREFRONT-UPLOAD-SPEC.md`](../contexts/07-aiagent/specs/MCP-EXTERNAL-AGENTS-AND-STOREFRONT-UPLOAD-SPEC.md) (`SPEC-ARCH-MCP-EXT-002`).

---

## 2. Bảng Đối Soát Chi Tiết 10 Bounded Contexts

| BC | Package `omni-core` | HTTP Routes Thực Tế (`staging`) | gRPC / Connect Files | Tổng Docs `omni-docs` | Chênh Lệch Docs Function / `api-mapping.md` | MCP Tools Hiện Có (Thực Tế Code) | MCP Tools Quy Hoạch (`SPEC-ARCH-MCP-FULL-001`) | Tài Liệu BC |
|---|---|---:|---:|---:|---|---|---:|---|
| **01** | `internal/identity` | 151 | 1 | 9 | Đã đồng bộ đầy đủ `Method + Path` cho toàn bộ 151 routes (auth, RBAC, privacy/OTP, vault-sync, entitlements, quotas, teams, settings) | **0 tools** | **8 tools** (`crm_identity_*`: `T0`: 7, `T1`: 1) | [`contexts/01-identity/`](../contexts/01-identity/README.md) |
| **02** | `internal/channel` | 270 | 2 | 30 | Rất sâu (Zalo/TG/WA/FB/LINE/Webchat/Camoufox); đã đồng bộ `browser/*` (`#2028`–`#2031`) & LINE vào `api-mapping.md` | **0 MCP Server tools** *(lưu ý `browser/mcp_port.go` chỉ là client gọi container Camoufox)* | **12 tools** (`crm_channel_*`: `T0`: 7, `T2`: 4, `T3_MASTER_ORG`: 1) | [`contexts/02-channel/`](../contexts/02-channel/README.md) |
| **03** | `internal/customer` | 197 | 2 | 14 | **Đã nâng cấp từ stub 11 dòng** lên bảng `api-mapping.md` đầy đủ 7 nhóm nghiệp vụ (Contacts/Cockpit/Duplicates, B2B Accounts, Appointments, Notes/Tags, Lists, Lead Pool/Intake, Scoring/RFM) | **3 tên rời** (`contact_search`, `zcrm.lookup_customer_lead`, `crm.add_contact_note` + `zcrm.update_lead_status`/`assign_staff`) | **13 tools** (`crm_customer_*`: `T0`: 7, `T1`: 5, `T2`: 1) | [`contexts/03-customer/`](../contexts/03-customer/README.md) |
| **04** | `internal/conversation` | 101 | 2 | 20 | Đầy đủ 10 specs + đã đồng bộ đầy đủ routes thực tế (`sync-buffer`, takeover, reactions/forward, folders, media proxy/album) | **3 tên rời** (`get_chat_history`, `crm.get_conversation_context`, `message_send`) | **11 tools** (`crm_conversation_*`: `T0`: 5, `T1`: 4, `T2`: 2) | [`contexts/04-conversation/`](../contexts/04-conversation/README.md) |
| **05** | `internal/deal` | 174 | 4 | 11 | Đầy đủ specs + đã bổ sung bảng chi tiết `Method + Path` (deal approvals/won-loss, quotes revisions/send-zalo, contracts, catalog/stocks, pricebooks, pancake, order-platform) | **3 tên rời** (`crm.create_deal`, `zcrm.propose_quote`, `zcrm.create_crm_order`) | **12 tools** (`crm_deal_*`: `T0`: 6, `T2`: 6) | [`contexts/05-deal/`](../contexts/05-deal/README.md) |
| **06** | `internal/marketing` | 99 | 2 | 13 | Có 3 specs Camoufox Spy / Content Studio / UI rất chi tiết; cập nhật thêm routes `social/posts` trong `api-mapping.md` | **2 tools L1** (`marketing.create_automation_flow`, `marketing.enroll_contact_flow`) | **13 tools** (`crm_marketing_*`: `T0`: 6, `T1`: 3, `T2`: 3, `T1/T2`: 1) | [`contexts/06-marketing/`](../contexts/06-marketing/README.md) |
| **07** | `internal/aiagent` | 216 | 1 | 22 | Phủ Decision, Radar, Inbound Debounce, Copilot RAG, GoSO Bridge; bổ sung spec Unified MCP + cập nhật `POST /mcp/v1` & `copilot/proposals` | **1 tool** (`docs.search_guide`) + skeleton `tools/list` | **9 tools** (`crm_aiagent_*`: `T0`: 7, `T1`: 2) | [`contexts/07-aiagent/`](../contexts/07-aiagent/README.md) |
| **08** | `internal/serviceapi` | 80 | 2 | 12 | Đã đồng bộ bảng `Method + Path` (`/api/service/v1/*`, `ops-approval`, 13 reports, analytics, webhooks, DLQ); cần hợp nhất vào Unified MCP | **0 tool Analytics** (5 `zcrm.*` đi REST riêng) | **7 tools** (`crm_analytics_*`: `T0`: 7) | [`contexts/08-serviceapi/`](../contexts/08-serviceapi/README.md) |
| **09** | `internal/storefront` | 61 | 4 | 14 | **Đã nâng cấp từ tóm tắt 28 dòng** lên bảng chi tiết **đủ 61 HTTP routes + 4 Connect-RPC** (checkout/cart/coupons/batches/promotions/VAT/reconciliation/content blocks) | **0 tools** | **8 tools** (`crm_storefront_*`: `T0`: 5, `T2`: 3) | [`contexts/09-storefront/`](../contexts/09-storefront/README.md) |
| **10** | `internal/content` | 14 | 0 | 8 | Đã bổ sung **10 admin CRUD/publish routes (`#2022`)** + blocks/pages vào `api-mapping.md` | **0 tools** | **5 tools** (`crm_content_*`: `T0`: 2, `T1`: 1, `T2`: 2) | [`contexts/10-content/`](../contexts/10-content/README.md) |
| **Tổng** | **10 Bounded Contexts** | **1,363** | **20** | **153** | **10/10 Bounded Contexts đã đồng bộ đầy đủ `api-mapping.md` theo codebase `staging`** | **< 1% (3–7 tools/silo, thiếu `tools/call`)** | **98 Tools** (`T0`: 59, `T1`: 16, `T1/T2`: 1, `T2`: 21, `T3`: 1) | [`contexts/`](../contexts/README.md) |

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

1. **Tài liệu & Đồng bộ (Đã xử lý hoàn tất across 10/10 BCs):**
   - Ban hành `SPEC-ARCH-MCP-FULL-001` cho toàn bộ 10 BCs + Ma trận kiểm toán này.
   - Đã hoàn thiện & nâng cấp toàn bộ `api-mapping.md` khớp thực tế codebase `staging` cho cả 10 BCs (bao gồm nâng cấp toàn diện `03-customer/api-mapping.md`, `09-storefront/api-mapping.md` 61 routes, `01-identity`, `04-conversation`, `05-deal`, `08-serviceapi`, `10-content`, `02-channel`, `06-marketing`, `07-aiagent`).
2. **Triển khai Code (Đã tách 13 Issues độc lập trên GitHub & GitLab theo `SPEC-ARCH-MCP-FULL-001 §10`):**
   - **Backend `hongta0506/omni-core` (10 issues):** Wave 1 (`M0-1` [`#2063`](https://github.com/hongta0506/omni-core/issues/2063), `M0-2` [`#2064`](https://github.com/hongta0506/omni-core/issues/2064)) → Wave 2 (`M1-1` [`#2065`](https://github.com/hongta0506/omni-core/issues/2065)) → Wave 3 (`M1-2` [`#2066`](https://github.com/hongta0506/omni-core/issues/2066)) → Wave 4 song song 10 BCs (`M2-1` [`#2067`](https://github.com/hongta0506/omni-core/issues/2067), `M2-2` [`#2068`](https://github.com/hongta0506/omni-core/issues/2068), `M3-1` [`#2069`](https://github.com/hongta0506/omni-core/issues/2069), `M3-2` [`#2070`](https://github.com/hongta0506/omni-core/issues/2070), `M3-3` [`#2071`](https://github.com/hongta0506/omni-core/issues/2071)) → Wave 5 (`M4` [`#2072`](https://github.com/hongta0506/omni-core/issues/2072)).
   - **Frontend Next.js `hong.taxuan/omni-web-next` (2 issues):** `M5A` [`#791`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/791) → `M5B` [`#792`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/792).
   - **Frontend Vue `hongta0506/omni-web` (1 parity issue):** `M5-Vue` [`#273`](https://github.com/hongta0506/omni-web/issues/273).
3. **Wave 2 — Mở Chuẩn External Agents, GoSO Auto-Reply & Storefront Product Upload (`SPEC-ARCH-MCP-EXT-002`, Kiểm toán 2026-12-17):**
   - Bổ sung 14 MCP tools mới (nâng tổng từ **98 → 112 tools**), chuẩn hóa `GET/DELETE /mcp/v1` + `X-API-Key` Auth, nối Auto-Reply AI Agent, hoàn thiện Product Bulk Import / Media Upload / Shipping / Real Outbound Dispatch và UI Setup MCP.
   - Xem chi tiết kiến trúc & bảng issues đồng bộ GitHub ↔ GitLab tại [`../contexts/07-aiagent/specs/MCP-EXTERNAL-AGENTS-AND-STOREFRONT-UPLOAD-SPEC.md §5`](../contexts/07-aiagent/specs/MCP-EXTERNAL-AGENTS-AND-STOREFRONT-UPLOAD-SPEC.md).
