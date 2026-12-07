# Đồng bộ lịch sử chat Zalo — luồng, trạng thái, xử lý sự cố

> Đo ngày **2026-12-04** trên `staging` @ `0433db75`. Nguồn sự thật: mã trong
> `internal/channel/domain/historysync`, `internal/channel/interfaces/http/channel_operations_handler.go`,
> `internal/channel/infrastructure/zalo/gateway_client_{outbound,inbound}.go`.

## 1. Vì sao phải là một operation, không phải một lời gọi blocking

Zalo không trả lịch sử cũ ngay khi ta hỏi. Ta gửi yêu cầu, rồi **Zalo trên điện thoại của người dùng** có thể
hiện thông báo để họ chấp nhận; chỉ sau đó Zalo mới đẩy các batch tin cũ về. Vì vậy:

- Lời gọi HTTP cũ chờ tới khi xong rồi trả "thành công" — kể cả khi chẳng có tin nào về.
- Endpoint hiện tại mở một **operation**, trả `202` ngay, và client **poll** trạng thái thật.

Điều này không chỉ là chi tiết kỹ thuật: nó là khác biệt giữa "đã gửi yêu cầu" và "đã có tin nhắn".

## 2. Luồng

```
client                     omni-core                        zcago                     Zalo / mobile
  |  POST sync-history        |                                |                            |
  |-------------------------> | Start(account) -> operation     |                            |
  |  202 {operationId, ...}   |                                |                            |
  |<------------------------- |                                |                            |
  |                           | BackfillChatHistory ----------> | RequestOldMessages(user)   |
  |                           |                                | RequestOldMessages(group)  |
  |                           |                                |--------------------------> |
  |  GET .../status           |                                |                            |
  |-------------------------> | state=request_sent             |                            |
  |                           |                                |   (mobile có thể hỏi ý kiến)
  |                           |                                | <--------------------------|
  |                           |  progress hook <-------------- | OldMessages() batch        |
  |                           |  state=old_messages_received   |  ghi messages, broadcast   |
  |                           |                                |                            |
  |                           |  backfill trả về tổng đã ghi   |                            |
  |                           |  terminal: ingested | timeout   |                            |
  |  GET .../status           |                                |                            |
  |-------------------------> | 200 {state, ingestedCount}     |                            |
```

Lệnh và phản hồi của giao thức do thư viện `zcago` xử lý (CMD `510`/`511`, phản hồi `1_510_1`/`1_511_1`,
event `OldMessages`). Ta không parse envelope thô; ta chỉ tiêu thụ `listener.OldMessages()`.

### Cơ chế phân trang `lastMsgID` & đếm delta thực tế (`#1967`)
- `pkg/zcago/listener/messaging.go` (`RequestOldMessages`) đặt `"first": lastMsgID == nil` và `"lastId": lastMsgID`. Lần gọi đầu tiên truyền `nil` (`first: true`); các batch tiếp theo phân trang ngược theo `oldestMsgID` nhỏ nhất nhận được từ batch trước (`first: false`, `lastId: &oldestMsgID`, tối đa 5 trang mỗi `ThreadType`) và dừng ngay nếu `oldestMsgID` lặp lại hoặc batch rỗng.
- `doBackfillChatHistory` đếm **chỉ lượng tin nhắn mới được ghi vào Postgres trong cửa sổ operation** (`ingestedDelta = afterCount - beforeCount`), tuyệt đối không đếm lại các dòng `messages` đã tồn tại trước đó trong DB. Nếu `ingestedDelta == 0`, operation kết thúc ở trạng thái `timeout` thay vì báo `ingested` giả.
- **Giới hạn giao thức Zalo Web**: trong `pkg/zcago` hiện chỉ có lệnh WebSocket CMD `510`/`511` (`RequestOldMessages`) để kéo tin nhắn cũ; không có lệnh WebSocket riêng để chủ động bật hộp thoại xác nhận đồng bộ trên điện thoại Zalo (hộp thoại trên mobile do trạng thái phiên Zalo / app di động tự quyết định).

## 3. Trạng thái

| state | nghĩa | ai đặt |
|---|---|---|
| `request_sent` | Đã mở operation, chưa gửi xong yêu cầu tới Zalo | handler |
| `waiting_for_zalo_mobile` | Yêu cầu đã đi; chờ Zalo/mobile phản hồi | gateway (hook tiến trình) |
| `old_messages_received` | Zalo đã bắt đầu trả batch tin cũ | consumer `OldMessages` |
| `ingested` | Đã ghi xong và **có** tin mới vào DB | handler, khi backfill trả tổng > 0 |
| `timeout` | Kết thúc mà **không** có tin nào được ghi | handler |
| `failed` | Gateway trả lỗi | handler |

Hai quy tắc chống tự lừa:

1. **Không có "thành công 0 tin".** Tổng ghi được bằng 0 → `timeout`, kèm lý do.
2. **Trạng thái cuối không bị mở lại.** Một callback tiến trình đến muộn không thể lật `ingested` về
   `old_messages_received` — nếu không, sync đã xong sẽ hiện lại như đang chạy.

Operation sống `15 phút`; hết hạn thì bị dọn và `GET status` trả `404`.

## 4. Hợp đồng API

```http
POST /api/v1/zalo-accounts/{id}/sync-history
-> 202 {"operationId":"...","accountId":"...","state":"request_sent",
        "requestedAt":"...","updatedAt":"...","ingestedCount":0}

GET  /api/v1/zalo-accounts/{id}/sync-history/status?operationId=...
-> 200 {"operationId":"...","state":"ingested","ingestedCount":42, ...}
```

| mã | khi nào |
|---|---|
| `202` | operation được mở |
| `409` | account đã có operation đang chạy (bấm hai lần) |
| `400` | thiếu `operationId`, hoặc `{id}` không phải UUID |
| `404` | sai tenant, hoặc operation không tồn tại/hết hạn, hoặc `operationId` thuộc account khác |
| `503` | gateway chưa sẵn sàng (chưa đăng nhập nick) |

Xác thực: cần JWT hợp lệ; tenant lấy từ claim `tid` (hoặc header `X-Tenant-ID` khi test). Operation của tenant
khác không đọc được — `GET` trả `404` chứ không phải `403`, để không lộ sự tồn tại của account.

## 5. Giới hạn: phía mobile phải đồng ý

Đây là điểm hay bị hiểu sai nhất, nên viết thẳng:

> **Hệ thống không thể tự đồng bộ lịch sử.** Nó gửi yêu cầu tới Zalo. Nếu Zalo trên điện thoại hiển thị yêu cầu
> đồng bộ, người dùng phải mở Zalo và chấp nhận. Trước khi điều đó xảy ra, không có tin cũ nào về — và hệ thống
> **không** được phép báo là đã đồng bộ.

Câu chữ bắt buộc trong UI (đã dùng ở cả Vue và Next):

> "Đã gửi yêu cầu đồng bộ tới Zalo. Hãy mở Zalo trên mobile và chấp nhận đồng bộ nếu Zalo yêu cầu."

Câu chữ **bị cấm**:

> ~~"Mobile đã đồng ý đồng bộ"~~ — ta không có bằng chứng nào cho việc đó; thứ duy nhất ta biết là đã gửi yêu cầu.

## 6. Xử lý sự cố

| Triệu chứng | Nguyên nhân thường gặp | Việc cần làm |
|---|---|---|
| `409` khi bấm đồng bộ | Một operation đang chạy | Chờ nó kết thúc (tối đa 15 phút) rồi bấm lại |
| `timeout` lặp lại | Chưa mở Zalo trên điện thoại, hoặc máy không nhận thông báo | Mở Zalo trên chính điện thoại đang đăng nhập nick đó, thử lại |
| `failed` | Gateway mất kết nối / phiên chết | Kiểm tra nick còn `connected`; nếu phiên chết thì quét QR lại |
| `404` khi poll | Operation hết hạn, hoặc server vừa restart | Bấm đồng bộ lại để mở operation mới |
| `ingested` nhưng không thấy tin | Tin cũ đã có trong DB (ghi trùng bị bỏ qua) | Đối chiếu theo hội thoại, không theo tổng |

Log để tra: `SYNC_HISTORY_STARTED/INGESTED/TIMEOUT/FAILED` (có `thread_type`) và `ZALO_OLD_MESSAGES_RECEIVED`
(số tin mỗi batch, thread type). Grep theo `operation` id trong log là ra toàn bộ vòng đời.

---

## 7. Phân biệt `CMD 510/511` vs Phone-Backed Restore (`transfer-sync-v2` / `CMD 590/591`)

1. **`CMD 510/511` (`mode: "default"` — Đồng bộ nhanh từ buffer server):** Đang **hoạt động ổn định** (`#1967`, `#1996`, `#2075`, `#783`, `#794`), tự phân trang theo `lastMsgID`, tách riêng DM/Group và đếm đúng delta tin mới. Tuy nhiên Zalo server chỉ giữ buffer gần đây nên nhiều DM cũ trả rỗng.
2. **`CMD 590/591` (`mode: "phone"` — Phone-Backed Restore từ điện thoại):** Cần người dùng mở Zalo trên điện thoại bấm **"ĐỒNG BỘ NGAY"** để kéo toàn bộ lịch sử cũ (chia cửa sổ 90 ngày, mã hóa E2EE `libzproto` + `zstd` + Protobuf).
   - **Tình trạng kiểm toán (2026-12-07):** Đã phát hiện 5 lỗi giao thức/codec trong bản Go đầu tiên (`req_id` vs `reqId`, thiếu `queries` ở Round 1, `zproto.go` dùng AES-GCM tự đoán thay vì WASM `libzproto_wasm_bg.wasm`, `proto_decode.go` lệch schema `Ho1Y`/`1y5R`, thiếu `isLast`/`idx`/`scopes`) khiến phone sync chưa bật prompt và chưa giải mã được dữ liệu thật.
   - **Hướng xử lý đã chốt (Phương án A — Pure-Go `wazero`):** Chi tiết kiến trúc sửa lỗi, runtime `wazero`, real Protobuf `Sync2.Conversation`/`Sync2.Message`, `/api/gid/decrypt` và kế hoạch 4 Phase (`Z1` [`#2081`](https://github.com/hongta0506/omni-core/issues/2081) → `Z2` [`#2127`](https://github.com/hongta0506/omni-core/issues/2127) → `Z3` [`#797`](https://gitlab.com/hong.taxuan/omni-web-next/-/work_items/797) → `Z4` [`#284`](https://github.com/hongta0506/omni-web/issues/284)) xem tại:
     - [`contexts/02-channel/zalo-phone-history-sync-spec.md`](../contexts/02-channel/zalo-phone-history-sync-spec.md) (`SPEC-CH-ZALO-PHONESYNC-001` v2.0).
