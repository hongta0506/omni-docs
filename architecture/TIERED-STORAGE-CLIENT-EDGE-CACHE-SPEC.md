# TIERED-STORAGE-CLIENT-EDGE-CACHE-SPEC.md — Đặc tả Kiến trúc Phân tầng Lưu trữ & Edge Cache IndexedDB Đa Khách hàng (SaaS)

> **Bounded Contexts:** Conversation & Media (`internal/conversation`), Channel & Gateway (`internal/channel`), Customer & Lead (`internal/customer`), Deal & Product (`internal/deal`)  
> **Phạm vi tác động:** `omni-core` (Stateless Message Relay, Intent Extraction Worker) & `omni-web` (IndexedDB Edge Cache via Dexie.js)  
> **Trạng thái tài liệu:** Architectural Specification & Implementation Standard (Chính thức)

---

## 1. Bối cảnh & Thách thức Bài toán SaaS Đa Khách Hàng (Multi-Tenancy)

Khi triển khai Omni dưới dạng nền tảng SaaS phục vụ hàng trăm đến hàng ngàn Doanh nghiệp (Tenants):
1. **Thảm họa chi phí lưu trữ (Storage Cost Explosion):**
   - 1,000 tenants, mỗi tenant có 10,000 khách hàng -> Hàng chục triệu tin nhắn mỗi tháng. Nếu lưu toàn bộ text chat và ảnh thô trên PostgreSQL/S3, chi phí đĩa cứng, sao lưu (backup) và RAM buffer pool sẽ vượt biên lợi nhuận của gói SaaS.
2. **95% Tin nhắn thô là dữ liệu phi thương mại:**
   - Các câu chào hỏi ("alo", "shop ơi"), sticker, icon cảm xúc, ảnh biên lai tạm không có giá trị phân tích lâu dài.
3. **Bảo mật & Quyền riêng tư (Data Privacy Selling Point):**
   - Khách hàng doanh nghiệp đòi hỏi tin nhắn nội bộ của họ không bị lưu trữ vĩnh viễn trên server nhà cung cấp SaaS.

👉 **Chiến lược cốt lõi:** **"Thân ở Client, Hồn ở Server" (Zero-Raw-Message Architecture)**.
- **Nội dung chat thô (Raw text/media):** Lưu tại **IndexedDB** trên máy nhân viên của Tenant (Chi phí hạ tầng = 0 VNĐ).
- **Hồ sơ nhu cầu & Gợi ý sản phẩm (Intent & Target Profile):** Lưu tại **PostgreSQL (Tenant-Isolated)** với dung lượng siêu nhẹ (~100-200 KB / khách hàng).

---

## 2. Đánh giá Công nghệ Client Storage: IndexedDB vs SQLite WASM

| Tiêu chí | IndexedDB (`Dexie.js`) [CHỌN] | SQLite WASM + OPFS [LOẠI] | Phân tích Kỹ thuật |
| :--- | :--- | :--- | :--- |
| **Bản chất** | API Web tiêu chuẩn W3C có sẵn | C codebase compile qua Emscripten | IndexedDB không cần nạp bundle WASM nhị phân (~1MB). |
| **Tương thích Browser** | **100%**: Chrome, Edge, Safari, Firefox | Phân mảnh: Safari bị hạn chế SyncAccessHandle | Safari iOS/macOS giới hạn OPFS ngoài Web Worker. |
| **Phụ thuộc HTTP Header** | **Không** (chạy trên mọi domain) | **Bắt buộc `COOP` & `COEP`** | Bật COOP/COEP sẽ chặn tải ảnh từ CDN ngoài (Zalo `zadn.vn`, Facebook CDN). |
| **Lưu trữ Media Binary** | Hỗ trợ `Blob` nguyên bản | Phải nhét vào BLOB SQL | IndexedDB lưu ảnh trực tiếp, dùng `URL.createObjectURL()` render 0ms. |
| **Tốc độ truy vấn** | < 2ms theo Compound Index | < 1ms với SQL engine | Lập chỉ mục `[conversationId+sentAt]` trên IndexedDB đáp ứng hoàn hảo chat. |

### Xử lý đặc thù từng Trình duyệt (Browser Quirks & Safeguards)
1. **Safari 7-Day Storage Eviction:**
   - WebKit tự xóa IndexedDB nếu người dùng không tương tác trong 7 ngày.
   - **Khắc phục:** Khi người dùng đăng nhập `omni-web`, tự động gọi API đăng ký bộ nhớ bền vững:
     ```typescript
     if (navigator.storage && navigator.storage.persist) {
       const isPersisted = await navigator.storage.persist();
       console.log('IndexedDB persistent storage:', isPersisted);
     }
     ```
2. **Quota Giới hạn Dung lượng:**
   - Chromium (Chrome/Edge): Tối đa 60% - 80% dung lượng trống ổ cứng.
   - Firefox: Tối đa 50% dung lượng trống.
   - **Chính sách LRU (Least Recently Used) Eviction:** Chỉ lưu tối đa **1,000 tin nhắn gần nhất** mỗi hội thoại. Tự động thu dọn hội thoại không hoạt động sau 30 ngày.

---

## 3. Kiến trúc Tổng thể Hệ thống Phân tầng (Tiered System Architecture)

```
[Khách mua hàng gửi tin qua Zalo / Telegram / FB]
                      │
                      ▼
            [omni-core Gateway]
                      │
    ┌─────────────────┴──────────────────────────────────────────┐
    │                                                            │
    ▼ (Real-time WebSocket / SSE)                                ▼ (Asynchronous Worker Queue)
[omni-web Frontend (Trình duyệt nhân viên)]            [Customer Intent Enrichment Worker]
    │                                                            │
    ├── 1. Ghi tin nhắn vào IndexedDB (`messages`)              ├── 1. Lọc tin nhắn tìm sản phẩm / nhu cầu
    ├── 2. Tải ảnh & lưu Blob vào `media_blobs`                ├── 2. Đối chiếu Catalog Sản phẩm (`deal_products`)
    └── 3. Render tức thì 0ms (Cache-First)                      └── 3. Cập nhật `customer_intent_profiles` (Postgres)
                                                                         │
                                                                         ▼
                                                                [XÓA TIN NHẮN THÔ KHỎI SERVER]
```

---

## 4. Thiết kế Chi tiết Lược đồ IndexedDB Client (`omni-web`)

Sử dụng thư viện `dexie` (v4+) trên Vue 3.5:

```typescript
// src/services/storage/db.ts
import Dexie, { type Table } from 'dexie';

export interface LocalConversation {
  id: string; // UUID hội thoại
  tenantId: string;
  channelType: 'zalo_personal' | 'telegram_personal' | 'facebook_personal';
  customerName: string;
  customerAvatarUrl?: string;
  lastMessageSnippet: string;
  lastMessageAt: number; // Unix timestamp
  unreadCount: number;
}

export interface LocalMessage {
  id: string; // Server UUID hoặc Client Local Msg ID
  conversationId: string;
  tenantId: string;
  senderType: 'customer' | 'agent' | 'system';
  msgType: 'text' | 'image' | 'file' | 'audio' | 'quote';
  content: string; // Nội dung text hoặc caption
  mediaBlobId?: string; // Khóa ngoại trỏ sang bảng blobs
  sentAt: number; // Unix timestamp
  deliveryStatus: 'sending' | 'sent' | 'delivered' | 'read' | 'failed';
  quoteTarget?: string; // JSON quote data nếu có
}

export interface LocalMediaBlob {
  id: string; // hash SHA-256 của file
  mimeType: string;
  fileName: string;
  sizeBytes: number;
  blob: Blob; // Nhị phân ảnh/tệp tin lưu trực tiếp
  cachedAt: number;
}

export class OmniDatabase extends Dexie {
  conversations!: Table<LocalConversation, string>;
  messages!: Table<LocalMessage, string>;
  mediaBlobs!: Table<LocalMediaBlob, string>;

  constructor() {
    super('OmniClientVault');
    this.version(1).stores({
      conversations: 'id, tenantId, lastMessageAt, channelType',
      messages: 'id, conversationId, [conversationId+sentAt], deliveryStatus',
      mediaBlobs: 'id, cachedAt',
    });
  }
}

export const localDb = new OmniDatabase();
```

---

## 5. Thiết kế Hồ sơ Nhu cầu Đa Khách Hàng (`customer_intent_profiles`) trên Server

Mỗi khách hàng của từng Tenant chỉ tốn **1 dòng bản ghi duy nhất** trong PostgreSQL, được cập nhật liên tục:

```sql
-- deploy/postgres/38_customer_intent_profiles.sql
CREATE TABLE IF NOT EXISTS customer_intent_profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    customer_id UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    
    -- Phân loại nhu cầu & hành vi mua sắm
    detected_interests TEXT[] DEFAULT '{}',          -- ['noi-chien-khong-dau', 'noi-com-dien']
    price_range_min BIGINT DEFAULT 0,
    price_range_max BIGINT DEFAULT 0,
    buying_readiness_score NUMERIC(3, 2) DEFAULT 0, -- 0.00 đến 1.00 (Điểm sẵn sàng chốt đơn)
    
    -- Gợi ý sản phẩm thuộc Tenant (Cross-link với Deal BC)
    recommended_product_ids UUID[] DEFAULT '{}',
    key_objections TEXT[] DEFAULT '{}',             -- ['che-gia-cao', 'hoi-freeship']
    last_intent_summary TEXT DEFAULT '',            -- "Khách hỏi nồi chiên 5L, đang phân vân giá 1.2tr"
    
    -- Dữ liệu Vector phục vụ Semantic Search & AI Recommendation
    embedding vector(1536),
    
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT uq_tenant_customer_intent UNIQUE (tenant_id, customer_id)
);

CREATE INDEX idx_customer_intent_tenant ON customer_intent_profiles(tenant_id);
CREATE INDEX idx_customer_intent_score ON customer_intent_profiles(tenant_id, buying_readiness_score DESC);
```

---

## 6. Quy trình Target Marketing & Gợi ý Sản phẩm Tiếp Theo (Next-Best-Action)

1. **Khách nhắn tin:**
   - Inbound Webhook đẩy tin nhắn vào Redis Stream `stream:inbound:intent`.
2. **Intent Worker (Stateless AI Extraction):**
   - Đọc danh mục sản phẩm của chính Tenant (`SELECT id, name, price, tags FROM deal_products WHERE tenant_id = ?`).
   - Gửi rolling context 5 tin gần nhất + Product List vào LLM.
   - LLM trả về JSON:
     ```json
     {
       "interests": ["kem-chong-nang", "da-dau"],
       "price_max": 400000,
       "readiness": 0.85,
       "recommended_product_ids": ["c0a80101-0000-0000-0000-000000000010"],
       "summary": "Khách cần kem chống nắng kiềm dầu đi biển, ngân sách dưới 400k."
     }
     ```
   - Upsert kết quả vào `customer_intent_profiles`. Hủy toàn bộ nội dung tin thô trên server.
3. **Phục vụ Target Remarketing:**
   - Khi Tenant tạo chiến dịch Marketing (Broadcast / ZNS / Automation):
   - Thay vì quét hàng triệu dòng tin nhắn, câu truy vấn chạy siêu tốc trên bảng Intent:
     ```sql
     SELECT c.id, c.phone, c.name 
     FROM customer_intent_profiles cip
     JOIN contacts c ON c.id = cip.customer_id
     WHERE cip.tenant_id = $1
       AND 'kem-chong-nang' = ANY(cip.detected_interests)
       AND cip.buying_readiness_score > 0.7;
     ```

---

## 7. Cơ chế Dự phòng & Đồng bộ Khi Đổi Thiết Bị (Device Sync & Failover Architecture)

### 7.1 Bản chất Client Cache vs Server Source of Truth
- **IndexedDB không tự động mang sang máy khác**: Trình duyệt sandbox dữ liệu cục bộ trên ổ cứng máy khách. Khi đổi máy hoặc trình duyệt bị xóa cache (Safari ITP 7 ngày), IndexedDB trên máy mới ban đầu là rỗng.
- **Không dùng IP làm điều kiện kích hoạt**: Tuyệt đối không dùng sự thay đổi IP để trigger đồng bộ (vì IP đổi liên tục khi dùng 4G, Wi-Fi, VPN làm quá tải hàng loạt request thừa).
- **Phân định tải (Tránh nghẽn Server & Tràn Storage)**:
  - **Dữ liệu siêu nhẹ (Text, Tag, Trạng thái đọc, AI Translation Metadata)**: Write-Through ngầm 100% lên PostgreSQL khi phát sinh.
  - **Dữ liệu nặng (Ảnh/Video binary blob, File đính kèm)**: Lưu tại Client-Side Edge Cache (Tier 4). Media URL lưu trữ tại CDN/S3 tạm thời, không bao giờ nhét Blob vào DB Server.

### 7.2 Chiều 1: Tự động Sync Lên (Upstream Write-Through)
- Mọi thao tác nghiệp vụ phát sinh tại client (gửi tin, gắn tag CRM, AI dịch tin nhắn) bắt buộc gửi payload lên API Server ngay lập tức.
- Server lưu vào PostgreSQL (Master Source of Truth) -> trả về kết quả -> Client cập nhật IndexedDB.
- Không để nhân viên phải bấm "Lưu/Upload" thủ công cho các dữ liệu văn bản/metadata nghiệp vụ vì dễ quên và rủi ro mất dữ liệu nếu máy hỏng đột ngột.

### 7.3 Chiều 2: Kéo Về Máy Mới (Downstream Lazy Windowing & 7-Day Sync Buffer)
Khi phát hiện `localDb` rỗng (máy mới hoặc sau 7 ngày Safari ITP purge):
1. **Lazy Windowing (Cửa sổ trượt 7 ngày)**:
   - Server **không dump toàn bộ lịch sử nhiều năm** (tránh nghẽn băng thông và tràn RAM máy mới).
   - Server cung cấp cơ chế đóng gói nén gzip tin nhắn 7 ngày gần nhất qua worker hàng đợi NSQ (`POST /api/v1/conversations/sync-buffer/request` -> `GET /api/v1/conversations/sync-buffer/stream`).
   - Client nạp gói 7 ngày vào IndexedDB để làm việc ngay lập tức (<15ms).
2. **On-Demand Pagination**:
   - Khi nhân viên cuộn xem lịch sử cũ hơn 7 ngày, hệ thống mới query PostgreSQL phân trang 20-50 tin tiếp theo và lưu nối tiếp vào IndexedDB.

### 7.4 Chiều 3: Đồng bộ Chủ Đích Sang Máy Mới (User-Initiated Migration với TTL 24h)
Dành cho trường hợp nhân viên muốn mang theo cấu hình nháp, ghi chú riêng, hoặc toàn bộ media offline sang máy tính mới:
1. Tại máy cũ, nhân viên bấm **"Sao lưu sang thiết bị mới"** trong Cài đặt.
2. Trình duyệt đóng gói dữ liệu IndexedDB thành tệp mã hóa và tải lên **Temporary Transit Buffer** trên server.
3. Server thiết lập thời gian tự hủy (**TTL = 24 giờ**), tự động xóa file vật lý sau 24h để giải phóng 100% storage.
4. Tại máy mới, nhân viên nhập mã xác thực (OTP / Passphrase) để kéo gói dữ liệu về giải nén vào IndexedDB cục bộ.

---

## 8. Cơ chế Kỹ thuật Tối ưu Đồng bộ IndexedDB & Multi-Tab Concurrency

### 8.1 Multi-Tab Concurrency Control (Web Locks API & BroadcastChannel)
Khi nhân viên mở nhiều tab làm việc đồng thời trên trình duyệt:
1. **Leader Election:** Sử dụng Web Locks API (`navigator.locks`) để bầu 1 tab làm "Leader" duy nhất duy trì kết nối WebSocket tới Server.
2. **Data Distribution:** Tab Leader ghi dữ liệu vào IndexedDB và phát thông báo qua `BroadcastChannel('omni_chat_sync')` để các tab vệ tinh (Followers) cập nhật giao diện mà không cần duplicate kết nối socket hay xung đột transaction write.

```typescript
// src/services/storage/tab-sync.ts
const channel = new BroadcastChannel('omni_chat_sync');

export function initMultiTabSync(onNewMessage: (msg: LocalMessage) => void) {
  navigator.locks.request('omni_socket_leader', { mode: 'exclusive' }, async (lock) => {
    // Tab này được bầu làm Leader
    setupRealtimeSocket((msg) => {
      localDb.messages.put(msg);
      channel.postMessage({ type: 'MESSAGE_RECEIVED', payload: msg });
      onNewMessage(msg);
    });
    // Giữ lock cho tới khi đóng tab
    await new Promise(() => {});
  });

  // Tab Follower lắng nghe từ Leader
  channel.onmessage = (event) => {
    if (event.data?.type === 'MESSAGE_RECEIVED') {
      onNewMessage(event.data.payload);
    }
  };
}
```

### 8.2 Cơ chế Cache-First SWR có Cursor Gap Detection
1. **0ms Render:** Khi người dùng click chọn hội thoại, truy vấn ngay 50 tin nhắn gần nhất từ IndexedDB qua Compound Index `[conversationId+sentAt]`.
2. **Gap Catch-up:** Lấy `latestSentAt` của tin nhắn mới nhất trong IndexedDB, gửi request `GET /api/v1/conversations/{id}/messages?since_ts={latestSentAt}` lên Server.
3. **Batch Commit:** Sử dụng `localDb.messages.bulkPut(newMessages)` để thực thi dưới 1 transaction duy nhất, không block UI thread.

### 8.3 Quản lý & Tối ưu Media Blob Vault
- **100% Client-Side Media Vault (Zero-Server-Storage):** Bắt buộc toàn bộ tệp nhị phân đa phương tiện (Ảnh mọi dung lượng, Sticker, Thumbnail, Âm thanh Voice, Tệp tài liệu và Video) đều phải được đồng bộ và lưu trữ hoàn chỉnh tại bộ nhớ cục bộ của máy Client (IndexedDB `mediaBlobs` / OPFS Client Vault).
- **Tuyệt đối không lưu vĩnh viễn trên Server / MinIO:** Máy chủ và MinIO chỉ đóng vai trò bộ đệm trung chuyển tạm thời (Ephemeral Relay Buffer) với thời gian lưu tối đa 7 ngày (Hot Rolling Buffer). Sau 7 ngày, cron worker quét dọn dẹp sạch toàn bộ file vật lý trên đĩa server.
- **Cơ chế lưu trữ Video & Tệp lớn tại Client:**
  - Bãi bỏ giới hạn chặn cứng 5MB và bộ lọc chỉ cho phép ảnh của `MediaBlobVault`.
  - Hỗ trợ lưu trữ Blob video và tệp đính kèm lớn trực tiếp vào IndexedDB hoặc Origin Private File System (OPFS) của trình duyệt.
  - Video được đọc và phát lại trực tiếp từ Blob URL cục bộ (`URL.createObjectURL(blob)`) với đầy đủ tính năng tua/seek qua browser native video player mà không tốn một byte băng thông hay dung lượng đĩa server nào sau khi đã đồng bộ.

### 8.4 Tự động Thu dọn Bộ nhớ Nền (LRU Idle Eviction)
Tận dụng thời gian rảnh của trình duyệt qua `window.requestIdleCallback` để thực thi dọn dẹp bộ nhớ:
- Xóa các tin nhắn vượt quá ngưỡng 1.000 tin gần nhất của mỗi hội thoại.
- Xóa các bản ghi `mediaBlobs` không được truy xuất trong vòng 30 ngày qua.

### 8.5 Phân tích Dữ liệu On-Demand (Client-to-Server Intent Sync)
Khi cấp quản lý yêu cầu phân tích chuyên sâu (ví dụ: đánh giá kỹ năng tư vấn, phân tích chất lượng cuộc gọi/chat dài hạn):
1. Client query lịch sử chat liên quan từ IndexedDB cục bộ.
2. Nén và gửi payload lên API `POST /api/v1/analytics/conversations/analyze-stream`.
3. Server nhận stream, gọi LLM phân tích, trả kết quả chỉ số về dashboard và **xóa ngay dữ liệu thô khỏi bộ nhớ tạm**, bảo toàn cam kết Zero-Raw-Storage.

---

## 9. Kế hoạch Refactor Server: Bãi bỏ Lưu trữ Thô & Tinh giản Bảng (Server De-bloating & Schema Pruning)

### 9.1 Bảng Cơ sở Dữ liệu Cần Tinh giản / Bãi bỏ (Deprecated & Purged Tables)

| Tên Bảng | Trạng thái Hiện tại | Chiến lược Chuyển dịch (Migration Strategy) |
|---|---|---|
| **`media_assets` & `media_folders`** | Lưu trữ metadata ảnh, video, watermark, thẻ tag trên Server | **Bãi bỏ & Deprecate**. Đẩy toàn bộ media về Client IndexedDB (`mediaBlobs`). Server chỉ lưu link gốc tạm thời trong lúc relay. Không tốn đĩa và băng thông lưu trữ. |
| **`messages`** | Đang lưu toàn bộ tin nhắn vĩnh viễn (text, JSON attachments, metadata) | **Chuyển thành Rolling Hot-Buffer (7 ngày)**. Toàn bộ lịch sử cũ hơn 7 ngày bị hard-delete qua Cron Job. Lịch sử vĩnh viễn do Client IndexedDB đảm nhiệm. |
| **`conversation_folder_mappings`** | Phân loại thư mục hội thoại phức tạp ít dùng | **Bãi bỏ hoặc gộp trực tiếp vào metadata hội thoại** nếu cần, giảm bớt JOIN query. |

### 9.2 Lộ trình Thực thi Refactor Server (`omni-core`):
1. **Giai đoạn 1 (Chuyển tiếp Hot-Buffer):**
   - Viết migration bổ sung index tối ưu cho Rolling Buffer (`sent_at`).
   - Thiết lập cron worker tự động xóa tin nhắn cũ:
     ```sql
     DELETE FROM messages WHERE sent_at < NOW() - INTERVAL '7 days';
     ```
2. **Giai đoạn 2 (Ngừng tải Media về Server):**
   - Không gọi logic tải file nhị phân trong gateway Zalo/Telegram/WhatsApp lên Server local disk hay S3 nữa.
   - Trả nguyên bản URL CDN ngoài qua WebSocket để trình duyệt client tự fetch về IndexedDB.
3. **Giai đoạn 3 (Deprecate Media Tables & Clean Endpoints):**
   - Đóng gói migration drop bảng `media_assets`, `media_folders` khi `omni-web` đã hoàn tất migrate sang `mediaBlobs`.

---

## 10. Kiến Trúc Lưu Trữ 4 Phân Tầng & Lộ Trình OLAP Mở Rộng *(Tổng hợp từ RFC phân tầng)*

### 10.1 Vấn đề khi lưu trữ thuần PostgreSQL
1. **Phình đĩa (Disk Bloat) & Nghẽn I/O Database:** Tin nhắn văn bản, reaction, audit logs và metadata JSONB sinh hàng triệu dòng/tháng khiến B-Tree index trên `created_at`, `conversation_id`, `external_message_id` vượt Buffer Pool RAM.
2. **Hết hạn URL Media bên thứ 3:** URL CDN (`zadn.vn`, Telegram MTProto link) hết hạn sau 24–72 giờ gây vỡ ảnh/tệp tin lịch sử.
3. **Rủi ro nhét Blob vào DB:** Lưu Base64/Binary vào PostgreSQL làm phình WAL, nghẽn Replication và đội chi phí backup.

### 10.2 Sơ đồ 4 Phân tầng (Hot / Relay / Cold OLAP / Client Edge)

```
                    [ Inbound Gateway (Zalo / Tele / WA) ]
                                      │
              ┌───────────────────────┼───────────────────────┐
              ▼                       ▼                       ▼
    [ Tier 1: PostgreSQL ]    [ Tier 2: Ephemeral Relay ] [ Tier 3: Cold Archive / OLAP ]
    (Hot Data: 7–60 ngày)     (MinIO / Local <= 7 ngày)   (ClickHouse / MongoDB - Optional)
    - Partition theo tháng    - Transit buffer tạm        - Nén text 1:5 – 1:10
    - Foreign keys & CRM      - Tự động purge sau 7 ngày  - Vector / OLAP SLA analytics
              │                       │
              └───────────┬───────────┘
                          ▼
              [ Tier 4: Browser Edge Cache ]
              (IndexedDB via Dexie.js)
              - 0ms instant render & Cache-First SWR
              - Offline Image/Video Blob Vault
```

- **Tier 1 (PostgreSQL Partitioning):** Áp dụng `PARTITION BY RANGE (created_at)` theo tháng nếu lưu cửa sổ nóng 30–60 ngày (hoặc Rolling Hot-Buffer 7 ngày như mục 9); hết chu kỳ thì detach partition không lock bảng.
- **Tier 2 (Ephemeral Media Relay Buffer):** MinIO/Local Disk chỉ làm transit buffer tối đa 7 ngày rồi purge sạch khi client đã đồng bộ về Tier 4.
- **Tier 3 (Cold Archive & OLAP — Tùy chọn doanh nghiệp):** ClickHouse (nén 1:5–1:10, truy vấn SLA/AI vector dưới 1s) hoặc MongoDB/ScyllaDB nếu cần lưu JSON payload thô dài hạn.

### 10.3 So sánh kỹ thuật Client Storage: IndexedDB vs LocalStorage

| Tiêu chí | LocalStorage | IndexedDB (`Dexie.js`) | Kết luận |
|---|---|---|---|
| **Dung lượng tối đa** | Giới hạn cứng ~5MB | Hàng trăm MB đến vài GB (theo đĩa máy) | IndexedDB đáp ứng được lịch sử chat lớn |
| **Cơ chế I/O** | Đồng bộ (Synchronous Blocking) | Bất đồng bộ (Async Non-blocking Web Worker) | LocalStorage gây đơ UI khi đọc/ghi JSON dài |
| **Hỗ trợ kiểu dữ liệu** | Chỉ lưu String (phải Base64) | Hỗ trợ lưu trực tiếp `Blob`, `ArrayBuffer`, `Object` | IndexedDB lưu trực tiếp file ảnh nhị phân |
| **Khả năng Index** | Không hỗ trợ (phải parse toàn bộ) | Hỗ trợ Index đa trường (`[conversationId+sentAt]`) | IndexedDB cho phép query phân trang tức thì |

### 10.4 Lộ trình Phân kỳ (Phased Roadmap)
1. **Giai đoạn 1:** Tích hợp `Dexie.js` trên Frontend (IndexedDB cache tin nhắn + `mediaBlobs`).
2. **Giai đoạn 2:** Ephemeral Media Relay Buffer 7 ngày + WebP thumbnail/worker giải phóng phụ thuộc CDN hết hạn.
3. **Giai đoạn 3:** PostgreSQL monthly partitioning / 7-day rolling hot-buffer.
4. **Giai đoạn 4 (Tùy chọn Enterprise):** ClickHouse & CDC pipeline cho Data Mining / OLAP dài hạn.
