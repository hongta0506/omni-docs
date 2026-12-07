# Hướng Dẫn Sử Dụng — Cụm 11: Backoffice Vận Hành, Doanh Số & Kế Toán Lãi Lỗ

> **Phạm vi màn hình:** Trung tâm Điều phối Vận hành & SLA (`/backoffice/operations`), Doanh số & Hoa hồng Đa kênh (`/backoffice/sales`), Kế toán Lãi lỗ & Khóa kỳ (`/backoffice/accounting`) và Đối soát COD Vận chuyển (`/orders/cod-reconciliation`).
> **Cổng tài liệu chính thức:** [`/tutorial`](/tutorial) (tài liệu tích hợp trên cả `crmlocal` và `workplace`)

---

## 1. Trung tâm Điều phối Vận hành & SLA (`/backoffice/operations`)

Màn hình **Trung tâm Điều phối Vận hành & SLA** giúp đội ngũ vận hành giám sát **8 điểm nghẽn SLA đơn hàng theo thời gian thực**, theo dõi sức khỏe kết nối Bank Mail / ERP / Webhook hãng vận chuyển và xử lý hàng loạt đơn hàng.

### Các khu vực chính trên màn hình:
1. **Thanh sức khỏe tích hợp thời gian thực:**
   - **Bank Mail (1–3 phút):** Trạng thái đọc email biến động số dư tự động.
   - **Đồng bộ ERP:** Tình trạng đẩy đơn/tồn kho sang phần mềm kế toán/ERP.
   - **Webhook Hãng vận chuyển:** Trạng thái nhận cập nhật hành trình từ GHN, GHTK, Viettel Post, J&T, SPX, Ahamove.
2. **8 Thẻ Điểm nghẽn SLA:**
   - *CK sắp hết hạn (< 6h)*, *Paid / COD chờ duyệt (> 15p)*, *Chưa đóng gói (> 2h)*, *Chờ bàn giao ship (> 24h)*, *Giao hàng thất bại*, *Hàng hoàn chờ nhập kho*, *Chờ hoàn tiền khách*, *Tồn kho thấp / Lệch ERP*.
   - Nhấn vào từng thẻ để lọc nhanh danh sách đơn bị nghẽn tương ứng.
3. **Thao tác hàng loạt (Batch Actions):**
   - Tick chọn nhiều đơn hàng → nhấn **Tạo Picklist gộp** để in phiếu nhặt hàng hoặc **Đẩy vận đơn hàng loạt** sang hãng ship.

---

## 2. Doanh số & Hoa hồng Đa kênh (`/backoffice/sales`)

Màn hình **Doanh số & Hoa hồng Đa kênh** tổng hợp doanh thu, tỷ lệ chuyển đổi và bảng tính hoa hồng cho nhân viên kinh doanh theo khoảng thời gian.

### Các bước sử dụng:
1. Vào menu **Backoffice → Doanh số & Hoa hồng** (`/backoffice/sales`).
2. Chọn khoảng ngày (`Từ ngày` – `Đến ngày`), kênh bán hoặc nhân viên phụ trách.
3. Theo dõi các chỉ số tổng hợp: doanh thu thuần, số đơn thành công, giá trị đơn trung bình (AOV), tỷ lệ hoàn/hủy và hoa hồng tạm tính theo từng nhân viên.

---

## 3. Kế toán Lãi lỗ & Khóa kỳ (`/backoffice/accounting`)

Màn hình **Kế toán Lãi lỗ** dành cho bộ phận tài chính/kế toán (yêu cầu quyền `accounting:pnl:view`) để kiểm tra giá vốn (COGS), chi phí vận chuyển/marketing, lợi nhuận ròng (P&L) và thực hiện **Khóa kỳ kế toán**.

### Các bước thực hiện:
1. Vào menu **Backoffice → Kế toán & Lãi lỗ** (`/backoffice/accounting`).
2. Rà soát báo cáo Lãi lỗ theo kỳ (Doanh thu, Giá vốn, Phí ship, Phí COD, Chi phí khác, Lợi nhuận ròng).
3. Nếu cần kiểm tra công nợ COD từng vận đơn, nhấn **Mở đối soát COD** để chuyển nhanh sang `/orders/cod-reconciliation`.
4. Sau khi chốt số liệu, nhấn **Xuất báo cáo** hoặc **Khóa kỳ kế toán**.
   - *Lưu ý:* Khi kỳ đã khóa (`ERR_ACCOUNTING_PERIOD_LOCKED`), hệ thống sẽ chặn mọi thao tác sửa chi phí, đối soát COD hoặc ghi đè số liệu trong kỳ đó.

---

## 4. Đối soát COD Vận chuyển (`/orders/cod-reconciliation`)

Màn hình **Đối soát COD Vận chuyển** đối chiếu tiền thu hộ (COD) mà hãng vận chuyển báo về với giá trị đơn hàng trên CRM để phát hiện lệch phí hoặc thiếu tiền đối soát.

### Các bước thực hiện:
1. Vào **Bán hàng / Backoffice → Đối soát COD Vận chuyển** (`/orders/cod-reconciliation`).
2. Lọc theo hãng vận chuyển, trạng thái đối soát (*Khớp, Lệch tiền, Chờ đối soát*) và khoảng thời gian giao hàng.
3. Kiểm tra từng mã vận đơn, xác nhận đối soát hoặc gắn cờ xử lý chênh lệch với bưu cục/hãng ship.
