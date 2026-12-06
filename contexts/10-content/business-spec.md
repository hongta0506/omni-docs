# Business Specification — `internal/content`

> Đặc tả nghiệp vụ Bounded Context 10 (`Content`) — phục vụ quản trị bài viết, trang tĩnh và khối nội dung Website Storefront.

## 1. Mục tiêu nghiệp vụ
1. Cung cấp hệ thống CMS gọn nhẹ cho bài viết Blog/Tin tức (`posts`), trang tĩnh (`pages` như Giới thiệu, Chính sách bảo hành) và khối nội dung (`blocks`) hiển thị trên Storefront.
2. Đảm bảo tương thích đường dẫn SEO khi di trú từ WordPress (`wordpressSlug`), lưu nguyên vẹn cấu trúc JSON `body_blocks`.

## 2. Quy tắc nghiệp vụ cốt lõi
- Chỉ nội dung ở trạng thái `published` (`StatusPublished`) mới được trả ra ở các endpoint public (`/api/v1/content/posts`, `/api/v1/content/pages`).
- Mọi nội dung `published` bắt buộc có `published_at`.
- Cô lập dữ liệu theo `tenant_id`: bản nháp (`draft`) của tenant khác trả về `ErrNotFound` để không lộ sự tồn tại.
