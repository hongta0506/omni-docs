# Workflows — `internal/storefront`

## 1. Luồng Giỏ Hàng → Hợp Nhất → Checkout & Giữ Hàng

```mermaid
sequenceDiagram
    participant Shopper as Shopper (Browser)
    participant Cart as Cart Application
    participant Checkout as Checkout Application
    participant Inv as Stock / Reservation

    Shopper->>Cart: Thêm / cập nhật sản phẩm (guest_token)
    opt Shopper đăng nhập
        Shopper->>Cart: POST cart/merge (guest_token -> shopper_id)
        Cart-->>Shopper: Hợp nhất giỏ thành công
    end
    Shopper->>Checkout: POST checkout (kèm couponCode nếu có)
    Checkout->>Checkout: price_cart + đánh giá promotion/coupon
    Checkout->>Inv: Reserve tồn kho theo phiên checkout
    Inv-->>Checkout: Giữ chỗ thành công
    Checkout-->>Shopper: Trả đơn hàng + mã QR thanh toán (qrSVG)
```

## 2. Luồng Đối Soát Chuyển Khoản Ngân Hàng (`bankmail` → `reconciliation`)

```mermaid
flowchart LR
    Email["Email Biến Động Số Dư"] -->|"POST /api/v1/internal/bank-email"| Parse["bankmail.Parse"]
    Parse -->|"Trích xuất số tiền + nội dung CK"| Match{"bankmail.Match"}
    Match -->|"Khớp mã đơn & số tiền"| Paid["Cập nhật đơn hàng: Đã thanh toán"]
    Match -->|"Chưa chắc chắn / Sai nội dung"| Queue["Hàng chờ Đối soát (/orders/reconciliation)"]
    Queue -->|"Admin bấm Match/Ignore"| Resolved["Cập nhật trạng thái matched / ignored"]
```
