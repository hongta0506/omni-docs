# Identity Resolution Graph: Cross-Channel Dedup (Phone/Email) & Smart Merge Specification

> **Document Code:** `SPEC-CRM-IDENTITY-DEDUP-003`
> **Status:** Approved Blueprint (SSOT)
> **Scope:** `omni-core` (BC 3 `customer/identityresolution` & `customer/contact`, BC 2 `channel/routing` & `channel/zalo|telegram|whatsapp|fbsocial`), `omni-web-next` (optional duplicate warning badge in Link/Promote modal)
> **Related Specs:** [`ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md`](../architecture/adrs/ADR-LEAD-VS-CUSTOMER-LIFECYCLE-SPEC.md), [`STANDARD-GITHUB-ISSUE-SPECIFICATION.md`](../architecture/STANDARD-GITHUB-ISSUE-SPECIFICATION.md)
> **Last Updated:** 2026-12-14

---

## 1. Bối cảnh & Mục tiêu

Hệ thống đã có bảng `contact_identities` (`UNIQUE(tenant_id, identity_type, identity_value)`) và `SmartMerge` (`MergeIntoHandler`), nhưng còn **3 lỗ hổng gây trùng lặp hồ sơ Lead/Customer khi 1 người tương tác đa nền tảng**:

1. **`ResolveInboundIdentity` chỉ tra theo `(channel_type, sender_id)`:**
   - Khi khách nhắn từ WhatsApp (`84909...@s.whatsapp.net`), Email (`a@acme.vn`), hoặc Webchat (nhập SĐT/Email), hệ thống chưa chuẩn hóa và tra thêm `("phone", E164Phone)` / `("email", lowercaseEmail)` trong `contact_identities`.
   - Hệ quả: cùng 1 người đã có SĐT/Email ở hồ sơ Zalo trước đó nhưng nhắn qua WhatsApp/Email vẫn bị coi là Stranger mới.
2. **Luồng Quét thành viên Group & Tạo Lead chưa đồng bộ upsert `contact_identities`:**
   - Khi thu thập Lead từ quét nhóm (Zalo, Telegram, WhatsApp, Facebook Group), thông tin Social ID / SĐT cần được ghi đồng thời vào `contact_identities` (`source = 'group_scan'`) để sau này khi họ nhắn 1-1 ở bất kỳ kênh nào, hệ thống tự nhận ra ngay hồ sơ Lead đã có.
3. **Thiếu phát hiện trùng SĐT / Email khi Link hoặc Cập nhật Lead/Contact:**
   - Nếu Sale nhập SĐT/Email đã thuộc về một `contact` khác trong cùng `tenant_id`, API cần trả về cảnh báo trùng (`duplicateCandidates`) để UI gợi ý **Smart Merge** (`MergeIntoHandler`) thay vì tạo 2 hồ sơ trùng SĐT/Email.

---

## 2. Đặc tả Kỹ thuật Backend (`omni-core` — BC 3 `customer` & BC 2 `channel`)

### 2.1. Multi-Key `ResolveInboundIdentity` (Phone & Email Fallback)
Trong `internal/customer/application/identityresolution/service.go`:
- Mở rộng `ResolveInboundIdentity(ctx, tenantID, channelType, senderID, externalConvID)` (hoặc nhận thêm `phoneHint, emailHint`):
  1. Tra chính xác `(channel_type, senderID)` và `(channel_type, externalConvID)` như hiện tại.
  2. Nếu chưa khớp và `channel_type == "whatsapp"` hoặc `senderID` mang dạng SĐT / JID (`@s.whatsapp.net`): trích xuất & chuẩn hóa E.164 (`NormalizeIdentityValue("phone", ...)`), tra tiếp `("phone", normPhone)` trong `contact_identities`.
  3. Nếu chưa khớp và `channel_type == "email"` (hoặc có `emailHint` hợp lệ): chuẩn hóa lowercase, tra tiếp `("email", normEmail)` trong `contact_identities`.
  4. **Quy tắc an toàn:** **Tuyệt đối không** auto-link chỉ dựa vào `display_name` (chỉ dùng tên để gợi ý ở `findLeadSuggestions`, không tự động gộp).

### 2.2. Upsert `contact_identities` ở mọi luồng Harvest Lead / Group Scan
- Đảm bảo mọi luồng tạo/cập nhật Lead từ Group Scan (Zalo, Telegram, WhatsApp, Facebook Group) đều gọi port `UpsertIdentity` (qua `identitygraph.Repository`) ghi:
  - `(channel_identity_type, external_user_id)`
  - `("phone", normPhone)` nếu có SĐT hợp lệ
  - `("email", normEmail)` nếu có Email hợp lệ
- Không thay đổi bất biến `ADR-ARCH-009`: tất cả hồ sơ tạo từ Group Scan giữ `lifecycle_stage = 'lead'`, `status = 'lead'`.

### 2.3. Kiểm tra trùng SĐT / Email & Gợi ý Smart Merge
- Trong `LinkConversation` / `PromoteLead` / `CheckDuplicateContact`:
  - Trước khi gắn SĐT/Email mới cho `contactA`, kiểm tra xem `("phone", normPhone)` hoặc `("email", normEmail)` đã thuộc `contactB` (`contactB != contactA`) trong cùng `tenant_id` chưa.
  - Nếu có trùng: trả về lỗi cấu trúc `CONFLICT` (`DUPLICATE_IDENTITY_FOUND`) kèm `duplicateContactId` & `duplicateDisplayName` (hoặc danh sách gợi ý merge) để FE cho phép gọi endpoint Smart Merge sẵn có (`POST /api/v1/contacts/merge-into`).

---

## 3. Ma trận Issue chuẩn SDLC (`SPEC-ARCH-ISSUE-001`)

| Repo | Issue | Phạm vi | Trạng thái |
|---|---|---|---|
| `hongta0506/omni-core` | [`#2472`](https://github.com/hongta0506/omni-core/issues/2472) | Multi-key `ResolveInboundIdentity` (Phone/Email), upsert `contact_identities` khi harvest group scan, & duplicate conflict detection cho Smart Merge | Todo (Project #11) |
