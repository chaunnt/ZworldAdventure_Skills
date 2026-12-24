---
name: cach-lap-trinh-wrapper-zalo-bot-nhom-lay-tin-dinh-ky-va-tra-loi
description: Kết nối Zalo Bot (Zalo Bot Platform) qua wrapper API của connector Dịch vụ công bằng credentialHash - kết nối bot, đọc danh sách nhóm và hội thoại bot đã nhận tin, đọc tin nhắn, xem trạng thái bot, gửi tin trả lời - và cách module ZaloBotGroup trong backend gọi Zalo Bot API bằng HTTP (getMe, getUpdates long polling, sendMessage), tự nạp bot khi server khởi động. Dùng khi cần trả lời tin nhắn nhóm Zalo qua bot, kiểm tra bot còn chạy không, hoặc khi sửa module ZaloBotGroup.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Zalo Bot qua wrapper Dịch vụ công: kết nối bot bằng credentialHash, tự nạp khi khởi động, getUpdates lưu nhóm ra file, đọc tin, trạng thái, trả lời."
  keywords: "Zalo Bot, Zalo Bot Platform, bot-api.zaloplatforms.com, getUpdates, long polling, webhook, sendMessage, nhóm Zalo, chat_type GROUP, ZaloBotGroup, credentialHash, connector Dịch vụ công"
---

# Zalo Bot nhóm: lấy tin định kỳ và trả lời qua wrapper Dịch vụ công

Zalo Bot (Zalo Bot Platform) khác Zalo OA: bot có Bot Token riêng, API giống Telegram. Wrapper gọi HTTP thẳng, không dùng SDK.

## Dùng qua connector (agent)

1. `search_api("ZaloBotGroup")` → `get_api_schema` cho route cần gọi.
2. Có `credentialHash` chưa? Xem `POST /CredentialVault/user/getSavedAccountListCredentialVault` với `moduleName="ZaloBotGroup"`. Chưa có → skill `cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash` với `moduleName="ZaloBotGroup"`. Form hỏi 2 ô: **tên gợi nhớ của bot** và **Bot Token**. Không hỏi token trong chat.
3. `POST /ZaloBotGroup/connectBot` `{ credentialHash }`. Gặp `ZALO_BOT_GROUP_WEBHOOK_ACTIVE`: bot đang cài webhook, Zalo không cho getUpdates. Hỏi người dùng có gỡ webhook không (hệ thống đang nhận tin qua webhook sẽ ngừng nhận); đồng ý thì gọi lại với `removeExistingWebhook: true`.
4. Đọc: `getChatList` (lọc `chatType: GROUP|PRIVATE`, `onlyWaitingForReply: true` để lấy hội thoại chưa trả lời), `getChatMessageList` `{ credentialHash, chatId, limit }`, `getBotStatus`, `getConnectedBotList`.
5. Trả lời: `sendReplyMessage` `{ credentialHash, chatId, text }` (1-2000 ký tự). Gửi tin thật: hỏi người dùng xác nhận nội dung và nhóm trước.
6. Ngừng: `disconnectBot` (giữ token và tin đã lưu).

Bẫy:

- Trong nhóm, Zalo chỉ gửi cho bot tin có **@nhắc bot**. Nhóm chưa ai @bot thì không có trong `getChatList`.
- Zalo chưa trả tên nhóm trong update: `chatName` của nhóm có thể `null`, nhận nhóm qua nội dung tin và người gửi.
- `TOKEN_REJECTED` trong `getBotStatus`: token sai hoặc đã đổi → người dùng nhập lại token qua link mới (cùng tên gợi nhớ thì hash giữ nguyên), rồi `connectBot` lại.

## Zalo Bot API mà wrapper gọi (cho người lập trình)

`POST https://bot-api.zaloplatforms.com/bot<BOT_TOKEN>/<method>`, body JSON, kết quả `{ ok, result }` hoặc `{ ok: false, error_code, description }`. Tài liệu: bot.zaloplatforms.com/docs.

| Method | Body | Kết quả |
|---|---|---|
| `getMe` | `{}` | `{ id, account_name, account_type, can_join_groups }` |
| `getWebhookInfo` / `deleteWebhook` | `{}` | `{ url, updated_at }` (url rỗng = chưa cài) |
| `getUpdates` | `{ "timeout": "30" }` (chuỗi, giây) | **1 update mỗi lần**, không phải mảng. Không có tin: `error_code 408` |
| `sendMessage` | `{ chat_id, text }` | `{ message_id, date }` |

Update: `{ event_name: "message.text.received", message: { from: { id, display_name, is_bot }, chat: { id, chat_type: "PRIVATE"|"GROUP" }, text, message_id, date } }`. Sự kiện khác: `message.image.received` (`photo`), `message.sticker.received` (`sticker`), `message.voice.received` (`voice_url`).

Bẫy khi code:

- getUpdates và webhook loại trừ nhau. Không tự gỡ webhook của người khác; chỉ gỡ khi có cờ đồng ý.
- URL chứa token: không log URL, không ném nguyên lỗi axios ra ngoài (lỗi axios có `config.url`).
- Vòng lấy tin gọi nối tiếp (await xong mới gọi lần sau), không dùng `setInterval` chồng lần gọi. Lỗi mạng chờ tăng dần; 401/403/404 = token hỏng → đọc lại kho (người dùng có thể vừa nhập token mới) rồi mới đánh dấu REJECTED.
- Server tự khởi động lại hoặc deploy lại: lúc start phải nạp lại mọi bot ACTIVE. Muốn nạp được thì file registry phải giữ apikey + credentialHash (mã hoá bằng khoá server), vì kho tài khoản mã hoá theo apikey.
- Chạy nhiều instance cùng lúc thì chỉ 1 instance được lấy tin của 1 bot (tắt bằng `ZALO_BOT_GROUP_POLLING_ENABLED=false`), nếu không tin bị chia nhau.

Kinh nghiệm chạy thật (404 của getWebhookInfo, chatId nhóm, chẩn đoán qua log): `references/kinh-nghiem-chay-that-zalo-bot-api-webhook-404-nhom-zgr.md`.

## Vị trí code trong backend connector

`ThirdParty/ZaloBotPlatform/ZaloBotPlatformAPI.js` (request HTTP), `API/ZaloBotGroup/` (route, manager, `ZaloBotGroupFunctions.js` vòng lấy tin + lưu hội thoại, `resourceAccess/ZaloBotGroupLocalStorage.js` file mã hoá trong `running/ZaloBotGroup/`, `cronjob/ZaloBotGroupCronjob.js` gọi từ `app.js`). Thử offline không gọi Zalo thật: tool `api-mcp/kiem_thu_module_zalo_bot_group_voi_zalo_bot_api_gia_lap_khong_goi_that.js` trong kho Vault.

## Ví dụ (dữ liệu giả)

```json
{ "data": [ { "chatId": "a1b2c3d4", "chatType": "GROUP", "chatName": null, "lastSenderName": "Nguyễn Văn A",
  "lastMessagePreview": "@bot cho hỏi lịch đăng kiểm", "isWaitingForReply": true, "savedMessageCount": 3 } ], "total": 1 }
```
