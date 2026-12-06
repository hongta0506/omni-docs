# Đặc Tả Giao Thức Đồng Bộ Lịch Sử Tin Nhắn Từ Điện Thoại Zalo (`transfer-sync-v2`)

> **Trạng thái:** Reference Spec đối chiếu từ bản JS chạy thực tế (`admatrixorg/ZaloCRM` `origin/main:backend/src/modules/zalo/phone-sync/`) cho mục tiêu port sang Go (`omni-core` / `pkg/zcago`).
> **Liên kết liên quan:**
> - [`zalo-gateway-replacement-zcago-spec.md`](./zalo-gateway-replacement-zcago-spec.md)
> - [`zalo-personal-domain-gateway-spec.md`](./zalo-personal-domain-gateway-spec.md)
> - Issue tracking: `hongta0506/omni-core#1967`, `hongta0506/omni-core#1996`

---

## 1. Bối Cảnh & So Sánh: `CMD 510/511` vs `CMD 590/591` (`transfer-sync-v2`)

Hiện tại `pkg/zcago` trong `omni-core` mới chỉ triển khai `RequestOldMessages` (`CMD 510` DM / `CMD 511` Group) và `RequestOldReactions` (`CMD 610/611`). Cơ chế này có giới hạn lớn:

| Tiêu chí | `CMD 510/511` (`RequestOldMessages`) | `CMD 590/591` (`transfer-sync-v2` — Phone-Backed Sync) |
|---|---|---|
| **Nguồn dữ liệu** | Server buffer của Zalo (thường rỗng hoặc mất sạch với tin DM cũ / khi đổi thiết bị) | **Điện thoại đang đăng nhập Zalo** (yêu cầu user bấm xác nhận **"ĐỒNG BỘ NGAY"** trên app điện thoại) |
| **WebSocket Command** | `cmd=510` (DM) / `cmd=511` (Group) | `cmd=590, subCmd=0` (khởi tạo yêu cầu sync) & `cmd=591, subCmd=0` (dispose session) |
| **Event trả về** | `OldMessages` / `OldGroupMessages` (`events/old_message.go`) | Control frame `cmd=601` với `controls[].content.act_type == "transfer_sync2"` (`events/controls.go`) |
| **Mã hóa & Nén** | AES/CBC frame WebSocket thông thường | **E2EE `libzproto`** (ECDH `ik` + ephemeral `ek` → `sessionRecord`) + **Chunk framing `[u32 LE]`** + **Nén `zstd`** + **Protobuf (`ConvSyncChunk` / `SyncChunk`)** |
| **Trạng thái trong `pkg/zcago`** | Đã có (`listener/messaging.go`, `router.go`) | **Chưa có** (chưa có `CMD 590/591`, chưa parse `transfer_sync2`, chưa giải mã `libzproto` / `zstd` / Protobuf sync) |

> **Lưu ý quan trọng:** `zca-js+2.2.0.patch` chỉ chứa `logoutV2`, `loginQR` (`secChUaHeaders`, `waitingConfirm`) và `stampClientId` — **không** chứa logic đồng bộ lịch sử từ điện thoại. Logic đồng bộ thực tế nằm ở module `phone-sync` của `ZaloCRM` (`origin/main`).

---

## 2. Kiến Trúc & Luồng Xử Lý `transfer-sync-v2`

```mermaid
sequenceDiagram
    participant Core as Omni Core / pkg/zcago
    participant WS as Zalo WebSocket
    participant Phone as Zalo Mobile App
    participant CDN as Zalo Sync Blob CDN (msgUrl)

    Core->>Core: Ensure codecs (libzproto + pb.conversation + pb.message)
    Core->>Core: Generate identity keypair (ik) + ephemeral keypair (ek_conv)
    Core->>WS: Send cmd=590, subCmd=0 (syncType=0, req.type="conversation")
    WS->>Phone: Push prompt "ĐỒNG BỘ NGAY"
    WS-->>Core: cmd=601 act_type="transfer_sync2", act="transfer_status", status=3 (waiting phone tap)
    Phone-->>WS: User bấm "ĐỒNG BỘ NGAY"
    WS-->>Core: cmd=601 act_type="transfer_sync2", act="transfer_status", status>=4 (confirmed)

    loop Upload batches (conversation metadata + chunks)
        WS-->>Core: cmd=601 act="upload_batch" (batchType=2 metadata hoặc data batch, msgUrl)
    end

    Core->>CDN: Download encrypted blobs (msgUrl)
    Core->>Core: zproto.decryptMetadata(chunk, ik.pub, ik.priv, ek.priv) -> sessionRecord
    Core->>Core: zproto.decryptMessage(chunk, sessionRecord) -> zstd decompress -> ConvSyncChunk.deserializeBinary
    Core->>WS: Send cmd=591, subCmd=0 (dispose conv session)

    Note over Core,Phone: Vòng 2: Fetch message theo shard (SHARD_SIZE=30, WAVE_SIZE=4)
    loop Từng wave (tối đa 4 shard song song)
        Core->>Core: Generate ephemeral keypair (ek_msg) cho từng shard
        Core->>WS: Send cmd=590, subCmd=0 (req.type="message", priority=2, batchSize=2000, queries=[partition, from, to, limit])
        WS-->>Core: cmd=601 act="upload_batch" (batchType=2 + data batches)
        Core->>CDN: Download & decrypt (metadata -> sessionRecord -> zstd -> SyncChunk.deserializeBinary)
        Core->>WS: Send cmd=591, subCmd=0 (dispose msg session)
    end
```

---

## 3. Chi Tiết Giao Thức Cần Triển Khai Trong Go (`pkg/zcago`)

### 3.1. Assets & Codecs Động Từ Zalo Web (`assets.js`)
Trong bản JS (`backend/src/modules/zalo/phone-sync/assets.js`), Zalo không đóng gói cố định schema Protobuf và `libzproto` mà tải từ Zalo Web bundle (`https://chat.zalo.me/`):
- Tìm URL worker qua `__SRC_SYNC_V2_WORKER__` / `sync-v2-worker.<hash>.js`.
- Trích xuất 3 webpack module + 1 WASM binary:
  1. `"Vox7"`: JS glue cho `libzproto`.
  2. `"1y5R"`: `pb.message.js` (chứa `SyncChunk` với `partitionsList` → `id`, `messagesList`).
  3. `"Ho1Y"`: `pb.conversation.js` (chứa `ConvSyncChunk` với `conversationsList`).
  4. `libs/libzproto_wasm_bg.<hash>.wasm`: Rust `wasm-bindgen` core thực thi mã hóa/giải mã E2EE.

**Định hướng cho Go (`omni-core`):**
- **WASM / Crypto (`libzproto`):** Có thể chạy `libzproto_wasm_bg.wasm` trực tiếp bằng pure-Go WebAssembly runtime (`github.com/tetratelabs/wazero` — không cần CGO) kèm adapter implement các import glue tối thiểu của `Vox7` (`wasm-bindgen`), hoặc dịch thuật toán ECDH/AEAD tương ứng sang Go thuần nếu đã reverse đầy đủ.
- **Protobuf (`ConvSyncChunk`, `SyncChunk`):** Generate `.pb.go` từ schema trích xuất (`google.golang.org/protobuf v1.36.12` đã có sẵn trong `go.mod`).

### 3.2. Gói Tin Điều Khiển WebSocket (`CMD 590`, `CMD 591`, `CMD 601`)
1. **Khởi tạo phiên sync (`send590`):**
   - Frame WebSocket `version: 1, cmd: 590, subCmd: 0`:
   - `data.data`: `{ syncId, syncType: 0, ek, ik, toDevice: 0, tempKey: "", deviceName, req, ver: 1, ussidx: 0 }`, `data.reqId`.
   - Vòng 1 (Conversations): `req = { type: "conversation", ... }`.
   - Vòng 2 (Messages): `req = { type: "message", priority: 2, batchSize: 2000, queries: [{ partition: "group/<convId>" | "oneone/<convId>", from, to, limit: 2147483647 }] }`.
2. **Hủy phiên sync (`dispose591`):**
   - Frame WebSocket `version: 1, cmd: 591, subCmd: 0`:
   - `data.data`: `{ syncId, toDevice: 0, reason: 1 }`, `data.reqId: "req_disp"`.
   - Phải gọi `dispose591` trong `finally` cho mọi `syncId` đang mở để tránh treo phiên trên điện thoại.
3. **Nhận Control Event (`CMD 601`, `listener/events/controls.go`):**
   - Hiện `controls.go` mới switch `act_type` là `"file_done"`, `"group"`, `"friend"`, cần bổ sung `"transfer_sync2"`.
   - Với `c.ActionType == "transfer_sync2"`:
     - `act == "transfer_status"`:
       - `status == 3`: Đang chờ người dùng bấm **"ĐỒNG BỘ NGAY"** trên điện thoại (trạng thái cần emit ra UI/SSE để nhắc user).
       - `status >= 4`: Điện thoại đã xác nhận đồng bộ.
     - `act == "upload_batch"`:
       - Chứa `batchType` và URL tải blob (`msgUrl`).
       - `batchType == 2`: Metadata batch → giải mã bằng `decryptMetadata(chunk, ik.pub, ik.priv, ek.priv)` để lấy `sessionRecord`.
       - `batchType != 2`: Data batch → giải mã bằng `decryptMessage(chunk, sessionRecord)`.
     - `act` match `/error/i`: Ghi nhận lỗi phiên để dừng/fallback an toàn.

### 3.3. Framing, Giải Nén `zstd` & Phân Mảnh (`frame.js`)
Mỗi blob tải về từ `msgUrl` được xử lý theo pipeline:
1. **`decodeFrame`**: Xử lý header `encrypt` (`0..3`) khi cần.
2. **`splitChunks`**: Đọc tuần tự `[uint32 LE length][payload]` để tách từng chunk nhị phân.
3. **`decompress`**: Giải nén payload bằng **Zstandard (`zstd`)** (trong JS dùng `zlib.zstdDecompressSync` trên Node 25 hoặc `fzstd` trên Node 20; fallback `inflateSync` / `gunzipSync`).
   - Trong Go: sử dụng `github.com/klauspost/compress/zstd` (**đã có sẵn trong `go.mod` v1.19.1**).
4. **Deserialize Protobuf**:
   - Vòng 1 → `ConvSyncChunk` → danh sách hội thoại (`convId`, `convType`, `lastTs`, `name`).
   - Vòng 2 → `SyncChunk` → `partitionsList` → `messagesList` (`msgId`, `senderId`, `timestamp`, `msgType`, `content`, `meta.attachsList`).

### 3.4. Window Chunking, Shard & Non-Friend Resolution (`phone-history-restore.ts`, `restore.js`, `classify.js`)
- **Window chunking:** Cắt khoảng thời gian đồng bộ thành từng cửa sổ **90 ngày** với **1 ngày overlap** để tránh vượt timeout/memory trên điện thoại.
- **Shard & Wave:** Chia danh sách partition theo `SHARD_SIZE = 30`, gửi theo từng wave `WAVE_SIZE = 4` (delay 600ms giữa các shard trong wave).
- **Non-friend opaque DM:** Một số `oneone/<gid>` là khách lạ chưa kết bạn có `gid` ẩn danh, cần bước resolve trước khi gửi vòng `message` hoặc map về đúng `threadId` (`user` vs `group`).
- **Phân loại message (`classify.js`):** Map `msgType` (`0: text`, `2: doodle`, `3/4: photo`, `6: voice`, `10: sticker`, `12: link`, `15: card`, `18: location`, `19: video`, `20: group_event`, `21: profile_card`, `22: file`, `23: gif`, `24: event`, `26: poll_event`, `36: deleted`) và trích xuất attachments từ `meta.attachsList`.

---

## 4. Mapping Vào `omni-core` & Quy Tắc An Toàn

- **Không thay thế `CMD 510/511` một cách mù quáng:** `CMD 510/511` vẫn hữu ích cho sync nhanh không cần thao tác trên điện thoại khi server còn buffer; `CMD 590/591` là luồng **Phone-Backed Restore** (cần UX hiển thị trạng thái chờ người dùng bấm **"ĐỒNG BỘ NGAY"** trên điện thoại).
- **Tách riêng cursor DM vs Group** (theo `omni-core#1996`) khi lưu kết quả vào DB (`ThreadTypeUser` vs `ThreadTypeGroup`) để không mất tin nhắn khi đồng bộ cả DM lẫn Group.
