# Hướng Dẫn Sử Dụng Toàn Bộ Hệ Thống CRM AI (User Guide)

> Bộ tài liệu hướng dẫn sử dụng chi tiết từng bước (kèm ảnh chụp màn hình thực tế từ hệ thống CRM) chia theo **14 cụm nghiệp vụ** bao phủ toàn bộ nền tảng **Admatrix Omni CRM AI**.
> **Cổng tài liệu chính thức:** [`/tutorial`](/tutorial) (tài liệu tích hợp trên cả `crmlocal` và `workplace`)

---

## Mục Lục Theo Cụm Chức Năng

| STT | Cụm Nghiệp Vụ | Phạm Vi Màn Hình Chính | Tài Liệu |
|---|---|---|---|
| **01** | **Quét Zalo & Kết Nối Kênh Zalo** *(Mới làm lại)* | Tài khoản Zalo (`/channels/zalo`), Bạn bè (`/friends`), Nhóm (`/groups`), Quét nhóm & thành viên (`/marketing/group-scan`), Zalo OA/Bot, Thẻ Zalo 2 chiều, Trần an toàn SDK | [01-zalo-scan-and-channels.md](./01-zalo-scan-and-channels.md) |
| **02** | **Sản Phẩm, Tồn Kho Website, Bảng Giá & Khuyến Mãi** *(Mới bổ sung)* | Sản phẩm (`/products`), Tồn kho Website (`/products/inventory`), Bảng giá (`/pricebook`), Mã giảm giá (`/promotions/coupons`), Khuyến mãi tự áp (`/promotions/promotions`), POS/Bán lẻ (`/settings/retail`) | [02-products-inventory-and-pricing.md](./02-products-inventory-and-pricing.md) |
| **03** | **Content Website, Media & Mạng Xã Hội** *(Mới bổ sung)* | Nội dung Website Storefront (`/storefront/content`), Kho Phương Tiện DAM (`/media`), Đăng bài Mạng xã hội (`/social/posts`) | [03-content-media-and-social.md](./03-content-media-and-social.md) |
| **04** | **Tổng Quan Dashboard & Hộp Thư Hợp Nhất** | Dashboard (`/dashboard`), Hộp thư hợp nhất (`/chat`), Hộp thư Facebook (`/inbox/facebook`) | [04-dashboard-and-unified-inbox.md](./04-dashboard-and-unified-inbox.md) |
| **05** | **Khách Hàng, Tổ Chức, Phễu Cơ Hội & Leads** | Khách hàng (`/contacts`), Doanh nghiệp (`/accounts`), Phễu Deals (`/deals`), Giai đoạn phễu, Phân khúc mua hàng, Lead đình trệ (`/leads/stuck`) | [05-customers-deals-and-leads.md](./05-customers-deals-and-leads.md) |
| **06** | **Đơn Hàng, Đơn Website, Đối Soát & Báo Giá** | Đơn hàng (`/orders`), Đơn Website (`/orders/storefront`), Đối soát ngân hàng (`/orders/reconciliation`), Báo giá (`/quotes`), Hợp đồng (`/contracts`), Đơn chưa gắn khách | [06-orders-quotes-and-reconciliation.md](./06-orders-quotes-and-reconciliation.md) |
| **07** | **Marketing Tự Động, CSKH & Lịch Hẹn** | Triggers, Sequences, Khối nội dung, Mẫu tin gõ tắt, Phiên CSKH, Bám đuổi thủ công, Broadcasts, Tệp khách hàng, Lịch hẹn & Công việc | [07-marketing-automation-and-appointments.md](./07-marketing-automation-and-appointments.md) |
| **08** | **Trợ Lý AI, Knowledge Base, Agent Hands & Ops Radar** | Trợ lý AI & Tri thức (`/settings/ai-assistant`), Agent Hands (`/settings/agent-hands`), Ops Radar (`/settings/ops-radar`), Tư vấn chỉ số | [08-ai-agent-knowledge-and-radar.md](./08-ai-agent-knowledge-and-radar.md) |
| **09** | **Đa Kênh Khác & Báo Cáo Phân Tích** | Telegram, WhatsApp, Facebook, Cấu hình Webchat Website, DLQ, Báo cáo Tổng quan / Dàn nick / Tương tác / Kiểm toán & BI Analytics | [09-other-channels-and-reports.md](./09-other-channels-and-reports.md) |
| **10** | **Cài Đặt Tổ Chức, Nhân Sự, Phân Quyền & Hệ Thống** | Cài đặt chung, Hồ sơ cá nhân (`/settings/personal/*`), Tổ chức, Nhân sự, Phòng ban, RBAC, Quota, Billing, Thanh toán, Tags, Scoring, Lead Pool, Rate Limit, Audit Logs, API | [10-organization-and-system-settings.md](./10-organization-and-system-settings.md) |
| **11** | **Backoffice Vận Hành, Doanh Số & Kế Toán Lãi Lỗ** *(Mới bổ sung)* | Trung tâm Điều phối Vận hành SLA (`/backoffice/operations`), Doanh số & Hoa hồng (`/backoffice/sales`), Kế toán Lãi lỗ & Khóa kỳ (`/backoffice/accounting`), Đối soát COD (`/orders/cod-reconciliation`) | [11-backoffice-operations-sales-accounting.md](./11-backoffice-operations-sales-accounting.md) |
| **12** | **Trình Duyệt Worker, Crawler & Kho Spy Đối Thủ** *(Mới bổ sung)* | Browser Workers (`/channels/browser-workers`), Crawler Sharding (`/channels/browser-workers/crawler`), Instagram & TikTok noVNC, Kho Spy Đối Thủ (`/social/spy`), Hạ tầng Worker (`/settings/worker-infra`) | [12-browser-workers-crawler-and-spy.md](./12-browser-workers-crawler-and-spy.md) |
| **13** | **Kênh LINE & Sức Khỏe Kênh** *(Mới bổ sung)* | LINE Cá nhân (`/channels/line`), LINE OA (`/channels/line/oa`), Sức khỏe Webhook (`/channels/[type]/health`), Hồ sơ & Định danh Kênh (`/channels/profile`) | [13-line-channel-and-health.md](./13-line-channel-and-health.md) |
| **14** | **Integration Hub, Custom Connector, ERP, Vận Chuyển & Egress** *(Mới bổ sung)* | Integration Hub (`/integrations`), Custom Connector & Sandbox (`/settings/integrations/custom`), ERP (`/settings/integrations/erp`), Vận chuyển (`/settings/shipping`), Egress Proxy (`/egress`, `/duong-ra`) | [14-integration-hub-erp-shipping-and-egress.md](./14-integration-hub-erp-shipping-and-egress.md) |
