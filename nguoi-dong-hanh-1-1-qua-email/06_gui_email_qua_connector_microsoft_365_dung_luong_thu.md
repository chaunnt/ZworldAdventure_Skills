---
name: gui-email-connector-m365-nguoi-dong-hanh
description: Việc nhỏ, kỹ thuật — gửi thư cho khách qua connector Microsoft 365 (Outlook): thư mới vs đáp trong luồng, thẻ HTML được phép, các bẫy của công cụ tìm thư.
---

# Gửi email qua connector Microsoft 365

## Nạp công cụ
`ToolSearch "outlook"` rồi `select:` các tool: `outlook_email_search`, `read_resource`, `outlook_send_mail`, `outlook_create_reply_draft`, `outlook_send_draft`.

## Thư mới (luồng mới)
`outlook_send_mail` — `to` [địa chỉ khách], `subject`, `body`, `bodyType: "html"`.

## Đáp trong luồng khách đang trả lời
1. `outlook_create_reply_draft` với `messageId` = thư **của khách** (không phải thư của mình), `body` + `bodyType: "html"`.
2. `outlook_send_draft` với id draft vừa tạo.

## HTML
- Chỉ dùng `p`, `br`, `b`, `i`, `div`. Không ảnh, không `style`, không `span` (draft sẽ bị từ chối, `send_mail` sẽ lọc).
- Không gọi API tạo ảnh.

## Bẫy khi tìm thư
- `afterDateTime` không có múi giờ được hiểu là UTC → ghi rõ `Z` hoặc offset (giờ Việt Nam = UTC+7).
- `order` không áp dụng khi có `query`/`recipient`; kết quả có thể không theo ngày → tự so ngày.
- `folderName` + ngày + `recipient` bị từ chối cùng lúc → bỏ `folderName`, lọc bằng `recipient` + `afterDateTime`.
- Kiểm tra "hôm nay đã gửi chưa": `recipient` = khách, `afterDateTime` = 00:00 hôm nay (UTC+7).

## Không làm
- Không CC ai trên thư gửi khách.
- Không dùng hộp thư công việc chung cho khách thật.
