# Marketing & Automation Bounded Context (`internal/marketing`)

> Bounded Context phụ trách Quản lý Nhãn phân loại (Tags & Tag Groups), Chiến dịch gửi tin hàng loạt (Broadcasts & Campaigns), Kịch bản nuôi dưỡng tự động (Sequences), Automation Triggers/Actions, và Báo cáo chuyển đổi tiếp thị.

---

## 1. Thông Tin Quy Chuẩn

| Mục | Giá trị |
|---|---|
| **Package Go** | `omni-core/internal/marketing` |
| **Tổng số Endpoints** | **84** (Tags 24, Broadcasts/Campaigns 32, Sequences 16, Automation 12) |
| **Aggregate Roots** | `TagGroup`, `Campaign` (Broadcast), `Sequence` (Drip Nurturing), `AutomationRule` |
| **Entities con** | `TagItem`, `CampaignTarget`, `SequenceStep`, `AutomationTrigger`, `AutomationAction` |
| **Value Objects** | `ScheduleCronVO`, `DeliveryStatus`, `FilterCriteriaVO` |
| **Giao thức** | Connect-RPC (`marketing.v1.MarketingService`), REST (`/api/v1/tags/*`, `/api/v1/campaigns/*`, `/api/v1/automation/*`) |

---

## 2. Tài Liệu Thành Phần

| Tài liệu | Mô tả |
|---|---|
| [`api-mapping.md`](./api-mapping.md) | Bảng ánh xạ API thống nhất (84 routes): Tags, Campaigns, Broadcasts, Sequences & Automation. |
| [`legacy-mapping/mapping-marketing-and-channels.md`](./legacy-mapping/mapping-marketing-and-channels.md) | *(Legacy)* Ánh xạ thiết kế ban đầu cho campaign & channel dispatching. |
| [`automation-sequence-worker-spec.md`](./automation-sequence-worker-spec.md) | Đặc tả worker thực thi kịch bản nuôi dưỡng & automation sequence. |
| [`specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md`](./specs/COMPETITOR-SPY-CONTENT-AUTOPOST-CAMOUFOX-SPEC.md) | **Camoufox Competitor Spy, AI Content Studio & Auto-Post**: Đặc tả khép kín từ theo dõi đối thủ (FB/IG/TikTok), 2-Stage Normalizer, Viral Velocity, AI viết lại content (`BC 7`/`BC 5`/`BC 10`), duyệt bài `social_posts` tới `PostRunner` & ảnh `proof.png`. |
| [`specs/CAMOUFOX-CRM-UI-DESIGN-SPEC.md`](./specs/CAMOUFOX-CRM-UI-DESIGN-SPEC.md) | **Camoufox CRM UI & Navigation Design (`SPEC-FE-CAMOUFOX-UI-001`)**: Đặc tả chi tiết 6 màn hình giao diện Stonekitlabs CRM (`omni-web-next`, kèm mockup trong `assets/camoufox-ui/`), bản đồ `navigation.ts`, phân quyền RBAC và đối chiếu 8/8 tiêu chí Design. |
| [`specs/CAMOUFOX-CRM-UI-VUE-DESIGN-SPEC.md`](./specs/CAMOUFOX-CRM-UI-VUE-DESIGN-SPEC.md) | **Camoufox CRM UI — Vue 3 + Vuetify 4 (`SPEC-FE-VUE-CAMOUFOX-001`)**: Đặc tả parity cho `omni-web` dùng chung backend Go `omni-core`, giữ sidebar `DefaultLayout.vue` (`#251`), bảo vệ `masterOnly`, và route `/social/*` an toàn CE/EE. |
| [`repository-port.md`](./repository-port.md) | Đặc tả Interface Repository tầng Domain & Bun ORM queries. |
| [`usecases.md`](./usecases.md) | Đặc tả Use Cases & BDD Scenarios (Given-When-Then): Anti-Ban Broadcast, Rate Limiter Jitter, Drip Sequence, Auto-Exit on Reply. |
| [`workflows.md`](./workflows.md) | Sơ đồ luồng nghiệp vụ Mermaid: Sequence Broadcast Jitter Dispatcher, State Machine Sequence Drip, Flowchart Automation Engine. |
| [`test-matrix.md`](./test-matrix.md) | Ma trận kiểm thử: Cơ chế chống khóa tài khoản (15-30s delay), Ngắt kịch bản tự động khi có tương tác và Hủy chiến dịch Graceful. |

---

## 3. Invariants & Nghiệp Vụ Cốt Lõi

1. **Broadcast Safety Limit**:
   - Mọi chiến dịch gửi tin qua tài khoản cá nhân (Zalo Personal, Telegram) bắt buộc đi qua Rate Limiter (delay tối thiểu 15-30s giữa các tin nhắn) để tránh bị chặn tài khoản.
2. **Dynamic Segment Resolution**:
   - Khi chiến dịch kích hoạt, truy vấn danh sách người nhận theo realtime dynamic tags và customer filter, không lưu static list quá 24h.
3. **Sequence Drip Progression**:
   - Khách hàng đã phản hồi hoặc đạt mục tiêu (ví dụ đã tạo Deal) sẽ tự động thoát khỏi Sequence nuôi dưỡng (`AutoStopCondition`).

---

## 4. Thành Phần Dùng Chung & Phụ Thuộc (Shared & Dependencies)

### 4.1 Thành phần dùng chung nội bộ (Internal BC Common)
- `internal/marketing/domain/errors.go`: Sentinel errors (`ErrCampaignNotFound`, `ErrTagNotFound`, `ErrInvalidCronSchedule`, `ErrCampaignAlreadyRunning`).
- `internal/marketing/application/common/`:
  - `cron_parser.go`: Bộ phân tích và kiểm tra tính hợp lệ biểu thức Cron cho các chiến dịch.
  - `segment_evaluator.go`: Tiện ích đánh giá tiêu chí phân tập động khách hàng theo Tag và hành vi.
  - `pagination.go`: TagFilter, CampaignFilter, SequenceFilter DTOs.

### 4.2 Thành phần phụ thuộc dùng chung toàn hệ thống (Cross-BC Shared Kernel)
- `pkg/context/`: TenantID, UserID context extraction.
- `pkg/events/`: Publish Domain Events (`CampaignStartedEvent`, `CampaignCompletedEvent`, `TagAssignedEvent`). Lắng nghe `DealWonEvent` (Deal BC) hoặc `MessageReceivedEvent` (Conversation BC) để dừng sequence tự động.
- `pkg/pagination/`: PageRequest, PageResponse chuẩn hóa.
- `pkg/errors/`: System error codes & HTTP/RPC status mapper.

