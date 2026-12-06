# Storefront Bounded Context (`internal/storefront`)

> Bounded Context thứ 9 của Omni Core. Phụ trách toàn bộ hành trình thương mại tự phục vụ cho **shopper bên ngoài** và vận hành đơn Website trong CRM: giỏ hàng (`cart`), phiên chốt đơn (`checkout`), giữ hàng & tồn kho, mã giảm giá & khuyến mãi (`coupon`, `promotion`, `discount`), đơn hàng Storefront (`order`, `accountorder`, `adminorder`), cấu hình thanh toán/VAT, và đối soát chuyển khoản ngân hàng (`reconciliation`, `bankmail`).
>
> **Trạng thái:** **ĐÃ TRIỂN KHAI** (`omni-core/internal/storefront/`).
> **Đặc tả kiến trúc tham chiếu:** [`../../architecture/STOREFRONT-BC9-SPEC.md`](../../architecture/STOREFRONT-BC9-SPEC.md), [`../../architecture/STOREFRONT-COUPON-VOUCHER-SPEC.md`](../../architecture/STOREFRONT-COUPON-VOUCHER-SPEC.md), [`../../architecture/BANK-EMAIL-RECONCILIATION-SPEC.md`](../../architecture/BANK-EMAIL-RECONCILIATION-SPEC.md).

---

## 1. Thông Tin Quy Chuẩn

| Mục | Giá trị |
|---|---|
| **Package Go** | `omni-core/internal/storefront` |
| **Tầng** | `domain/`, `application/`, `infrastructure/`, `interfaces/http/` |
| **Subdomains (`domain/`)** | `auth`, `cart`, `checkout`, `content`, `coupon`, `discount`, `order`, `payment`, `promotion`, `reconciliation`, `shopper` |
| **Application Modules** | `accountorder`, `adminorder`, `bankmail`, `cart`, `checkout`, `content`, `coupon`, `discount`, `order`, `ordersource`, `payment`, `promotion`, `reconciliation`, `shopper` |
| **Mount** | Trong `cmd/server`, cùng HTTP mux chính |

---

## 2. Trách Nhiệm Chính

1. **Giỏ hàng & Hợp nhất giỏ (`cart`, `cart_merge`):** Quản lý giỏ hàng guest và hợp nhất (`mergeCart`) khi shopper đăng nhập.
2. **Checkout & Giữ hàng (`checkout`, `reserve`):** Tính giá (`price_cart`), giữ tồn kho tạm thời, tạo đơn hàng và hết hạn phiên checkout (`expire`).
3. **Mã giảm giá & Khuyến mãi (`coupon`, `promotion`, `discount`):** Phát hành batch coupon, import/export mã, kiểm tra điều kiện áp mã (`quote`), khuyến mãi tự động và sổ cái chiết khấu (`discount_ledger`).
4. **Đơn hàng & Thanh toán (`order`, `adminorder`, `accountorder`, `shopper_orders`, `payment`):** Quản trị đơn Storefront trong CRM, xác nhận đơn, webhook thanh toán, sinh QR chuyển khoản và cấu hình phương thức thanh toán/VAT.
5. **Đối soát Email Ngân hàng (`bankmail`, `reconciliation`):** Worker đọc email biến động số dư, parse giao dịch, khớp tự động hoặc thủ công (`match`/`ignore`) với đơn chờ thanh toán.
6. **Đồng bộ nguồn đơn bên ngoài (`order_sources`):** Cấu hình và đồng bộ nguồn đơn từ hệ thống bán lẻ/POS.

---

## 3. Tài Liệu Trong Context Này

- [`domain-spec.md`](./domain-spec.md) — Các subdomain, invariants và phân rã domain trong `internal/storefront/domain/`.
- [`api-mapping.md`](./api-mapping.md) — Danh sách HTTP handlers & endpoints thực tế trong `internal/storefront/interfaces/http/`.
