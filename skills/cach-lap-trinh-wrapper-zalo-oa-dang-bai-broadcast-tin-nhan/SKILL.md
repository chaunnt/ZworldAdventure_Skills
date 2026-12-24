---
name: cach-lap-trinh-wrapper-zalo-oa-dang-bai-broadcast-tin-nhan
description: Dùng và mở rộng wrapper Zalo Official Account (OA) trong connector Dịch vụ công - đăng bài lên OA có mode broadcast, danh sách bài viết, danh sách hội thoại, chi tiết tin nhắn, trạng thái follow OA, gửi tin nhắn. Dùng khi cần thao tác Zalo OA qua connector, hoặc khi thêm API mới vào các module ZaloOA* của backend.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Zalo OA qua wrapper Dịch vụ công: đăng bài có broadcastMode, list bài, hội thoại, chi tiết tin nhắn, trạng thái follow, gửi tin; gọi HTTP thẳng."
  keywords: "Zalo OA, Official Account, openapi.zalo.me, broadcast, bài viết, article, tin nhắn, conversation, follow, user_is_follower, wrapper API, connector Dịch vụ công"
---

# Zalo OA qua wrapper connector Dịch vụ công

Nguyên tắc: gọi thẳng HTTP tới `https://openapi.zalo.me` (header `access_token`), **không dùng SDK**. Mọi API đóng thành wrapper trong repo backend connector, 4 module: `ZaloOAAuthentication`, `ZaloOAArticle`, `ZaloOAMessage`, `ZaloOAPageInfo`. Mỗi module đều có sẵn route đăng nhập (`getAuthorizeUrl`, `loginByRefreshToken`, `loginViaForm`, `acceptConsent`, `getTokenStatus`).

## Dùng qua connector (agent)

1. `search_api("ZaloOA")` → `get_api_schema` trước khi gọi, không đoán field.
2. Mọi API cần `loginIdentifier` = `oa_id` của OA đã cấp quyền. Lỗi `ZALO_OA_CONSENT_REQUIRED` → hỏi người dùng rồi `user/acceptConsent`. Lỗi `ZALO_OA_LOGIN_REQUIRED` → `user/getAuthorizeUrl` với appId/appSecret người dùng đưa (hoặc người dùng tự mở `user/loginViaForm`), admin OA mở link đồng ý. Luôn làm theo `agentGuideline`.
3. Bảng API:

| Việc | API (POST) | Ghi chú |
|---|---|---|
| Đăng bài | `/ZaloOAArticle/user/createArticle` (bài thường), `createVideoArticle` | Hỏi xác nhận trước. Mặc định chờ ~15 giây lấy article id |
| Đăng bài + broadcast | như trên, thêm `broadcastMode: true`, `broadcastTarget` tuỳ chọn | Đăng xong gửi luôn tới người quan tâm, trừ hạn mức. Bài phải `status=show`. Kết quả có `broadcast.isSent`; nếu `false` thì `verifyArticle(token)` rồi `broadcastArticle` |
| Broadcast bài có sẵn | `/ZaloOAArticle/user/broadcastArticle` | `target` để `{}` = tất cả người quan tâm |
| Danh sách bài | `/ZaloOAArticle/user/getArticleList` | `limit` tối đa 10, `articleType` normal/video |
| Danh sách hội thoại | `/ZaloOAMessage/user/getRecentChatList` | 10 hội thoại/trang, có `message_id`, user id |
| Lịch sử 1 hội thoại | `/ZaloOAMessage/user/getConversation` | `userId`, 10 tin/trang |
| Chi tiết 1 tin nhắn | `/ZaloOAMessage/user/getMessageDetail` | `userId` + `messageId`; quét `maxScanPages` trang gần nhất (mặc định 5) |
| Trạng thái follow | `/ZaloOAPageInfo/user/checkFollowStatus` | Trả `isFollower`, tên hiển thị, ngày tương tác gần nhất |
| Gửi tin | `/ZaloOAMessage/user/sendTextMessage` (và image, file, sticker, transaction, promotion...) | Hỏi xác nhận trước. Tin tư vấn chỉ gửi được trong khung tương tác Zalo cho phép |

Bộ lọc `broadcastTarget`: `ages` (0: 0-12, 1: 13-17, 2: 18-24, 3: 25-34, 4: 35-44, 5: 45-54, 6: 55-64, 7: 65+), `gender` (0 tất cả, 1 nam, 2 nữ), `regions` (0 Bắc, 1 Trung, 2 Nam), `cities` (mã tỉnh của Zalo), `platforms` (1 iOS, 2 Android, 3 Windows Phone).

## Endpoint Zalo mà wrapper gọi (cho người lập trình)

| Việc | Endpoint |
|---|---|
| Tạo / sửa / xoá bài | `POST /v2.0/article/create`, `/update`, `/remove` → trả `token`, Zalo xử lý bất đồng bộ |
| Lấy article id | `POST /v2.0/article/verify` `{ token }` (poll tới khi có `data.id`) |
| Danh sách / chi tiết bài | `GET /v2.0/article/getslice?offset&limit&type`, `GET /v2.0/article/getdetail?id` |
| Broadcast bài | `POST /v2.0/oa/message` `{ recipient: { target: {...} }, message: { attachment: { type: "template", payload: { template_type: "media", elements: [{ media_type: "article", attachment_id: <id> }] } } } }`, giá trị target là chuỗi nối dấu phẩy |
| Hội thoại gần nhất | `GET /v2.0/oa/listrecentchat?data={"offset":0,"count":10}` |
| Lịch sử hội thoại | `GET /v2.0/oa/conversation?data={"user_id":"...","offset":0,"count":10}` |
| Chi tiết người dùng / follow | `GET /v3.0/oa/user/detail?data={"user_id":"..."}` → `user_is_follower` |
| Gửi tin | `POST /v3.0/oa/message/cs` (tư vấn), `/transaction`, `/promotion` |

Bẫy:
- Zalo **không có API lấy 1 tin nhắn theo id**: phải quét `conversation` theo trang (tối đa 10 tin/trang) và so `message_id`.
- Zalo trả HTTP 200 kèm `error` khác 0 khi lỗi; mã `-216`, `-124`, `-14002` là token hỏng → refresh 1 lần rồi gọi lại. Mã `-213`: người dùng chưa quan tâm OA → `checkFollowStatus` trả `isFollower: false`.
- Broadcast không gửi được bài đang ẩn; chặn ở tầng hàm để báo lỗi rõ.
- Khi chạy thử thật chỉ gọi API đọc; không đăng bài, broadcast hay gửi tin khi chưa được người dùng đồng ý.

## Chạy thử hàm khi máy chưa cài package

Dùng tool Vault `api-mcp/nap_module_nodejs_khong_cai_package_bang_stub_require_cache_de_test_ham.js`: stub `axios`, nhét hàm gọi API giả vào `ThirdParty/ZaloOA/ZaloOAAuthenticationFunctions.js`, rồi gọi hàm trong `ZaloOA*Functions.js` với dữ liệu giả. Test đầy đủ có ở `ThirdParty/ZaloOA/test/ZaloOA.spec.js` (mock `axios.request`).
