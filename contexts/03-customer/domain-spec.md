# Domain Specification — `internal/customer`

> Nguồn sự thật: `omni-core/internal/customer/domain/`

## 1. Cấu Trúc Domain Subpackages (`internal/customer/domain/`)

| Subpackage | Trách nhiệm cốt lõi |
|---|---|
| `contact/`, `contactdel/` | Aggregate `Contact` (Golden Record), khử trùng lặp, hợp nhất (`merge-into`, `duplicates`), gán nhân viên, xóa mềm |
| `account/`, `ahdept/` | Doanh nghiệp B2B (`Account`), liên kết nhiều `Contact` vào một `Account`, phân quyền theo phòng ban |
| `leadintake/`, `leadpool/`, `lpoolrule/`, `lpooldash/`, `lpoollist/`, `distlog/` | Tiếp nhận lead đầu vào, bể phân phối Lead Pool (Round-Robin / Rule-based), nhật ký chia lead |
| `scoring/`, `objectscoring/`, `rfm/` | Chấm điểm khách hàng (Lead Scoring Engine), tính điểm RFM (Recency, Frequency, Monetary) & phân hạng |
| `appointment/` | Lịch hẹn với khách hàng, nhắc lịch tự động & cập nhật trạng thái |
| `customerlist/`, `audiencelist/`, `custlist*` | Tập danh sách khách hàng tĩnh/động phục vụ Broadcast & CSKH |
| `notes/`, `timeline/`, `crmtl/`, `ledger/` | Ghi chú nội bộ, dòng thời gian tương tác 360° & lịch sử chăm sóc |

## 2. Invariants Cốt Lõi

1. **Cô lập theo `tenant_id`:** Mọi truy vấn và thao tác hợp nhất (`Contact`, `Account`, `LeadPool`) chỉ hợp lệ trong cùng `tenant_id`.
2. **Golden Record & Channel Identity ("2 cuốn sổ"):** Một `Contact` có thể liên kết với nhiều danh tính kênh (Zalo UID, Facebook PSID, Telegram ID, Phone/Email, Storefront Shopper) nhưng không được tự ý ghi đè dữ liệu kênh gốc.
3. **Merge an toàn:** Khi gộp hai `Contact` trùng lặp, toàn bộ `conversations`, `deals`, `orders`, `appointments` và `notes` phải trỏ về `Contact` đích không mất dữ liệu.
4. **Phân phối Lead minh bạch:** Mỗi lượt phân bổ từ `LeadPool` phải ghi lại `distlog` để truy vết nhân viên nhận lead và thời điểm nhận.

## 3. Tài Liệu Chuyên Sâu Liên Quan
- [`lead-scoring-domain-and-api-spec.md`](./lead-scoring-domain-and-api-spec.md)
- [`rfm-domain-and-api-spec.md`](./rfm-domain-and-api-spec.md)
