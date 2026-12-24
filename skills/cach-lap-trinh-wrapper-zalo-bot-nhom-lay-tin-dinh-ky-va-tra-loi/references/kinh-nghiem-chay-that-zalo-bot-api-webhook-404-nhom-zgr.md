# Kinh nghiệm chạy thật Zalo Bot API (24/12/2026)

- `getWebhookInfo` trả `{ ok: false, error_code: 404, description: "Not Found" }` khi bot **chưa từng cài webhook**. Không phải token sai, không phải sai đường dẫn: coi là "chưa có webhook" (null). Lần đầu module coi 404 là token hỏng nên khoá nhầm token trong kho.
- `getMe` chạy được cả `bot-api.zaloplatforms.com` và `bot-api.zapps.me`, cả GET lẫn POST (header server `za-ngx-srv`).
- Token đúng dạng `<số>:<chuỗi>` (ví dụ giả `12345689:abc-xyz`), bản thật dài khoảng 84 ký tự. Khi kết nối lỗi, trả **hình dạng** token (độ dài, đúng dạng, số ký tự vô hình đã bỏ) để chẩn đoán, không trả token.
- Chỉ coi 401/403 là token hỏng. 404 ở hàm khác thường là sai tên API (Zalo ghi "sai đường dẫn hoặc tên API không hợp lệ").
- `chat.id` của nhóm có tiền tố `zgr-` (ví dụ giả `zgr-0a1b2c3d4e5f`), `chat_type: "GROUP"`; hội thoại cá nhân là chuỗi hex, `chat_type: "PRIVATE"`. Update nhóm không có tên nhóm.
- Tin nhắn trong nhóm có dạng `@<tên bot> nội dung` (bot chỉ nhận tin có @nhắc).
- Khi chẩn đoán lỗi phía server: dùng API đọc log của connector (SystemLog readLogLines, fromEnd) và cho module ghi `error_code` + `description` của Zalo vào log; không ghi URL vì URL chứa token.
- Người dùng có thể dán token vào chat: không dùng token đó, khuyên đặt lại token và nhập qua form. Đặt lại token cùng tên gợi nhớ thì credentialHash giữ nguyên; vòng lấy tin đọc lại kho khi Zalo từ chối nên tự nhận token mới.
