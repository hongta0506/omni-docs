# Runbook: System One (`Laya`) Decision Logs & Human-in-the-Loop (HITL) CSKH Escalation

- **Status:** Active (SSOT)
- **Date:** 2026-12-23
- **Related ADR:** [`../architecture/adr/ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md`](../architecture/adr/ADR-SYSTEM-ONE-LAYA-HYBRID-RAG.md)
- **Repos:** `omni-core-clean` (`system_one_decisions`, `aiagent`), `omni-web-next` (CRM Inbox, `NotificationBell`, `/ai/knowledge`)
- **Database:** `omni_db` on `.105` (`45.77.46.105`)

---

## 1. Cách kiểm tra log System One hiện tại (SQL trên `.105`)

Mọi quyết định của lớp System One (`Laya ONNX` / `shadow` / `active`) đều được ghi vào bảng **`system_one_decisions`** theo `tenant_id`.

```bash
ssh root@45.77.46.105 'docker exec -i agsale-backend-test-postgres-1 sh -c '\''psql -U "$POSTGRES_USER" -d omni_db'\'' <<'\''SQL'\''
-- 1) Tổng quan 24h gần nhất theo tenant
SELECT tenant_id,
       COUNT(*) AS total_24h,
       to_char(MAX(created_at) AT TIME ZONE '\''Asia/Ho_Chi_Minh'\'', '\''YYYY-MM-DD HH24:MI:SS'\'') AS latest_vn
FROM system_one_decisions
WHERE created_at > NOW() - INTERVAL '\''24 hours'\''
GROUP BY tenant_id
ORDER BY total_24h DESC;

-- 2) Xem 20 quyết định mới nhất
SELECT to_char(created_at AT TIME ZONE '\''Asia/Ho_Chi_Minh'\'', '\''MM-DD HH24:MI:SS'\'') AS vn_time,
       conversation_id,
       gate,
       decision,
       confidence,
       mode,
       human_correction
FROM system_one_decisions
WHERE tenant_id = '\''01c1c6cb-faff-4dec-a2f5-4c30f9d8d6ee'\''
ORDER BY created_at DESC
LIMIT 20;
SQL'
```

*(Lưu ý: kiểm tra tên cột thực tế bằng `\d system_one_decisions` nếu schema vừa được migration cập nhật.)*

### Các chỉ số cần theo dõi hàng tuần
1. **Tỷ lệ fallback / escalation (`handoff_rate`)**: quá cao (>35%) nghĩa là thiếu KB card hoặc ngưỡng confidence quá gắt; quá thấp (<2%) với câu hỏi khó nghĩa là AI đang tự trả lời liều.
2. **Tỷ lệ `post_gen_grounding_judge` cảnh báo mâu thuẫn giá/tồn kho**: mục tiêu `< 1%` (đảm bảo AI chỉ dùng tồn kho realtime từ `lookup_products` / `check_product_inventory`).
3. **Tỷ lệ `human_correction` (RLCD dataset)**: số ca nhân viên sửa/duyệt lại để định kỳ tinh chỉnh prompt/KB hoặc fine-tune Laya.

---

## 2. Luồng Human-in-the-Loop (HITL) khi khách hỏi ngoài lề / điểm thấp

```mermaid
flowchart TD
    Msg["Tin nhắn khách hàng"] --> S1["System One (Laya)<br/>Intent / Off-topic / Grounding Score"]
    S1 --> Check{"Khiếu nại / Ngoài lề /<br/>Confidence thấp / Chưa có dữ liệu?"}
    Check -- "Không (Đủ dữ liệu & confidence đạt)" --> AI["AI tra DB realtime<br/>& trả lời kèm link + ảnh"]
    Check -- "Có (Cần nhân viên trực)" --> Hold["Chuyển conversation sang<br/>HUMAN_TAKEN_OVER (AI tạm dừng)"]
    Hold --> Notify["Tạo notification DB + Socket.IO<br/>-> NotificationBell góc phải CRM<br/>(tùy chọn đẩy Zalo/Telegram trực ban)"]
    Notify --> Staff["Nhân viên trực vào reply khách"]
    Staff --> Feedback["1-click Save to KB / ghi nhận human_correction<br/>-> làm giàu RAG & tập dữ liệu RLCD"]
```

### Quy tắc kích hoạt escalation bắt buộc
| Tình huống | Hành động AI | Trạng thái hội thoại | Thông báo nhân viên |
|---|---|---|---|
| Khiếu nại, bảo hành, hoàn tiền, giận dữ | Xin lỗi ngắn gọn & báo chuyển nhân viên trực | `HUMAN_TAKEN_OVER` | `P0` real-time (`NotificationBell` + badge đỏ + optional Zalo/Telegram) |
| Câu hỏi ngoài lề / ngoài phạm vi catalog | Không bịa câu trả lời; hỏi làm rõ hoặc chuyển trực ban | `HUMAN_TAKEN_OVER` | `P1` real-time trong hàng đợi Inbox |
| Confidence System One dưới ngưỡng (ví dụ `< 0.65`) hoặc Grounding Judge phát hiện mâu thuẫn | Chặn gửi câu trả lời rủi ro; chuyển nhân viên duyệt | `HUMAN_TAKEN_OVER` | `P1` real-time + gắn cờ `needs_human_review` |
| Khách yêu cầu gặp nhân viên trực tiếp | Chuyển ngay lập tức | `HUMAN_TAKEN_OVER` | `P0` real-time |

### Điều kiện chống spam / mất khách
- Mỗi hội thoại chỉ bắn notification escalation **1 lần** khi chuyển trạng thái sang `HUMAN_TAKEN_OVER` (không spam mỗi tin nhắn tiếp theo của khách).
- Có nút **"Trả lại cho AI"** trong header chat CRM khi nhân viên đã xử lý xong.
- Thời gian SLA: nếu chưa có nhân viên nhận sau `N` phút (config theo tenant), nhắc lại qua kênh trực ban (Zalo/Telegram).

---

## 3. Kế hoạch triển khai API & UI (Follow-up Issues)
- **Backend (`omni-core`):** API đọc log `GET /api/v1/ai/system-one/decisions` (lọc theo `tenant_id`, `gate`, `date`, `needs_review`), endpoint ghi `human_correction`, và tự động trigger `HUMAN_TAKEN_OVER` + notification khi đạt ngưỡng escalation.
- **CRM Frontend (`omni-web-next`):** Màn hình xem log System One (kèm bộ lọc & metric `handoff_rate`), badge hàng đợi **Cần trực ban** trên Inbox & `NotificationBell`, và nút 1-click **"Lưu vào KB / Đánh dấu đúng-sai"**.
