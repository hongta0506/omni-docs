# Device → Battery Knowledge & Hybrid RAG Plan (Pin Nam Phương)

- **Tenant:** Pin Nam Phương (`01c1c6cb-faff-4dec-a2f5-4c30f9d8d6ee`)
- **Goal:** Bổ sung dữ liệu tư vấn chính xác *thiết bị nào dùng mã pin nào* vào DB và Hybrid RAG để AI Agent trả lời chính xác tên hãng/model thiết bị, đối chiếu tồn kho thực tế và gửi link sản phẩm Pin Nam Phương.
- **Date:** 2026-12-26

## Danh sách Issues / Hạng mục

| Issue | Hạng mục | Trạng thái | Nghiệm thu |
|---|---|---|---|
| **DBR-1** | Cào & làm sạch dữ liệu tra cứu thiết bị → mã pin (loại bỏ hoàn toàn tên/link đối thủ) | `done (partial: 31/70)` | Đã lưu **2,061** thiết bị sạch từ 31/70 nhóm (`scratch/device_battery_mappings.json`). 39 nhóm còn lại tạm bị HTTP `429` từ `tracuu.pinbaohung.com`; script hỗ trợ resume sau cooldown |
| **DBR-2** | Tạo bảng Postgres `device_battery_mappings` + indexes (GIN FTS + `pg_trgm` + btree group/brand + GIN `battery_codes`) và nạp toàn bộ dữ liệu idempotent | `done` | **`2,061` rows** trên `omni_db` `.105`, index sẵn sàng |
| **DBR-3** | Nạp dữ liệu tóm tắt `nhóm × hãng` (`source_type='faq'`, `category_tag='device-compatibility'`) vào `kb_documents` + `kb_chunks` | `done` | **`281` docs/chunks** (`search_vector` tự sinh) |
| **DBR-4** | Index toàn bộ bài `content_posts` (`source_type='faq'`, `category_tag='tin-tuc-kien-thuc'`) của Pin Nam Phương vào `kb_documents` + `kb_chunks` | `done` | **`98/99` bài** đã publish (1 bài pure-image `<20` ký tự) |
| **DBR-5** | Kiểm thử truy vấn RAG/FTS + tổng kết kết quả vào `omni-docs` (push `origin` + `gitlab`) | `done` | `kb_documents`: `129` → **`508`**, `kb_chunks`: `129` → **`508`** (`with_fts=508`) |

## Ghi chú kiến trúc
- Dữ liệu gốc `device_battery_mappings` là lớp **lookup chính xác 100%** (có thể nối trực tiếp thành MCP/tool `lookup_device_battery` trong `omni-core-clean` ở bước sau).
- `kb_documents` + `kb_chunks` giữ gọn bằng cách gom `nhóm × hãng` thay vì tạo hàng chục nghìn doc rời rạc.
- Toàn bộ văn bản nạp vào DB/RAG đã lọc bỏ tên/URL bên thứ ba.
