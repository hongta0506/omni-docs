# Hướng Dẫn Sử Dụng — Cụm 8: Trợ Lý AI, Knowledge Base, Agent Hands & Ops Radar

> **Phạm vi màn hình:** Trợ lý AI & Tri thức Doanh nghiệp (`/settings/ai-assistant`), Agent Hands & Ủy quyền Tự trị (`/settings/agent-hands`), Radar Vận hành & Đo lường SLA (`/settings/ops-radar`), và Gợi ý việc theo số liệu (`/settings/crm/metric-advice-master`).

---

## 1. Trợ lý AI & Tri thức Doanh nghiệp (`/settings/ai-assistant`)

Màn hình **Trợ lý AI & Tri thức Doanh nghiệp** cho phép tạo nhân vật AI CSKH, nạp tài liệu kiến thức sản phẩm/chính sách (Knowledge Base) và bật **Tự động trả lời (Auto-Reply)** theo từng kênh/tài khoản.

![Trợ lý AI & Tri thức Doanh nghiệp](./assets/08-ai-agent-knowledge-and-radar/01-ai-assistant.png)
![Danh sách AI Agents & Trợ lý Tự động](./assets/08-ai-agent-knowledge-and-radar/05-ai-agents-list.png)
![Knowledge Base Copilot](./assets/08-ai-agent-knowledge-and-radar/07-ai-copilot-knowledge.png)
![GOSO AI Engine](./assets/08-ai-agent-knowledge-and-radar/08-ai-goso.png)
![Cấu hình AI Inbound & Debounce](./assets/08-ai-agent-knowledge-and-radar/09-ai-inbound-settings.png)

### Các bước thiết lập AI tự động trả lời:
1. Vào **Cài đặt → Trợ lý AI** (`/settings/ai-assistant`).
2. **Khai báo Thông tin Doanh nghiệp & Tri thức (Knowledge Base):**
   - Nhập mô tả sản phẩm/dịch vụ, chính sách bảo hành/vận chuyển, bảng giá và câu hỏi thường gặp (FAQ) để AI trả lời đúng ngữ cảnh.
3. **Cấu hình Agent & Prompt:**
   - Đặt tên AI, giọng điệu (chuyên nghiệp/thân thiện), độ trễ gộp tin nhắn (Debounce) và giới hạn độ dài phản hồi.
4. **Gắn Agent vào Kênh & Bật Auto-Reply:**
   - Chọn từng tài khoản (Zalo, Facebook, Telegram, WhatsApp, Webchat) và bật công tắc **Auto-Reply** để AI tự động phản hồi khi khách nhắn tin.

---

## 2. Agent Hands & Ủy quyền Tự trị (`/settings/agent-hands`)

Màn hình **Agent Hands** quản lý các hành động (Tool/Skill) mà AI được phép tự thực thi hoặc yêu cầu nhân viên duyệt trước khi chạy (tạo đơn hàng, tra cứu tồn kho, đặt lịch hẹn, gắn thẻ khách hàng...).

![Agent Hands & Ủy quyền Tự trị](./assets/08-ai-agent-knowledge-and-radar/02-agent-hands.png)
![Hàng chờ Phê duyệt AI Approvals](./assets/08-ai-agent-knowledge-and-radar/06-ai-approvals.png)

### Các bước cấu hình:
1. Vào **Cài đặt → Agent Hands** (`/settings/agent-hands`).
2. Bật/tắt từng quyền thao tác của AI và chọn chế độ **Tự động chạy** hoặc **Chờ duyệt (Human-in-the-loop)**.
3. Kiểm tra hàng chờ các đề xuất AI cần quản trị viên phê duyệt ngay trên màn hình.

---

## 3. Radar Vận Hành & Đo Lường SLA (`/settings/ops-radar`)

Giám sát thời gian phản hồi trung bình (SLA), cảnh báo hội thoại trễ hạn và gửi báo cáo vận hành định kỳ qua Telegram/hệ thống.

![Radar Vận Hành & Đo Lường SLA](./assets/08-ai-agent-knowledge-and-radar/03-ops-radar.png)

### Các bước thiết lập:
1. Vào **Cài đặt → Ops Radar** (`/settings/ops-radar`).
2. Thiết lập ngưỡng SLA (ví dụ: cảnh báo khi tin nhắn khách chưa trả lời quá 5 phút).
3. Cấu hình nhóm Telegram / kênh nhận cảnh báo và bật báo cáo tự động.

---

## 4. Gợi ý Việc theo Số liệu (`/settings/crm/metric-advice-master`)

Cấu hình các quy tắc gợi ý hành động cho đội ngũ kinh doanh dựa trên biến động chỉ số KPI.

![Gợi ý việc theo số liệu](./assets/08-ai-agent-knowledge-and-radar/04-metric-advice.png)

### Các bước sử dụng:
1. Vào **Cài đặt → Tư vấn chỉ số** (`/settings/crm/metric-advice-master`).
2. Xem hoặc tùy chỉnh các ngưỡng chỉ số và nội dung khuyến nghị hiển thị cho nhân viên trên Dashboard.
