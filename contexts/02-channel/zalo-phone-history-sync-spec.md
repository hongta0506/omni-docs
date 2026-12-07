# Đặc Tả Giao Thức Đồng Bộ Lịch Sử Tin Nhắn Từ Điện Thoại Zalo (`transfer-sync-v2`) — Pure-Go Option A (`wazero`)

> **Mã tài liệu:** `SPEC-CH-ZALO-PHONESYNC-001` (v2.0 — Đã cập nhật kết quả kiểm toán code 2026-12-07)  
> **Trạng thái:** DESIGN APPROVED FOR REMEDIATION — PHƯƠNG ÁN A (`wazero` Pure-Go WASM + Real Protobuf `Ho1Y`/`1y5R`)  
> **Đối chiếu nguồn chuẩn:** `ZaloCRM` `origin/main:backend/src/modules/zalo/phone-sync/{restore,assets,frame,classify,gid,thread-id}.js` vs `omni-core` `pkg/zcago/{listener,phonesync}` & `internal/channel/infrastructure/zalo/`.  
> **Liên kết liên quan:**
> - [`./zalo-gateway-replacement-zcago-spec.md`](./zalo-gateway-replacement-zcago-spec.md)
> - [`./zalo-personal-domain-gateway-spec.md`](./zalo-personal-domain-gateway-spec.md)
> - [`../../operations/ZALO-HISTORY-SYNC.md`](../../operations/ZALO-HISTORY-SYNC.md) (Vận hành `CMD 510/511` & trạng thái `CMD 590/591`)

---

## §0. Kiểm Toán Thực Trạng & 5 Lỗi Chí Mạng Trong `omni-core` (Audit 2026-12-07)

Đối chiếu trực tiếp từng dòng code hiện hữu trên `omni-core` với module JS đang chạy thật của `ZaloCRM` giải thích **vì sao `CMD 510/511` chạy được nhưng `mode: "phone"` (`CMD 590/591`) hoàn toàn không hoạt động**:

| # | Lỗi đo được trong `omni-core` | Vị trí mã nguồn | Đối chiếu chuẩn chạy thật (`ZaloCRM`) |
|---|---|---|---|
| **1** | **Sai tên key `req_id` & Round 1 thiếu `queries`/`priority`/`batchSize`** | `pkg/zcago/listener/messaging.go` (L86–109, L152)<br>`pkg/zcago/phonesync/restore.go` (L176–178) | `SendSyncV2Request` truyền `requireID = true` nên chèn `"req_id"` (snake_case), trong khi Zalo chỉ nhận **`"reqId"`** (camelCase, `requireID = false`). Round 1 chỉ gửi `{"type":"conversation"}`, thiếu `priority: 0`, `batchSize: 2000`, `queries: [{ partition: "", from, to, limit: 2147483647 }]` → **app mobile không nhận prompt `"ĐỒNG BỘ NGAY"` (`#2081`)**. |
| **2** | **`zproto.go` dùng AES-GCM tự đoán, KHÔNG phải `libzproto` thật; giải mã sai thứ tự chunk** | `pkg/zcago/phonesync/zproto.go` (L39–111)<br>`pkg/zcago/phonesync/restore.go` (L218–245) | Code Go tự giả định `[32B peerPub][12B nonce][AES-GCM]` với `SHA256(...)`, unit test chỉ pass ảo bằng `EncryptMessageForTest`. Thực tế Zalo mã hóa bằng **`libzproto_wasm_bg.wasm`** (`Vox7`). Ngoài ra `restore.go` giải mã nguyên `blob` *trước* khi `SplitLengthPrefixedChunks`, và bỏ qua `plaintext` từ `batchType == 2` (`continue` L223). |
| **3** | **`proto_decode.go` dùng Protobuf schema tự chế, lệch `Sync2.Conversation` & `Sync2.Message`** | `pkg/zcago/phonesync/proto_decode.go` (L40–163) | Code Go parse phẳng `SyncChunk { repeated SyncedMessage messages = 1; }` (`msgType` string). Schema thật (`1y5R`) là `SyncChunk { repeated Partition partitionsList = 1; }`, mỗi `Partition` có `id` (`oneone/<gid>` / `group/<gid>`) và `messagesList`, `msgType` là enum số `0..36`, kèm `meta.attachsList`; và thiếu bước `buildThreadMap` + `/api/gid/decrypt`. |
| **4** | **Tạo mới Identity Keypair `ik` cho từng shard Round 2** | `pkg/zcago/phonesync/restore.go` (L160 & L285) | `RunRound1Conversation` tạo 1 `ik`, rồi mỗi `runMessageShard` ở Round 2 lại tạo `ik` mới. Bản `ZaloCRM` tạo **duy nhất 1 cặp `ik`** dùng suốt cả Round 1 & toàn bộ Round 2 (chỉ đổi `ek` cho từng session) để điện thoại chỉ xác nhận 1 lần. |
| **5** | **Thiếu `isLast`, `idx`, `scopes` trên `TransferSync2Event`** | `pkg/zcago/listener/events/controls.go` (L33–42)<br>`pkg/zcago/phonesync/restore.go` (L244, L322) | `TransferSync2Event` không đọc `isLast`, `idx`, `scopes`, khiến Round 1 `return` ngay sau data batch đầu tiên, Round 2 dựa vào timer 2s đoán mò thay vì điều kiện `sawLast || covered >= want` và không sắp xếp `batchType == 2` trước theo `idx`. |

> **Rủi ro UI hiện tại:** Ở `omni-web-next` (`src/api/channel.ts`, `use-history-sync.ts`, `use-thread-actions.ts`), toàn bộ nút đồng bộ đang **mặc định gửi `mode: 'phone'`**, tức người dùng bấm đồng bộ là rơi thẳng vào luồng `CMD 590` đang lỗi thay vì `CMD 510/511`.

---

## §1. So Sánh 2 Luồng Sync: `CMD 510/511` vs `CMD 590/591` (`transfer-sync-v2`)

| Tiêu chí | `CMD 510/511` (`RequestOldMessages`) | `CMD 590/591` (`transfer-sync-v2` — Phone-Backed Restore) |
|---|---|---|
| **Nguồn dữ liệu** | Server buffer của Zalo (thường rất ngắn hoặc rỗng với tin DM cũ) | **Điện thoại đang đăng nhập Zalo** (kéo toàn bộ lịch sử 90 ngày/cửa sổ, yêu cầu bấm **"ĐỒNG BỘ NGAY"** trên mobile) |
| **WebSocket Command** | `cmd=510` (DM) / `cmd=511` (Group), `subCmd=1`, `"req_id"` | `cmd=590, subCmd=0` (khởi tạo) & `cmd=591, subCmd=0` (dispose), **`"reqId"`** |
| **Event trả về** | `OldMessages` (`1_510_1`, `1_511_1`) | `1_590_*` / `1_591_*` (ack/lỗi) + `CMD 601 act_type="transfer_sync2"` (`transfer_status`, `upload_batch`) |
| **Mã hóa & Nén** | AES-GCM frame WebSocket thông thường | **Real WASM `libzproto_wasm_bg.wasm` (chạy qua pure-Go `wazero`)** + `[u32 LE]` framing + **`zstd`** + **Protobuf `Sync2.Conversation` (`Ho1Y`) & `Sync2.Message` (`1y5R`)** |
| **Trạng thái xử lý** | Đã chạy ổn định (`#1967`, `#1996`, `#2075`) | **Phương án A (chốt sửa):** Phase Z1 (`#2081`) vá wire frame/session; Phase Z2 (`wazero` + Protobuf thật + `gid/decrypt`); Phase Z3/Z4 UI Dual-Mode |

---

## §2. Kiến Trúc & Luồng Chuẩn `transfer-sync-v2` (Option A Pure-Go `wazero`)

```mermaid
sequenceDiagram
    participant Core as Omni Core (pkg/zcago + wazero)
    participant WS as Zalo WebSocket
    participant Phone as Zalo Mobile App
    participant CDN as Zalo Blob CDN (msgUrl)
    participant GidAPI as Zalo Profile (/api/gid/decrypt)

    Core->>Core: 1. Ensure WASM assets (libzproto_wasm_bg.wasm) + Load wazero VM
    Core->>Core: 2. Generate 1 Identity Keypair (ik) chung + ek_conv
    Core->>Core: 3. Build ThreadMap (GetAllFriends + GetAllGroups + GetGroupInfo)
    Core->>WS: 4. Send cmd=590, subCmd=0, reqId="req_conv_..." (type="conversation", priority=0, queries=[...])
    WS->>Phone: Push prompt "DONG BO NGAY"
    WS-->>Core: 1_590_* (fail-fast neu error_code != 0)
    WS-->>Core: cmd=601 transfer_status status=3 -> emit waiting_phone_confirm
    Phone-->>WS: User bam "DONG BO NGAY"
    WS-->>Core: cmd=601 transfer_status status>=4 -> confirmed

    loop upload_batch cho Round 1 (den khi isLast=true)
        WS-->>Core: cmd=601 upload_batch (batchType, idx, msgUrl, isLast)
    end
    Core->>CDN: Tai blob -> sort (batchType=2 truoc, tang dan idx) -> SplitLengthPrefixedChunks
    Core->>Core: wazero decryptMetadata/decryptMessage -> zstd -> Sync2.Conversation.SyncChunk
    Core->>GidAPI: ResolveNonFriendDms (/api/gid/decrypt batch 50) cho DM khach la oneone/<gid>
    Core->>WS: cmd=591 dispose conv session

    Note over Core,CDN: Round 2 — Giu nguyen ik, chia 90d window (1d overlap), shard 30, wave 4
    loop Moi wave & shard
        Core->>Core: Generate ek_msg moi (giu nguyen ik)
        Core->>WS: Send cmd=590 (reqId="req_msg_...", type="message", priority=2, batchSize=2000, queries=shard)
        WS-->>Core: upload_batch (den khi isLast || covered >= want)
        Core->>CDN: Tai & decode tung chunk -> Sync2.Message.SyncChunk -> classify -> DB + Socket.IO
        Core->>WS: cmd=591 dispose msg session (always via defer/WithoutCancel)
    end
```

---

## §3. Chi Tiết Triển Khai Bắt Buộc Trong Go (`omni-core`)

### §3.1 Hợp Đồng Frame WebSocket `CMD 590`, `CMD 591` & `CMD 601` (`Phase Z1` — `#2081`)

1. **`SendSyncV2Request` (`pkg/zcago/listener/messaging.go`):**
   - Dùng `ln.SendWS(ctx, payload, false)` (TUYỆT ĐỐI không gọi `addRequestID` vì sẽ chèn `"req_id"` sai chuẩn).
   - Đặt **`"reqId": "req_" + kind + "_" + syncID[:6]`** ngang hàng với `"data"` trong `WSPayload.Data`, y hệt `DisposeSyncV2Session`:
     ```json
     {
       "data": {
         "syncId": "<uuid>",
         "syncType": 0,
         "ek": "<base64(32B)>",
         "ik": "<base64(32B)>",
         "toDevice": 0,
         "tempKey": "",
         "deviceName": "OmniCRM",
         "req": { ... },
         "ver": 1,
         "ussidx": 0
       },
       "reqId": "req_conv_5e6ecc"
     }
     ```
2. **Round 1 Conversation Payload (`pkg/zcago/phonesync/restore.go`):**
   - `req` bắt buộc đủ 4 field:
     ```json
     {
       "type": "conversation",
       "priority": 0,
       "batchSize": 2000,
       "queries": [{ "partition": "", "from": 0, "to": 9007199254740991, "limit": 2147483647 }]
     }
     ```
   - Tạo **`ik` đúng 1 lần duy nhất** ở đầu `RestorePhoneHistoryWithOptions` / `Coordinator` và dùng chung `ik` đó cho Round 1 lẫn tất cả shard Round 2 (mỗi shard chỉ tạo mới `ek`).
3. **`TransferSync2Event` (`pkg/zcago/listener/events/controls.go`):**
   - Bổ sung fields: `IsLast bool` (`json:"isLast"`), `Idx int` (`json:"idx"`), `Scopes []SyncScope` (`json:"scopes"` trong đó `SyncScope { Partition string }`).
   - Điều kiện xong phiên (`isSessionComplete`): `ev.IsLast || (len(want) > 0 && len(covered) >= len(want))`.
   - Thứ tự giải mã batch: gom đủ batches của phiên -> sort `batchType == 2` đứng đầu, còn lại tăng dần theo `idx` -> với mỗi blob tải về từ CDN, chạy `SplitLengthPrefixedChunks(blob)` **trước**, rồi mới gọi `DecryptMetadata` (khi `batchType == 2`, vừa cập nhật `sessionRecord` vừa lấy `plaintext` đưa vào giải nén/Protobuf) hoặc `DecryptMessage` (khi `batchType != 2`).

### §3.2 Pure-Go WASM `libzproto` Qua `wazero` (`Phase Z2`)

- **Runtime:** Dùng `github.com/tetratelabs/wazero` (pure Go, zero CGO, chạy được trong container Docker scratch/alpine không cần Node.js).
- **Quản lý WASM Asset (`pkg/zcago/phonesync/assets.go`):**
  - Đọc thư mục cấu hình từ env `ZALO_SYNC_ASSETS_DIR` (mặc định `/var/lib/omni/zalo-sync-assets`).
  - Tìm `sync-v2-worker.<hash>.js` và `libs/libzproto_wasm_bg.<hash>.wasm` từ `https://chat.zalo.me/`, cache theo build `<hash>` để chỉ tải 1 lần khi build Zalo thay đổi (hỗ trợ pre-seed file local cho môi trường offline/airgapped + bọc `pkg/resilience.ExecuteWithRetry`).
  - Gọi 3 export từ `libzproto_wasm_bg.wasm`:
    1. `generateKeyPair() -> (ikPub, ikPriv)` (export `e()` trong webpack `Vox7`)
    2. `decryptMetadata(metaChunk, ikPub, ikPriv, ekPriv) -> (sessionRecord, plaintext)` (export `j()`)
    3. `decryptMessage(msgChunk, sessionRecord) -> plaintext` (export `i()`)
  - Ghi rõ minimal `wasm-bindgen` host import bridge trong Go (`__wbg_crypto`, `getRandomValues`, `text_decoder`, `__wbindgen_malloc`/`free`, panic trap handler) và **verify decode trực tiếp trên 1 fixture blob thật bắt từ Zalo Web** trong unit test.

### §3.3 Real Protobuf `ConvSyncChunk` & `SyncChunk`, Thread Resolution & Message Classifier (`Phase Z2`)

1. **Protobuf thật (`Ho1Y` `Sync2.Conversation` & `1y5R` `Sync2.Message`):**
   - Extract chính xác `.proto` field tags từ `pb.conversation.js` (`Ho1Y`) & `pb.message.js` (`1y5R`) và sinh mã Go chuẩn:
     - `ConvSyncChunk` trả danh sách hội thoại (`convId`, `convType` DM vs Group, `lastTs`, `name`).
     - `SyncChunk` trả **`partitionsList`** → mỗi partition có `id` (`"oneone/<gid>"` | `"group/<gid>"`) và **`messagesList`** (`globalId`, `clientId`, `senderId`, `timestamp`, `msgType` int `0..36`, `msgStatus`, `content`, `meta.attachsList`).
2. **Thread Resolution (`buildThreadMap` + `/api/gid/decrypt`):**
   - Trước Round 2, gọi `GetAllFriends` & `GetAllGroups`/`GetGroupInfo` (batch 50) lập bảng `gid -> { numericID, name, threadType }`.
   - Với các hội thoại DM khách lạ (`opaqueDmGids`: `convType != 2` chưa có trong `threadMap`), gọi `GET <profile_url>/api/gid/decrypt` (batch 50, nghỉ 300ms giữa các batch, tham số `encodeAES({ globalUids, imei })`) để phân giải `oneone/<gid>` thành UID số gửi lại tin được.
   - Hỗ trợ hợp nhất trùng hội thoại (`pickNumericCanonical` + `planMessageMove`): nếu trước đó đã tồn tại hội thoại `oneone/<gid>` và sau khi giải mã ra UID số, hợp nhất tin nhắn về hội thoại UID số sạch sẽ dựa trên key unique `(conversation_id, zalo_msg_id)`.
3. **Phân loại Message & Media (`classify.go`):**
   - Map đủ 17 mã `msgType` (`0: text`, `2: doodle`, `3/4: photo`, `6: voice`, `10: sticker`, `12: link`, `15: card`, `18: location`, `19: video`, `20: group_event`, `21: profile_card`, `22: file`, `23: gif`, `24: event`, `26: poll_event`, `36: deleted`) và phân loại CDN URL (`photo-stal-*`, `video-stal-*`, `file-stal-*`, `zalo-gif`).
   - Định danh tin nhắn bằng `syncMsgId` (ưu tiên `globalId` nếu `!= 0`, fallback `clientId`).

---

## §4. Quy Chuẩn UI/UX Dual-Mode Trên `omni-web-next` (`Phase Z3`) & `omni-web` (`Phase Z4`)

1. **Tách rõ 2 chế độ cho nhân viên chọn (KHÔNG tự ép `mode: 'phone'` mặc định khi user chỉ muốn lấy tin gần nhất):**
   - **Chế độ 1 (Mặc định an toàn): `Đồng bộ nhanh từ Zalo Server (CMD 510/511)`** — không cần chạm điện thoại, trả tin gần nhất từ buffer Zalo trong 3–10 giây.
   - **Chế độ 2: `Khôi phục sâu từ điện thoại (CMD 590/591)`** — kèm mô tả rõ ràng, modal xác nhận nhắc mở app Zalo trên điện thoại.
2. **Hiển thị đầy đủ trạng thái thật từ Backend:**
   - Khi nhận `state === "waiting_phone_confirm"` → hiện banner vàng nổi bật: *"Đã gửi lệnh tới Zalo trên điện thoại — Vui lòng mở app Zalo và bấm **ĐỒNG BỘ NGAY**."*
   - Hiển thị tiến trình số hội thoại đã quét / số tin mới đã nạp vào DB + thông báo lỗi cụ thể khi nhận `1_590_*` hoặc timeout (tuyệt đối không quay vòng 5 phút im lặng).

---

## §5. Kế Hoạch Triển Khai Phân Rã & Ma Trận Kiểm Thử (10 Kịch Bản)

| Phase | Repo & Issue | Trạng thái Board | Nội dung trọng tâm |
|---|---|---|---|
| **Phase Z1** | [`omni-core#2081`](https://github.com/hongta0506/omni-core/issues/2081) | Project #11 (`Todo`) | Sửa wire frame `CMD 590` (`reqId`, Round 1 `queries`/`priority`/`batchSize`, giữ 1 `ik` chung), thêm `isLast`/`idx`/`scopes` vào `TransferSync2Event`, sửa trình tự `SplitLengthPrefixedChunks` + giữ `plaintext` của `batchType=2`, kiểm chứng prompt `"ĐỒNG BỘ NGAY"` bật thật trên điện thoại. |
| **Phase Z2** | [`omni-core#2127`](https://github.com/hongta0506/omni-core/issues/2127) | Project #11 (`Todo`) | Thay AES-GCM giả trong `zproto.go` bằng pure-Go **`wazero` + `libzproto_wasm_bg.wasm`**, thay `proto_decode.go` bằng **Protobuf `Ho1Y`/`1y5R` thật**, thêm `buildThreadMap` + `/api/gid/decrypt` + merge trùng `oneone/<gid>` + `classify.go` (`0..36` types & CDN attachments). |
| **Phase Z3** | [`omni-web-next#797`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/797) | `Development` (`Todo`) | Bỏ hardcode default `mode: 'phone'` sang Dual-Mode picker (Server 510/511 mặc định vs Phone 590/591), banner `waiting_phone_confirm` nhắc bấm **"ĐỒNG BỘ NGAY"**, progress + lỗi `1_590_*` fail-fast. |
| **Phase Z4** | [`omni-web#284`](https://github.com/hongta0506/omni-web/issues/284) | Project #11 (`Todo`) | Vue 3.5 + Vuetify 4 parity cho Dual-Mode history sync picker, cảnh báo `waiting_phone_confirm`, `v-dialog` xác nhận, error retry. |

### Ma Trận 10 Kịch Bản Kiểm Thử Bắt Buộc
1. **Wire Envelope `CMD 590`:** Snapshot JSON frame kiểm tra có `"reqId"` (không có `"req_id"`), `priority: 0`, `batchSize: 2000`, `queries` non-empty ở Round 1 và cùng 1 `ik` xuyên suốt Round 1 + Round 2.
2. **Error Propagation `1_590_*`:** Frame `1_590_0` với `error_code != 0` trả lỗi tức thì `< 1s` lên UI thay vì treo 5 phút.
3. **Completion & Chunk Ordering:** `batchType == 2` chạy sau `batchType == 1` trong mạng vẫn được sort chạy trước theo `idx`, giữ nguyên `plaintext` của `batchType == 2`, và chạy `SplitLengthPrefixedChunks` trước `Decrypt`.
4. **`wazero` Real WASM Decrypt Test:** Giải mã thành công fixture `metaChunk` + `msgChunk` thật từ Zalo (không tự encrypt bằng key giả trong test).
5. **Real Protobuf `ConvSyncChunk` & `SyncChunk`:** Giải mã đúng `partitionsList -> messagesList`, `msgType` `0..36`, và `meta.attachsList`.
6. **Zstd / Zlib / Gzip Decompress:** Giải nén đúng payload thật của `transfer-sync-v2`.
7. **Non-Friend DM Resolution (`/api/gid/decrypt`):** Gửi batch <= 50, nghỉ 300ms, gộp đúng `oneone/<gid>` sang UID số mà không nhân đôi tin nhắn (`planMessageMove`).
8. **90-Day Window & Cancellation:** Chia cửa sổ 90 ngày + 1 ngày overlap; hủy `ctx` luôn gọi `DisposeSyncV2Session` (`CMD 591`) qua `context.WithoutCancel`.
9. **End-to-End Account Live Test (`3017654c-d6ee-4d31-901c-c94d4fdf2d0f`):** Prompt bật trên app Zalo mobile, bấm **"ĐỒNG BỘ NGAY"** → tin nhắn trước ngày 04/12 đổ về `omni_db` và hiện trên UI Next/Vue.
10. **UI Dual-Mode UX (`Z3` & `Z4`):** Chọn `CMD 510/511` chạy nhanh không cần điện thoại; chọn `CMD 590/591` hiện rõ banner `"ĐỒNG BỘ NGAY"` và lỗi fail-fast nếu từ chối/quá hạn.
