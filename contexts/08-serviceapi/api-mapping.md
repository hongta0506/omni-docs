# Service API & Gateway — API Mapping Chi Tiết (40 Routes)

> Bounded Context: `internal/serviceapi`  
> Phân rã từ backend Fastify (`modules/service-api`, `modules/analytics`, `modules/dashboard`) sang Go Clean Architecture.

---

## 1. Phân Bổ Tầng Giao Thức (Multi-Protocol Delivery)

- **`interfaces/http/` (REST ServeMux Go 1.22+)**: Handlers chuyên biệt:
  - `service_whoami_handler.go`: Kiểm tra danh tính và hạn mức API Key (`/api/v1/service/whoami`).
  - `service_messaging_handler.go`: API gửi tin nhắn từ bên ngoài qua Outbox (`/api/v1/service/messages/send`).
  - `service_leads_handler.go`: Gán lead tự động từ CRM ngoài (`/api/v1/service/leads/assign`).
  - `service_credentials_handler.go`: Quản lý API Key cho Admin (`/api/v1/service/credentials/*`).
  - `service_killswitch_handler.go`: Ngắt khẩn cấp luồng bắn tin (`/api/v1/service/kill-switch/*`).
  - `analytics_handler.go`: Báo cáo chỉ số tổng hợp (`/api/v1/analytics/*`, `/api/v1/dashboard/*`).
- **`interfaces/grpc/` (Connect-RPC)**: Expose service `ExternalServiceGateway` cho typed client SDKs.

---

## 2. Bảng Đối Chiếu Chi Tiết Từng Endpoint

### 2.1 Service External APIs (20 Routes)

| Phương thức | Fastify Route Cũ | Go HTTP Handler (`interfaces/http/`) | Go Application CQRS | Connect-RPC Service Method |
|---|---|---|---|---|
| `GET` | `/api/v1/service/whoami` | `service_whoami_handler.go:WhoAmI` | `queries.GetServiceCredentialInfo` | `WhoAmI` |
| `POST` | `/api/v1/service/messages/send`| `service_messaging_handler.go:Send`| `commands.EnqueueServiceMessage` | `SendServiceMessage` |
| `POST` | `/api/v1/service/leads/assign` | `service_leads_handler.go:Assign` | `commands.EnqueueLeadAssignment` | `AssignServiceLead` |
| `POST` | `/api/v1/service/contacts/upsert`| `service_contacts_handler.go:Upsert`| `commands.UpsertServiceContact` | `UpsertServiceContact`|
| `GET` | `/api/v1/service/credentials` | `service_credentials_handler.go:List`| `queries.ListServiceCredentials` | `ListCredentials` |
| `POST` | `/api/v1/service/credentials` | `service_credentials_handler.go:Create`| `commands.CreateServiceCredential`| `CreateCredential` |
| `DELETE`| `/api/v1/service/credentials/:id`| `service_credentials_handler.go:Revoke`| `commands.RevokeServiceCredential`| `RevokeCredential` |
| `POST` | `/api/v1/service/kill-switch` | `service_killswitch_handler.go:Engage`| `commands.EngageKillSwitch` | `EngageKillSwitch` |
| `DELETE`| `/api/v1/service/kill-switch` | `service_killswitch_handler.go:Disengage`| `commands.DisengageKillSwitch` | `DisengageKillSwitch` |

### 2.2 Analytics & Executive Dashboard (20 Routes)

| Phương thức | Fastify Route Cũ | Go HTTP Handler (`interfaces/http/`) | Go Application CQRS | Connect-RPC Service Method |
|---|---|---|---|---|
| `GET` | `/api/v1/analytics/overview` | `analytics_handler.go:GetOverview` | `queries.GetAnalyticsOverview` | `GetOverviewMetrics` |
| `GET` | `/api/v1/analytics/conversions` | `analytics_handler.go:GetConversions`| `queries.GetConversionRates` | `GetConversionRates` |
| `GET` | `/api/v1/dashboard/metrics` | `dashboard_handler.go:GetMetrics` | `queries.GetDashboardMetrics` | `GetDashboardMetrics` |
| `GET` | `/api/v1/dashboard/export-excel`| `dashboard_handler.go:ExportExcel` | `queries.GenerateAnalyticsExcel` | `GenerateExcel` |

---

## 3. Bổ Sung Đầy Đủ Endpoints Thực Tế (`omni-core/internal/serviceapi/interfaces/http/`, Kiểm Toán 2026-12-06)

> Tổng thực tế trên `staging`: **80 `HandleFunc` (`71` unique `Method + Path`)** + Connect-RPC `AnalyticsService` & `ServiceApiService`.

| Nhóm Nghiệp Vụ | Method & Endpoints Thực Tế | Mô Tả |
|---|---|---|
| **Agent Hands & Service Retail / Deals Gateway** | `POST /api/v1/service/customer-leads/lookup`, `POST /api/v1/service/quotes/propose`, `POST /api/v1/service/orders`, `PUT /api/v1/service/leads/status`, `POST /api/v1/service/leads/assign`, `GET /api/service/v1/{deals,pricebook,products,quotes}`, `POST /api/service/v1/{agent-write,deals,deals/{id}/transition,deals/{id}/win_propose,deals/{id}/win_propose/approve,deals/{id}/lose_propose,messages/channel-preview}`, `POST /api/v1/service-operations/{id}/{approve,reject}` | 5 tool Agent Hands REST (`mcp_tools_handler.go`), Service Retail Deals API & luồng duyệt tác vụ (`ops_approval_handler.go`) |
| **Service Credentials, Kill-Switch & Webhooks** | `POST /api/v1/service/credentials/{id}/kill-switch`, `POST /api/v1/service/credentials/{id}/revoke`, `GET/POST/PUT/DELETE /api/v1/service/webhooks/{id}`, `GET /api/v1/service/webhooks/{id}/deliveries`, `POST /api/v1/service/webhooks/{id}/{reactivate,rotate-secret,test}`, `GET/POST /api/v1/service-events/types`, `GET /api/v1/config`, `GET /api/v1/search` | Cấp phát Credential, ngắt khẩn cấp theo Key, xoay secret webhook & xem event catalog |
| **Analytics & Real-time SLA / Scorecards** | `GET /api/v1/analytics/{overview,conversion-funnel,conversions,response-time,sla,team-performance,agents/scorecard,agents/scorecard/export}`, `GET /analytics/response-time`, `PUT /api/v1/analytics/sla/schedule`, `POST /api/v1/analytics/custom`, `POST /api/v1/analytics/conversations/analyze-stream` | Báo cáo SLA, phễu chuyển đổi, chấm điểm đội sales / AI agents & stream phân tích |
| **13 Reports Modules & Saved Reports** | `GET /api/v1/reports/{appointments,audit,automation,contacts,crm-usage,engagement,export,lead-pool,messages,nick-fleet,overview,pipeline,sales-performance}`, `GET/POST/DELETE /api/v1/saved-reports/{id}`, `POST /api/v1/saved-reports/{id}/run`, `GET /api/v1/dashboard/{metrics,export-excel}` | Đầy đủ báo cáo vận hành CRM & báo cáo lưu sẵn |
| **DLQ Admin & Prometheus Metrics** | `GET /api/v1/admin/dlq`, `POST /api/v1/admin/dlq/redrive-all`, `GET /metrics` | Hàng đợi tin nhắn lỗi toàn sàn & exporter Prometheus |

- **Tích hợp 7 MCP Tools (`crm_analytics_*`) + Hợp nhất Facade:** Xem [`../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (§2.5 & §5.8).
