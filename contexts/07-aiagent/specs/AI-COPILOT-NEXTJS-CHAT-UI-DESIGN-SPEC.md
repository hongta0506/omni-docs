# Đặc Tả Thiết Kế UI/UX — Khung Chat CRM AI Copilot (Next.js / GoSO)

> **Mã tài liệu:** `SPEC-UI-COPILOT-NEXT-001`  
> **Trạng thái:** APPROVED FOR IMPLEMENTATION (2026-12-06)  
> **Hệ thống liên quan:**
> - `omni-web-next` (Next.js 16 + Tailwind CSS v4 + Geist — Issue [`#795`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/795), giữ ranh giới sạch với `#791` & `#792`)
> - `omni-web` (Vue 3.5 + Vuetify 4 `hsLight` visual parity — Issue [`#278`](https://github.com/hongta0506/omni-web/issues/278))
> - **Tài liệu liên quan:**
>   - [`./UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md`](./UNIFIED-CRM-MCP-FULL-SYSTEM-SPEC.md) (`SPEC-ARCH-MCP-FULL-001` — Unified CRM MCP Server, SSE Stream & HITL L1/L2)
>   - [`./AI-COPILOT-FLOATING-WIDGET-AND-AGENT-SELECTION-SPEC.md`](./AI-COPILOT-FLOATING-WIDGET-AND-AGENT-SELECTION-SPEC.md)
>   - [`./GOSO-OMNICORE-DUAL-TRANSPORT-SPEC.md`](./GOSO-OMNICORE-DUAL-TRANSPORT-SPEC.md) (`SPEC-ARCH-GOSO-005` — Dual-Transport gRPC/HTTP với GoSO)

---

## 1. Mockup Giao Diện Đã Duyệt (Visual Mockups)

### 1.1 Khung Chat Chính (Floating Mode — MCP Tool-Call Timeline & HITL Proposal Card)

![Khung chat CRM AI Copilot Next.js Floating Mode](./assets/copilot-nextjs-design-active.jpg)

### 1.2 Bộ 3 Trạng Thái Bổ Trợ (Empty State, Expanded Agent Picker Drawer, Docked `right-0` & Minimized Pill)

![Bộ 3 trạng thái Empty State, Agent Picker Drawer và Docked Mode](./assets/copilot-nextjs-design-states.jpg)

> **Lưu ý i18n:** Chữ hiển thị trong ảnh mockup chỉ minh họa cấu trúc layout trực quan; toàn bộ chuỗi UI thực tế khi implement bắt buộc đi qua `useI18n()` (`src/i18n/context.tsx`). Hai khối tương tác **MCP Tool-Call Timeline** và **HITL Proposal Card** giữ nguyên slot dành cho `#792`.

---

## 2. Đối Chiếu Trước & Sau (Audit-Driven Redesign)

| Thành phần | Hiện trạng đo được (`omni-web-next`) | Thiết kế chuẩn đã duyệt (`#795`) |
|---|---|---|
| **Kiến trúc file** | `src/components/ai/copilot-chat-sheet.tsx` dài **498 dòng** (sát trần 500 dòng của `rules-audit.mjs --gate`) | Tách thành 4 module gọn: `copilot-chat-sheet.tsx` (`<= 260L`), `copilot-header.tsx` (`<= 150L`), `copilot-empty-state.tsx` (`<= 120L`), `copilot-composer.tsx` (`<= 150L`) |
| **Header & Context** | Gradient đen nặng (`from-stone-900 via-slate-900 to-stone-950`), **lặp 2 lần `"AI Copilot"`** ở L360 & L365, icon `animate-pulse` gây nhiễu | Header sáng 1 hàng (`52px`, `#FFFFFF`), badge **GoSO live** (`emerald-500`) + **1 dòng ngữ cảnh trang/khách hàng**, bỏ `animate-pulse` |
| **Chọn AI Agent** | `<CopilotAgentPicker />` nhồi khối dọc `flex-col` có label + select + Save vào **giữa hàng ngang header** làm phình thanh tiêu đề | Nút pill gọn trên header (`"Agent ▾"`), bấm mới mở ngăn trượt sáng (`bg-stone-50 border-b border-stone-200`), giữ nguyên rollback an toàn của `useDefaultAgent` (`#666`) |
| **Vị trí Dock & Float** | Nhánh `isDocked` ở L348 thiếu `right-0`; floating cố định `h-[640px]` dễ cấn màn laptop nhỏ | Ghim chuẩn `right-0 top-14 bottom-0` khi docked; floating dùng `max-h-[calc(100vh-5rem)]` và giữ thứ tự sơn `#749` (sheet trước capsule) |
| **Empty State & Gợi ý** | Không có màn hình chào khi trống; `quickPrompts` cuộn ngang bị cắt chữ bởi `scrollbar-none` | `CopilotEmptyState` có biểu tượng ấm, pill ngữ cảnh CRM hiện tại và lưới 2×2 các thẻ gợi ý tự xuống dòng |
| **Bubble & Typography** | Font `text-xs` (`12px`) chật cho bảng/code/phân tích dài; nút Copy/Insert bé (`py-0.5 text-[11px]`) | Nội dung trợ lý **13.5px (`leading-6`)**, tách rõ prompt user (`stone-900`) với card trả lời (`#FFFFFF` + viền `stone-200`), nút thao tác đạt chuẩn `min-h-8` (`32px+`) |
| **Ô nhập liệu (Composer)** | Dùng `<input type="text">` một dòng dù kiểm tra `!e.shiftKey`, nút **Dừng** nằm sâu trong vùng cuộn | Auto-grow `<textarea>` (1 → 5 dòng, IME-safe `Enter` gửi / `Shift+Enter` xuống dòng), nút **Dừng (Stop)** nằm ngay trong composer khi đang stream |
| **Minimized Bar** | Thanh đen `bg-stone-900` + `animate-pulse` lệch tông workspace | Pill sáng đồng bộ (`bg-white border-stone-200/90 shadow-lg`), chấm xanh trạng thái + nút mở lại |

---

## 3. Stonekitlabs Design Tokens & Responsive Geometry (Tailwind CSS v4)

### 3.1 Bảng Màu & Typography

| Token Group | Class / Value (Tailwind v4) | Vai trò sử dụng |
|---|---|---|
| **Surface Primary** | `bg-white` (`#FFFFFF`) | Nền Sheet, Header, Assistant Card, Composer Container, Minimized Pill |
| **Surface Recessed** | `bg-stone-50/70` (`#FAFAF9`) | Vùng thread tin nhắn, Agent Picker drawer, nền input composer |
| **Border Hairline** | `border-stone-200/90` (`#E7E5E4`) | Viền phân tách panel, card trợ lý, header/footer dividers |
| **Text Primary / Muted** | `text-stone-900` (`#1C1917`) / `text-stone-500` (`#78716C`) | Tiêu đề, markdown chính / subtitle ngữ cảnh, metadata |
| **User Bubble** | `bg-stone-900 text-white` | Bong bóng câu hỏi người dùng (gọn, tương phản cao) |
| **Brand Accent (Warm Amber)** | `amber-500` (`#F59E0B`), `amber-600` (`#D97706`), `amber-50` (`#FFFBEB`) | Nút Gửi, icon badge AI Copilot, focus ring (`ring-amber-500/20`), pill `"Chèn vào ô chat"` |
| **Live & Stop Status** | `emerald-500` (GoSO Live) · `rose-600`/`amber-700` (Stop & Error) | Chấm trạng thái kết nối GoSO, nút Dừng stream, banner retry |
| **Font Stack** | `--font-geist-sans` (`13.5px`/`leading-6` body, `14px` title, `11px` hint)<br>`--font-geist-mono` (`12px` code / tool latency) | Đồng bộ `RootLayout` (`src/app/layout.tsx`) |

### 3.2 Kích Thước & Tọa Độ Neo (Giữ Nguyên Quy Tắc Tránh Đè UI `#614` / `#749` / `#759`)

| View Mode | Viewport | Classes Quy Chuẩn | Ghi chú Layout |
|---|---|---|---|
| **Floating** | `md`+ (`>= 768px`) | `fixed bottom-5 right-[4.5rem] z-40 w-[500px] sm:w-[520px] max-w-[calc(100vw-5.5rem)] h-[640px] max-h-[calc(100vh-5rem)] rounded-2xl border border-stone-200/90 shadow-2xl` | Chừa `4.5rem` bên phải cho capsule nút `X` luôn bấm được |
| **Docked** | `md`+ (`>= 768px`) | `fixed top-14 right-0 bottom-0 z-40 w-[440px] lg:w-[480px] max-w-[calc(100vw-18rem)] rounded-none border-l border-stone-200 shadow-xl` | Ghim sát mép phải, dưới topbar `top-14`, không che cột chat/nav bên trái |
| **Mobile** | `< 768px` | `fixed inset-x-2 bottom-[5.5rem] z-40 h-[76dvh] max-h-[calc(100dvh-6.5rem)] rounded-2xl` | Nằm trên bottom nav (`80px`), chừa gap sạch cho capsule ở góc dưới |
| **Minimized** | Mọi viewport | `fixed bottom-16 right-[10px] z-40 rounded-full bg-white border border-stone-200/90 shadow-lg` | Nằm ngay trên nút capsule `48px` (`bottom-3` desktop / `bottom-[5.5rem]` mobile) |

---

## 4. Kiến Trúc Tách Component (< 350 Dòng/File)

```mermaid
flowchart TB
    DOCK["CopilotCapsuleDock (nut noi 48px goc duoi phai, Cmd+J)"] --> SHEET["CopilotChatSheet (shell chinh <= 260L, state & windowing)"]
    SHEET --> MINI["CopilotMinimizedBar (khi viewMode = minimized)"]
    SHEET --> HDR["CopilotHeader (52px bar: title + GoSO pill + context + controls)"]
    HDR --> PICKER["CopilotAgentPicker (ngan truot nhe khi mo chon agent)"]
    SHEET --> FEED["Scrollable Feed (windowing WINDOW_THRESHOLD giu nguyen)"]
    FEED --> EMPTY["CopilotEmptyState (khi messages rong: welcome + 2x2 prompts)"]
    FEED --> ROW["CopilotMessageRow (prose 13.5px + citation + action pills)"]
    ROW -.->|"Slot danh san cho #792"| TOOL["CopilotToolTimeline (#792)"]
    ROW -.->|"Slot danh san cho #792"| PROP["CopilotProposalCard (#792)"]
    FEED --> STAT["CopilotStreamStatus (banner Stopped/Error + nut Thu lai)"]
    SHEET --> COMP["CopilotComposer (textarea 1-5 dong, Enter/Shift+Enter, inline Stop/Send)"]
```

### Danh Mục File & Ranh Giới Thực Thi

1. **`src/components/ai/copilot-chat-sheet.tsx` (`498L` → `<= 260L`):** Chỉ điều phối `viewMode`, virtual windowing (`useWindowedRange`), `streamControllerRef` SSE loop và lắp ráp 4 sub-components; `<= 10 useState`.
2. **`src/components/ai/copilot-header.tsx` (NEW, `<= 150L`):**
   - Trái: Icon `Sparkles` nền `bg-amber-50 text-amber-600`, tiêu đề `AI Copilot`, pill xanh `GoSO`, 1 dòng ngữ cảnh hoạt động.
   - Phải: Pill bật/tắt `CopilotAgentPicker` (`isAgentDrawerOpen`), cùng 4 nút `min-h-8 min-w-8 rounded-lg`: Làm mới phiên, Dock phải / Thả nổi, Thu nhỏ, Đóng.
3. **`src/components/ai/copilot-agent-picker.tsx` (`88L` → giữ gọn `<= 100L`):** Dùng thẻ sáng (`bg-stone-50`, `bg-white border-stone-200 text-stone-800`) khi sổ xuống ngay dưới `CopilotHeader`.
4. **`src/components/ai/copilot-empty-state.tsx` (NEW, `<= 120L`):** Hiện khi `messages.length === 0`; gom huy hiệu chào mừng, context badge hiện tại và lưới 2 cột card `quickPrompts`.
5. **`src/components/ai/copilot-message-row.tsx` (`125L` → `<= 170L`):**
   - Nâng cấp font `text-[13.5px] leading-6` cho `[data-prose]` markdown (danh sách, code `bg-stone-100`, bảng, blockquote).
   - Chừa rõ prop/slot tùy chọn cho `#792` (`CopilotToolTimeline` phía trên và `CopilotProposalCard` phía dưới markdown) mà không chạm `copilot-store.ts`.
   - Phóng to nút **Sao chép** và **Chèn vào ô chat** lên `min-h-8 px-2.5 text-xs rounded-lg`.
6. **`src/components/ai/copilot-composer.tsx` (NEW, `<= 150L`):**
   - `<textarea>` auto-grow (`rows=1`, `max-h-36` ~5 dòng), IME-safe `Enter` gửi / `Shift+Enter` xuống dòng (`e.nativeEvent.isComposing` guard).
   - Footer trong composer: trái hiển thị phím tắt hoặc toggle `"Gợi ý nhanh"`; phải hiển thị nút **Send** (`bg-amber-500`) hoặc nút **Stop** (`bg-rose-50 text-rose-700 border-rose-200`) khi `streaming === true`.
7. **`src/components/ai/copilot-minimized-bar.tsx` (`39L`) & `copilot-capsule-dock.tsx` (`178L`):** Chuyển `copilot-minimized-bar.tsx` sang nền sáng `bg-white border-stone-200/90` (bỏ `animate-pulse`); giữ nguyên drag + `Cmd/Ctrl + J` ở `copilot-capsule-dock.tsx`.

**Forbidden Area (Cấm sửa trong `#795`):**
- `src/stores/copilot-store.ts`, `src/types/copilot.ts`, `src/utils/copilot-action-engine.ts` (thuộc `#791`).
- Tự viết trùng `CopilotToolTimeline` / `CopilotProposalCard` (thuộc `#792`).

---

## 5. Wireframe Anatomy & Ma Trận 6 Trạng Thái Tương Tác

```text
+-----------------------------------------------------------------------+
| [*] AI Copilot  (o GoSO)                     [Agent v] [R] [D] [-] [x] | <- 52px Light Header (#FFFFFF)
|     Khach hang · Tran Minh Anh                                         |
+-----------------------------------------------------------------------+
| (Optional) Agent mặc định: [ GoSO Sales Closer     v ]  [ Lưu ]        | <- Collapsible Drawer (bg-stone-50)
+-----------------------------------------------------------------------+
|                                                                        |
|                               +-------------------------------------+  |
|                               | Tom tat lich su mua hang va de xuat |  | <- User Pill (stone-900)
|                               | tao deal goi VIP cho khach nay.     |  |
|                               +-------------------------------------+  |
|                                                                        |
| [B] +---------------------------------------------------------------+  |
|     | > MCP Tool-Call Timeline (#792 slot)  [2 tools · 80ms]        |  | <- Tool Strip (stone-50)
|     |                                                               |  |
|     | Tom tat ho so khach hang (prose 13.5px, leading-6):          |  |
|     | - Tong chi tieu: 68.500.000d (4 don hang)                    |  | <- Markdown Body (#FFFFFF card)
|     | - Phan hang: Khach VIP tiem nang                             |  |
|     |                                                               |  |
|     | +-----------------------------------------------------------+ |  |
|     | | [!] De xuat: Tao Deal CRM (#792 slot)       [Cho duyet]   | |  | <- HITL Card (amber-50/50)
|     | | Ten: Goi VIP Q4   | Gia tri: 45,000,000d                  | |  |
|     | | [ Duyet tao ]   [ Chinh sua ]   [ Tu choi ]               | |  |
|     | +-----------------------------------------------------------+ |  |
|     |                                                               |  |
|     | [Book Citation Link]               [ Copy ] [ Chen vao chat ] |  | <- Actions (min-h-8)
|     +---------------------------------------------------------------+  |
|                                                                        |
| [!] Da dung phan hoi.                                    [ Thu lai ]  | <- CopilotStreamStatus
+-----------------------------------------------------------------------+
| +-------------------------------------------------------------------+ |
| | Hoi AI Copilot hoac yeu cau tac vu... (auto-grow 1-5 dong)        | | <- Composer (#FAFAF9 -> #FFFFFF)
| | Enter gui · Shift+Enter xuong dong       [Goi y]      [ ■ Dung / >]| |
| +-------------------------------------------------------------------+ |
+-----------------------------------------------------------------------+
```

| # | Trạng thái UI | Điều kiện kích hoạt | Hiển thị & Hành vi chuẩn |
|---|---|---|---|
| **1** | **Empty State** | `messages.length === 0` | Hiện `CopilotEmptyState` + ngữ cảnh trang hiện tại + lưới 2×2 `quickPrompts`. Click prompt gửi ngay. |
| **2** | **Streaming + Stop** | `streaming === true` | Hiện indicator `"GoSO đang xử lý..."`, nút Send chuyển thành **Stop (`■ Dừng`)** ngay trong `CopilotComposer`. Bấm Stop gọi `streamControllerRef.current?.abort()`, set `streamState = 'stopped'` để cắt SSE -> gRPC -> GoSO ngay lập tức. |
| **3** | **Stopped / Error** | `streamState === 'stopped' \| 'error'` | Hiện `CopilotStreamStatus` ở cuối thread với nút **Thử lại** (`retryLast()`), không làm mất nội dung gõ dở trong composer nếu có. |
| **4** | **Agent Drawer Open** | Toggle pill trên `CopilotHeader` | Mở khay `CopilotAgentPicker` sáng nhẹ bên dưới header; Save thất bại tự rollback đúng selection cũ (`useDefaultAgent`). |
| **5** | **HITL Proposal Slot** | Message có tool/proposal (`#792`) | `CopilotMessageRow` giữ chỗ sạch phía trên markdown cho `CopilotToolTimeline` và phía dưới cho `CopilotProposalCard`, không tràn ngang trong khung `500–520px`. |
| **6** | **Minimized / Docked** | `viewMode === 'minimized'` hoặc `'docked'` | Minimized thu về pill sáng gọn phía trên nút capsule; Docked ghim phải `right-0 top-14 bottom-0`, nút capsule `CopilotCapsuleDock` giữ nguyên paint order `#749`. |

---

## 6. Verification Gate & Parity với Vue (`omni-web#278`)

- **Next.js (`omni-web-next#795`):** Mọi file `.tsx` dưới `src/components/ai/` chạm tới đều `<= 350` dòng (`<= 10 useState`), vượt qua `pnpm exec tsc --noEmit`, `pnpm run build`, và `node scripts/rules-audit.mjs --gate` với 0 lỗi.
- **Vue 3 + Vuetify 4 (`omni-web#278`):** Áp dụng cùng triết lý thị giác Stonekitlabs sáng (`hsLight` tokens, header 1 dòng gọn, bỏ gradient tím `#4f46e5`, font `13.5–14px`, nút Stop ngay trong composer) trên cấu trúc SFC `< 300L` và giữ nguyên bố cục floating góc dưới trái theo `#251`, tái sử dụng `CopilotToolTimeline.vue` & `CopilotProposalCard.vue`.
