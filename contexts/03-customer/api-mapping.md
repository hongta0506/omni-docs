# API Mapping — `internal/customer` (Đầy Đủ Endpoints Thực Tế)

> **Bounded Context:** `internal/customer` (`03-customer`)  
> **Nguồn sự thật:** `omni-core/internal/customer/interfaces/http/` (197 `HandleFunc` / `187` unique `Method + Path` trên `staging`, kiểm toán 2026-12-06) + `internal/customer/interfaces/grpc/` (`CustomerService`, `CustomerExtService`)

---

## 1. Core Contacts, Cockpit 360°, Profile, Timeline & Duplicates

| Method | Endpoint | Mô Tả Nghiệp Vụ |
|---|---|---|
| `GET` | `/api/v1/contacts` | Danh sách khách hàng phân trang (`?page=&page_size=&search=&tag=&status=`) |
| `POST` | `/api/v1/contacts` | Tạo hồ sơ khách hàng mới |
| `POST` | `/api/v1/contacts/quick-create` | Tạo nhanh khách hàng từ chat / Copilot |
| `GET` | `/api/v1/contacts/by-zalo-uid/{uid}` | Tra cứu liên hệ theo Zalo UID |
| `POST` | `/api/v1/contacts/resolve-by-keys` | Phân giải khách hàng theo SĐT, email hoặc external UID |
| `GET` | `/api/v1/contacts/pipeline` | Xem bảng phễu khách hàng theo trạng thái |
| `GET` | `/api/v1/contacts/sources` | Thống kê nguồn kênh khách hàng |
| `GET` | `/api/v1/contacts/stats` | Chỉ số tổng hợp tệp khách hàng |
| `GET` | `/api/v1/contacts/{id}` | Chi tiết khách hàng theo ID |
| `PUT` / `PATCH` | `/api/v1/contacts/{id}` | Cập nhật thông tin hồ sơ khách hàng |
| `DELETE` | `/api/v1/contacts/{id}` | Xóa mềm khách hàng |
| `GET` | `/api/v1/contacts/{id}/cockpit` | Dữ liệu Cockpit 360° (profile, deals, tags, scoring, tương tác) |
| `GET` | `/api/v1/contacts/{id}/profile` | Chi tiết thông tin profile & thuộc tính mở rộng |
| `GET` | `/api/v1/contacts/{id}/timeline` | Dòng thời gian tương tác của khách hàng |
| `GET` | `/api/v1/contacts/{id}/engagement-timeline` | Dòng thời gian điểm tương tác chi tiết |
| `GET` | `/api/v1/contacts/{id}/followup-history` | Lịch sử các bước chăm sóc / bám đuổi |
| `GET` | `/api/v1/contacts/{id}/account-activity` | Hoạt động gắn với tài khoản công ty B2B |
| `GET` | `/api/v1/contacts/{id}/automation-status` | Trạng thái các luồng Automation / Sequence đang chạy |
| `GET` | `/api/v1/contacts/{id}/friendships` | Danh sách kết bạn trên các nick Zalo của hệ thống |
| `GET` | `/api/v1/contacts/{id}/teammates` | Danh sách nhân viên liên quan / cộng tác trên khách hàng |
| `PATCH` | `/api/v1/contacts/{id}/apply-ai-suggestion` | Áp dụng đề xuất chỉnh sửa hồ sơ do AI gợi ý |
| `POST` | `/api/v1/contacts/{id}/virtual-conversation` | Tạo hội thoại ảo gắn với khách hàng chưa có thread |
| `GET` | `/api/v1/contacts/duplicates` | Danh sách cụm khách hàng nghi vấn trùng lặp |
| `POST` | `/api/v1/contacts/duplicates/{groupId}/merge` | Gộp cụm hồ sơ trùng về một Golden Record |
| `POST` | `/api/v1/contacts/duplicates/{groupId}/dismiss` | Bỏ qua cảnh báo trùng lặp |
| `POST` | `/api/v1/contacts/{id}/merge-into` | Gộp thủ công khách hàng A vào khách hàng B |
| `GET` | `/api/v1/contacts/parent-candidates` | Danh sách ứng viên liên hệ cha/mẹ (Parent Record) |
| `POST` | `/api/v1/contacts/parent-candidates/{id}/accept` | Chấp nhận ghép liên hệ cha |
| `POST` | `/api/v1/contacts/parent-candidates/{id}/dismiss` | Từ chối gợi ý liên hệ cha |
| `POST` | `/api/v1/contacts/{id}/link-parent` | Gắn liên kết tới liên hệ cha |
| `POST` | `/api/v1/contacts/{id}/unlink-parent` | Gỡ liên kết liên hệ cha |
| `POST` | `/api/v1/friends/{id}/promote-to-parent` | Chuyển đổi bản ghi Zalo friend thành Contact chính |
| `POST` | `/api/v1/contacts/backfill-orphan-friends` | Đồng bộ / backfill bạn bè chưa gắn contact |
| `POST` | `/api/v1/contacts/ingest-scanned-members` | Nhập thành viên vừa quét từ nhóm Zalo vào Contacts |
| `POST` | `/api/v1/contacts/intelligence/recompute` | Tính lại thông minh hóa dữ liệu (scoring, RFM, gợi ý) |
| `GET` | `/api/v1/customers` | Danh sách Customers (legacy/alias `/contacts`) |
| `GET` | `/api/v1/customers/{id}/activity-log` | Nhật ký hoạt động của customer |
| `GET` | `/api/v1/customers/{id}/timeline` | Dòng thời gian customer |
| `GET` | `/api/v1/me/internal-contact` | Xem contact nội bộ gắn với tài khoản nhân viên |
| `GET` | `/api/v1/timeline` & `/api/v1/timeline/export` | Timeline toàn hệ thống & xuất báo cáo |

---

## 2. B2B Accounts (`/api/v1/accounts*`)

| Method | Endpoint | Mô Tả Nghiệp Vụ |
|---|---|---|
| `GET` | `/api/v1/accounts` | Danh sách doanh nghiệp / tổ chức B2B |
| `POST` | `/api/v1/accounts` | Tạo doanh nghiệp B2B mới |
| `GET` | `/api/v1/accounts/{id}` | Chi tiết doanh nghiệp B2B |
| `PUT` | `/api/v1/accounts/{id}` | Cập nhật thông tin doanh nghiệp |
| `DELETE` | `/api/v1/accounts/{id}` | Xóa doanh nghiệp B2B |
| `GET` | `/api/v1/accounts/{id}/contacts` | Liệt kê danh sách contacts thuộc doanh nghiệp |
| `POST` | `/api/v1/accounts/{id}/contacts` | Gắn contact vào doanh nghiệp |

---

## 3. Lịch Hẹn (Appointments & Public Check-in)

| Method | Endpoint | Mô Tả Nghiệp Vụ |
|---|---|---|
| `GET` | `/api/v1/appointments` | Danh sách lịch hẹn (có phân trang, lọc ngày/nhân viên) |
| `GET` | `/api/v1/appointments/today` | Lịch hẹn trong ngày hôm nay |
| `GET` | `/api/v1/appointments/upcoming` | Lịch hẹn sắp diễn ra |
| `GET` | `/api/v1/dashboard/appointments` | Widget thống kê lịch hẹn Dashboard |
| `GET` | `/api/v1/contacts/{id}/appointments` | Danh sách lịch hẹn của 1 khách hàng |
| `POST` | `/api/v1/appointments` | Tạo lịch hẹn mới |
| `POST` | `/api/v1/contacts/{id}/appointments` | Tạo lịch hẹn trực tiếp trên hồ sơ khách hàng |
| `PUT` | `/api/v1/appointments/{id}` | Cập nhật thời gian / nội dung lịch hẹn |
| `PATCH` | `/api/v1/appointments/{id}/status` | Đổi trạng thái lịch hẹn (xác nhận, hoàn thành, hủy, no-show) |
| `DELETE` | `/api/v1/appointments/{id}` | Xóa lịch hẹn |
| `GET` / `PUT` | `/api/v1/appointments/settings` | Cấu hình khung giờ, nhắc lịch tự động |
| `GET` | `/a/{code}` | Trang xác nhận lịch hẹn ngắn cho khách |
| `POST` | `/api/public/appointments/action` | Khách hàng tự xác nhận / đổi giờ từ link |

---

## 4. Ghi Chú (Notes), Nhãn CRM (CRM Tags) & Thư Mục Khách Hàng

| Method | Endpoint | Mô Tả Nghiệp Vụ |
|---|---|---|
| `GET` | `/api/v1/notes` | Danh sách ghi chú chăm sóc khách hàng |
| `GET` | `/api/v1/notes/{id}` | Chi tiết một ghi chú |
| `GET` | `/api/v1/contacts/{id}/notes` & `notes-paged` | Ghi chú của khách hàng (hỗ trợ phân trang) |
| `POST` | `/api/v1/contacts/{id}/notes` | Thêm ghi chú mới cho khách hàng |
| `PATCH` | `/api/v1/notes/{id}` | Sửa nội dung ghi chú |
| `DELETE` | `/api/v1/notes/{id}` | Xóa ghi chú |
| `POST` | `/api/v1/notes/{id}/ai-parse` | Dùng AI trích xuất thực thể / lịch hẹn từ nội dung ghi chú |
| `POST` | `/api/v1/notes/{id}/link-appointment` | Gắn ghi chú vào lịch hẹn tương ứng |
| `POST` | `/api/v1/notes/{id}/reactions` | Thả reaction nội bộ trên ghi chú |
| `GET` / `POST` | `/api/v1/crm-tags` & `/api/v1/crm-tag-groups` | Quản trị nhãn phân loại CRM và nhóm nhãn |
| `PATCH` / `DELETE` | `/api/v1/crm-tag-groups/{id}` | Cập nhật / xóa nhóm nhãn |
| `GET` / `POST` / `DELETE` | `/api/v1/contacts/{id}/crm-tags` (`/crm-tags/{tagId}`) | Xem, gắn, gỡ CRM tag trên khách hàng |
| `PUT` | `/api/v1/contacts/{id}/tags` | Thay thế đồng bộ danh sách tag cho contact |

---

## 5. Tệp Khách Hàng (Customer Lists & Audience Segments)

| Method | Endpoint | Mô Tả Nghiệp Vụ |
|---|---|---|
| `GET` / `POST` | `/api/v1/customer-lists` | Liệt kê / tạo tệp khách hàng mục tiêu |
| `GET` / `PUT` / `PATCH` / `DELETE` | `/api/v1/customer-lists/{id}` | Xem chi tiết, cập nhật, xóa tệp khách |
| `POST` | `/api/v1/customer-lists/dry-run` | Chạy thử bộ lọc audience kiểm tra số lượng trước khi tạo |
| `POST` | `/api/v1/customer-lists/from-audience` | Khởi tạo tệp mới từ điều kiện audience |
| `POST` | `/api/v1/customer-lists/{id}/archive` & `unarchive` | Lưu trữ / khôi phục tệp khách hàng |
| `GET` / `POST` | `/api/v1/customer-lists/{id}/entries` (& `/entries/bulk`) | Xem / thêm đơn lẻ hoặc hàng loạt khách vào tệp |
| `PATCH` / `DELETE` | `/api/v1/customer-lists/{id}/entries/{entryId}` | Cập nhật / xóa thành viên khỏi tệp |
| `POST` | `/api/v1/customer-lists/{id}/entries/{entryId}/find-zalo` | Tìm tài khoản Zalo theo SĐT cho entry |
| `POST` | `/api/v1/customer-lists/{id}/refresh-audience` | Làm mới danh sách theo điều kiện lọc |
| `POST` | `/api/v1/customer-lists/{id}/rescan-zalo` | Quét lại thông tin Zalo cho các thành viên tệp |
| `GET` | `/api/v1/customer-list-entries` & `/{id}/lead-detail` | Tra cứu chi tiết entry trong tệp |

---

## 6. Lead Pool, Điều Phối Lead, Lead Intake & Action Hub

| Method | Endpoint | Mô Tả Nghiệp Vụ |
|---|---|---|
| `GET` | `/api/v1/lead-pool` | Danh sách Lead đang chờ nhận trong kho chung (Lead Pool) |
| `GET` | `/api/v1/lead-pool/{id}/payload` | Xem chi tiết dữ liệu gốc của lead trong pool |
| `GET` | `/api/v1/lead-pool/stats`, `queue-today-stats`, `dashboard`, `admin-dashboard`, `eligibility`, `available-nicks`, `preview` | Thống kê kho lead, điều kiện nhận và quota của sale |
| `GET` | `/api/v1/lead-pool/claim-history`, `my-history`, `distribution-log`, `distribution-logs`, `admin/sale-noted-leads` | Nhật ký nhận lead, phân phối và ghi chú của sale |
| `GET` / `PATCH` | `/api/v1/lead-pool/config` | Xem / cập nhật cấu hình phân phối Lead Pool |
| `POST` | `/api/v1/lead-pool`, `rules`, `claim`, `request`, `distribute`, `return`, `{id}/return`, `{id}/note`, `{id}/open-chat`, `reset-quota`, `admin/reset-quota` | Đẩy lead vào pool, rule chia lead, sale nhận/trả lead, ghi chú, mở chat, reset quota |
| `POST` | `/api/v1/lead-intake/{keyPrefix}` | Webhook tiếp nhận lead tự động từ form / landing bên ngoài |
| `GET` / `POST` | `/api/v1/leads`, `/api/v1/leads/ingest-scanned-members`, `/api/v1/leads/stuck`, `/api/v1/leads/stuck/scan` | Quản lý Leads, quét lead tắc nghẽn và nhập từ kết quả quét |
| `GET` | `/api/v1/dashboard/action-hub/{me,team,system,picker/depts,picker/users}` | Tổng hợp đầu việc cần xử lý ngay cho nhân viên / team / admin |
| `GET` | `/api/v1/dashboard/sources` | Phân bổ nguồn tạo lead trên Dashboard |

---

## 7. Lead Scoring, Stuck Leads, RFM & Settings Statuses

| Method | Endpoint | Mô Tả Nghiệp Vụ |
|---|---|---|
| `GET` | `/api/v1/contacts/{id}/score-breakdown` & `score-signals` | Phân tích chi tiết điểm tiềm năng và tín hiệu cộng/trừ điểm |
| `GET` / `PUT` | `/api/v1/scoring/config` & `/api/v1/object-scoring/settings` (+ `org-account-suggestions`) | Cấu hình trọng số chấm điểm Lead |
| `GET` / `PUT` | `/api/v1/scoring/rules`, `signal-rules`, `stage-transitions`, `nba-templates`, `rules/{id}` | Quy tắc cộng/trừ điểm & gợi ý hành động kế tiếp (NBA) |
| `GET` | `/api/v1/scoring/history/{contactId}` | Lịch sử biến động điểm của khách hàng |
| `POST` | `/api/v1/scoring/{inbound,recompute-all,scan-stuck,seed-defaults}` | Chấm điểm sự kiện inbound, tính lại toàn bộ, nạp quy tắc mẫu |
| `GET` / `POST` | `/api/v1/scoring/stuck-leads`, `stuck-thresholds`, `stuck/{id}/snooze`, `/api/v1/stuck-leads/*`, `/api/v1/templates/recovery` | Theo dõi lead bị ngâm lâu, tạm hoãn cảnh báo, gửi mẫu chăm sóc khôi phục |
| `GET` / `POST` / `PUT` | `/api/v1/rfm/{summary,segment,filter,rules,contacts/{id},recompute,to-list}` | Phân tích giá trị RFM (Recency - Frequency - Monetary) & đẩy phân khúc vào tệp |
| `GET` / `POST` / `PUT` | `/api/v1/settings/statuses` & `statuses/reorder` | Cấu hình bộ trạng thái Lead/Contact |

---

## 8. Tài Liệu Phân Rã Cũ (`legacy-mapping/`) & Tích Hợp MCP Tools (`crm_customer_*`)

- **Tài liệu di trú đối chiếu ban đầu:** [`legacy-mapping/api-mapping-core.md`](./legacy-mapping/api-mapping-core.md), [`legacy-mapping/mapping-accounts.md`](./legacy-mapping/mapping-accounts.md), [`legacy-mapping/mapping-customer-ext.md`](./legacy-mapping/mapping-customer-ext.md).
- **13 MCP Tools chuẩn hóa (`crm_customer_*`):** `crm_customer_lookup_lead`, `crm_customer_search_contacts`, `crm_customer_get_360`, `crm_customer_get_score_rfm`, `crm_customer_list_accounts_b2b`, `crm_customer_list_appointments`, `crm_customer_check_duplicates`, `crm_customer_add_note`, `crm_customer_create_contact`, `crm_customer_update_contact`, `crm_customer_create_appointment`, `crm_customer_assign_staff`, `crm_customer_manage_lists` — xem [`../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](../07-aiagent/specs/UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (§5.3).
