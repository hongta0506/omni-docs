# Archive — Tài liệu Di trú Lịch sử (Legacy ZaloCRM v1)

> Thư mục lưu giữ nguyên vẹn các tài liệu tham chiếu từ hệ thống tiền nhiệm **ZaloCRM v1** (Fastify / Node.js / Prisma) sau khi hoàn tất quy hoạch và di trú sang **Omni Core (Golang Clean DDD)**. Tách riêng khỏi thư mục kiến trúc hiện hành để giữ repo gọn nhẹ nhưng vẫn tra cứu đầy đủ khi đối soát.

---

## Danh mục tài liệu lưu trữ (`legacy-zalocrm/`)

| Tài liệu / Thư mục | Nội dung |
|---|---|
| [`ZALOCRM-FUNCTIONAL-CATALOG.md`](./legacy-zalocrm/ZALOCRM-FUNCTIONAL-CATALOG.md) | Catalog 792 API endpoints thô, 27 background workers và 34 modules nghiệp vụ từ codebase Fastify/Node.js cũ. |
| [`diagrams/zalocrm-system-architecture.mmd`](./legacy-zalocrm/diagrams/zalocrm-system-architecture.mmd) *(+ `.excalidraw`, `.png`, `.svg`)* | Sơ đồ kiến trúc tổng thể hệ thống ZaloCRM v1. |
| [`diagrams/zalocrm-backend-modules.mmd`](./legacy-zalocrm/diagrams/zalocrm-backend-modules.mmd) *(+ `.excalidraw`, `.png`, `.svg`)* | Sơ đồ phân rã modules backend Fastify cũ. |
| [`diagrams/zalocrm-data-model.mmd`](./legacy-zalocrm/diagrams/zalocrm-data-model.mmd) *(+ `.excalidraw`, `.png`, `.svg`)* | Sơ đồ mô hình dữ liệu Prisma cũ. |

> **Lưu ý:** Dữ liệu quét JSON phục vụ script đối soát tự động vẫn giữ nguyên tại [`../migration/PROD-ROUTES-AUDIT.json`](../migration/PROD-ROUTES-AUDIT.json).
