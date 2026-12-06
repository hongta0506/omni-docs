# Storefront Bounded Context (`internal/storefront`)

> Bounded Context thứ 9 của Omni Core. Phụ trách toàn bộ hành trình thương mại tự phục vụ cho **shopper bên ngoài** và vận hành đơn Website trong CRM: giỏ hàng (`cart`), phiên chốt đơn (`checkout`), giữ hàng & tồn kho, mã giảm giá & khuyến mãi (`coupon`, `promotion`, `discount`), đơn hàng Storefront (`order`, `accountorder`, `adminorder`), cấu hình thanh toán/VAT, và đối soát chuyển khoản ngân hàng (`reconciliation`, `bankmail`).
>
> **Trạng thái:** **ĐÃ TRIỂN KHAI** (`omni-core/internal/storefront/`).
> **Đặc tả kiến trúc tham chiếu:** [`specs/STOREFRONT-BC9-SPEC.md`](./specs/STOREFRONT-BC9-SPEC.md), [`specs/STOREFRONT-COUPON-VOUCHER-SPEC.md`](./specs/STOREFRONT-COUPON-VOUCHER-SPEC.md), [`specs/BANK-EMAIL-RECONCILIATION-SPEC.md`](./specs/BANK-EMAIL-RECONCILIATION-SPEC.md), [`specs/ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md`](./specs/ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md), [`specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md`](./specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md), [`specs/BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md`](./specs/BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md).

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
- [`business-spec.md`](./business-spec.md), [`repository-port.md`](./repository-port.md), [`usecases.md`](./usecases.md), [`workflows.md`](./workflows.md), [`test-matrix.md`](./test-matrix.md) — Đặc tả đầy đủ BC09 Storefront.
- [`specs/STOREFRONT-BC9-SPEC.md`](./specs/STOREFRONT-BC9-SPEC.md), [`specs/STOREFRONT-COUPON-VOUCHER-SPEC.md`](./specs/STOREFRONT-COUPON-VOUCHER-SPEC.md), [`specs/PAYMENT-METHODS-ADAPTER-SPEC.md`](./specs/PAYMENT-METHODS-ADAPTER-SPEC.md), [`specs/BANK-EMAIL-RECONCILIATION-SPEC.md`](./specs/BANK-EMAIL-RECONCILIATION-SPEC.md) — Các đặc tả chuyên sâu Storefront, Coupon, Payment & Bank Email Reconciliation.
- [`specs/ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md`](./specs/ECOM-ORDER-LIFECYCLE-LOGISTICS-AND-ADMIN-UI-SPEC.md) (`SPEC-STOREFRONT-ECOM-FLOW-001`) — **Full Flow E-Commerce Storefront**: Hợp nhất Bank Mail `1–3 phút` đa tenant, Chat Order + VietQR, Vòng đời đơn 3 trục, Track Logs `storefront_order_events`, Tích hợp Logistics đa hãng + Rule tính phí ship & Thiết kế nút bấm nhân viên CRM.
- [`specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md`](./specs/VIETQR-LIBRARY-SALES-CLOSING-AND-INVENTORY-FLOW-SPEC.md) (`SPEC-ECOM-QR-SALES-INV-001`) — **Thư Viện VietQR Nội Bộ (`pkg/vietqr`) & Chốt Đơn – Tồn Kho Đa Kênh**: Sinh EMVCo TLV + PNG + TransferCardPNG theo `OrderCode`, sửa `quote.go`, giữ kho `ReserveBatch`, Bank Mail 1–3p trừ kho thực (`CommitReservation`) & đồng bộ ERP đa chiều.
- [`../../architecture/INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md`](../../architecture/INTEGRATION-HUB-AND-CUSTOM-CONNECTOR-SPEC.md) (`SPEC-ARCH-INTEGRATION-HUB-001`) — **Hybrid Integration Hub & Custom Connector**: Cho phép cắm `CustomHTTPCarrierAdapter` + Visual Field/Status Mapping + Dry-Run Sandbox vào `/settings/integrations`.
- [`specs/BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md`](./specs/BACKOFFICE-CRM-OPS-SALES-ACCOUNTING-PNL-SPEC.md) (`SPEC-BACKOFFICE-OPS-PNL-001`) — **Backoffice CRM**: Trung tâm Vận hành SLA, Báo cáo Doanh số đa kênh & Hoa hồng Sale, Đối soát COD Batch, Chi phí OPEX, Sổ VAT/MISA & Báo cáo Lời Lãi P&L (`BIGINT` minor units + RBAC `accounting:pnl:view`).
