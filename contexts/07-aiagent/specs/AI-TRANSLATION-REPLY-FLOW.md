# AI-TRANSLATION-REPLY-FLOW.md — Đặc tả Luồng Dịch Tin nhắn Trả lời (AI Translation Reply)

> **Context:** AI Agent, Chat Composer, Language Detection, Translation.
> **Status:** Engineering Design Doc (Updated)

## 1. Luồng xử lý chuẩn (3 Quy tắc Cốt lõi — Auto-Translate Routing)

> **Quy tắc chốt (2026-12-21):** Việc dịch tự động áp dụng thống nhất trên **mọi kênh** (Zalo, Telegram, WhatsApp, Facebook, Instagram, LINE, Webchat, Email...).

### 1.1. Ma trận quyết định 3 trường hợp
| Nguồn tin nhắn | Điều kiện ngôn ngữ | Hành vi hệ thống | Gọi AI dịch? | `metadata.is_ai_translated` |
|---|---|---|---|---|
| **AI Auto-Reply** | Mọi `customerLang` | AI tự nhận diện ngôn ngữ khách và **trả lời trực tiếp bằng đúng `customerLang`**. | Không (sinh thẳng theo ngôn ngữ khách) | `false` / không gắn |
| **Nhân viên gửi** | `staffMsgLang == customerLang` | **Gửi thẳng tự động (Zero-Token Passthrough)** nguyên văn tới khách. | **Không** | `false` / không gắn |
| **Nhân viên gửi** | `staffMsgLang != customerLang` | **Tự động dịch qua AI sang `customerLang` rồi gửi** tới khách (bất kể nhân viên gõ tiếng Việt hay ngôn ngữ bản địa khác). | **Có** | `true` (kèm `original_content`, `translation_info`) |
| **Nhân viên gửi** | `customerLang` = `unknown` (chưa đủ tin nhắn khách) | **Fail-safe passthrough** — gửi nguyên văn, không đoán bừa ngôn ngữ. | **Không** | `false` / không gắn |

### 1.2. Luồng xử lý chi tiết (Outbound Staff Reply)
1. **Detection (Context-based)**:
   - Hệ thống xác định `customerLang` từ lịch sử tin nhắn khách gần nhất trong hội thoại (có thể cache trên `conversations.metadata.customer_lang` và cho phép nhân viên chỉnh tay override).
   - Hệ thống nhận diện `staffMsgLang` của nội dung nhân viên vừa bấm gửi (dùng heuristic nhanh trước để tối ưu độ trễ, fallback AI khi ngắn/mơ hồ).
2. **Same-language Passthrough**:
   - Nếu `staffMsgLang == customerLang` (hoặc `customerLang == unknown`, hoặc tắt công tắc tự dịch ở hội thoại): **gửi thẳng ngay**, zero-token, không đi qua AI.
3. **Auto-Translate & Send (Cross-language)**:
   - Nếu `staffMsgLang != customerLang`: gọi dịch tự động sang `customerLang` (ưu tiên AI Agent / endpoint `/api/v1/ai/translate` chuyên biệt).
   - Gửi bản đã dịch tới khách trên kênh tương ứng; lưu `messages.content` = bản đã dịch và `messages.metadata` theo chuẩn `SPEC-AI-TRANS-001` để nhân viên/quản lý vẫn xem lại được bản gốc (`original_content`).
   - Nếu AI dịch lỗi/timeout: **không gửi lén sai ngôn ngữ**; trả lỗi rõ ràng để nhân viên chọn retry hoặc gửi nguyên văn.

## 2. Logic & Ràng buộc
- **Không lưu bản dịch nháp**: Nếu dùng chế độ preview thủ công trên UI, không lưu nháp vào DB.
- **Agent đóng vai trò trung tâm**: AI Auto-Reply luôn trả lời trực tiếp cùng ngôn ngữ khách; backend chịu trách nhiệm auto-translate xuyên mọi kênh khi nhân viên bấm Send.
- **Language Detection**: Ưu tiên lịch sử chat thực tế thay vì field language tĩnh; luôn hỗ trợ override thủ công theo hội thoại.
- **Cùng ngôn ngữ là zero-token**: Tuyệt đối không gọi LLM nếu `staffMsgLang == customerLang`.

## 3. Checklist triển khai
- [ ] Backend (`omni-core`): Lưu/detect `customer_lang` trên hội thoại + hỗ trợ override per-conversation (`auto_translate_enabled`, `target_lang`).
- [ ] Backend (`omni-core`): Endpoint `POST /api/v1/ai/translate` chuyên biệt (`sourceLang`, `targetLang`, `text`, `conversationId`).
- [ ] Backend (`omni-core`): Hook auto-translate vào pipeline gửi tin nhân viên (outbound): `staffMsgLang == customerLang` → gửi thẳng; `staffMsgLang != customerLang` → tự dịch sang `customerLang` rồi gửi + lưu `metadata`.
- [ ] AI Auto-Reply (`omni-core` / GOSO): Prompt/context đảm bảo AI trả lời trực tiếp đúng ngôn ngữ khách (`customerLang`).
- [ ] Frontend (`omni-web-next`): Persist công tắc auto-translate & `targetLang` theo hội thoại lên backend (thay vì state RAM cục bộ).
- [ ] Frontend (`omni-web-next`): Hiển thị rõ badge `customerLang` / `Tự dịch: vi → en` và vẫn giữ preview/override thủ công.

## 4. Metadata Standard & Sync Representation (SPEC-AI-TRANS-001)

### 4.1. Payload & Metadata Schema
Mỗi tin nhắn gửi qua cơ chế dịch tự động (AI Auto-Translate Reply) lưu tại `messages.metadata`:
```json
{
  "is_ai_translated": true,
  "original_content": "Chào bạn, đơn hàng của bạn đã gửi.",
  "translation_info": {
    "from": "vi",
    "to": "en",
    "provider": "ai_agent"
  }
}
```

### 4.2. Nguyên tắc hiển thị trên CRM (chỉ áp dụng cho Next.js omni-web-next)
- **Cột `content` trong DB**: Luôn lưu nội dung đã dịch (ngôn ngữ đích của khách) để khi sync về hoặc gửi đi đều thống nhất.
- **Bong bóng chat (`MessageBubble`):**
  - Hiển thị chữ chính: Nội dung đã dịch (`message.content`).
  - Phụ đề nguồn (Translation Pill): Dưới nội dung có dòng text nhỏ mờ `text-slate-500 text-xs` kèm icon 🌐:
    *`Đã dịch từ: "Chào bạn, đơn hàng của bạn đã gửi."`*
  - Hỗ trợ nút/icon bấm để đảo vị trí hiển thị (toggle view gốc / dịch).
- **Lưu ý nghiệp vụ:** `omni-web` (Vue 3 legacy) **KHÔNG** triển khai tính năng này, chỉ hỗ trợ trên `omni-web-next` và `omni-core`.

## 5. Persistence & Inbound Translation Requirements (SPEC-AI-TRANS-002)

### 5.1. Persistence Compliance (Server & Local)
- **Server-side**: Metadata dịch thuật (`is_ai_translated`, `original_content`, `translation_info`) bắt buộc lưu vào cột `metadata` (JSONB) trong DB. Tuyệt đối không filter hoặc strip metadata này khi truyền qua API/Socket.
- **Client-side (IndexedDB)**: Schema `localDb.messages` phải hỗ trợ field `metadata`. Khi deduplicate tin nhắn giữa cache và delta (API), phải dùng deep merge để bảo tồn metadata này sau mỗi lần reload trang.

### 5.2. Inbound Translation (Dịch tin nhắn khách)
- Đối với tin nhắn khách hàng gửi đến (Inbound), Frontend cần cung cấp nút bấm hoặc tag **"Dịch"** (Translate) ngay dưới bong bóng chat nếu ngôn ngữ tin nhắn khác tiếng Việt.
- UI/UX:
  - Hiển thị nội dung gốc (tiếng khách) là mặc định.
  - Nút "Dịch" (🌐) hiển thị bên dưới.
  - Khi bấm, hiển thị nội dung tiếng Việt (đã dịch bởi AI) ngay phía dưới, kèm chú thích `Đã dịch bởi AI`.
  - Tính năng này phải dùng chung logic preview/toggle giống như luồng "AI Auto-Translate Reply" (SPEC-AI-TRANS-001).
