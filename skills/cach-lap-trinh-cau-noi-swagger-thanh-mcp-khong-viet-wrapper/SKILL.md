---
name: cach-lap-trinh-cau-noi-swagger-thanh-mcp-khong-viet-wrapper
description: Đưa toàn bộ API của một hệ thống có swagger (Swagger 2.0 / OpenAPI 3) vào MCP server có sẵn mà không viết wrapper từng API - đọc swagger, liệt kê endpoint dưới một tiền tố path, trả schema đã resolve $ref, chuyển tiếp lời gọi kèm token người dùng. Dùng khi hệ thống đích có hàng trăm API, hoặc khi muốn 1 connector gọi được API của hệ thống khác sau 1 lần đăng nhập.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Cầu nối swagger → MCP: cache swagger, resolve $ref chống vòng, tiền tố path, phân loại đọc/ghi/xoá, chuyển tiếp kèm token, ẩn tag thanh toán, giới hạn 1 MB."
  keywords: "swagger, OpenAPI, hapi-swagger, MCP bridge, cầu nối API, không wrapper, $ref, search_api, get_api_schema, call_api_read, chuyển tiếp token"
---

# Cầu nối swagger thành MCP (không wrapper từng API)

## Cách làm

1. **Tải swagger** bằng HTTP thẳng (`fetch`, không SDK): URL cấu hình được, mặc định `<host>/swagger.json`; cache 5 phút, tải lỗi thì dùng bản cũ; giới hạn kích thước (swagger nghìn endpoint có thể vài MB). Server production có thể tắt `/swagger.json`: cho đặt URL hoặc file riêng.
2. **Liệt kê endpoint**: mỗi path + method → `{method, path, summary, tags, requiresAuth, action, parameterNames}`. `requiresAuth` = có header `authorization` hoặc `security`. Path params dạng `{id}`.
3. **Gộp vào tra cứu chung** dưới tiền tố, ví dụ `/TTDK/Stations/find` ↔ upstream `/Stations/find`. `search_api` tìm trên cả hai nguồn; nguồn swagger lỗi thì vẫn trả kết quả của server và ghi chú `...Unavailable`.
4. **Schema**: resolve `$ref` (`#/definitions/...`, `#/components/schemas/...`), giới hạn độ sâu (8) và đánh dấu tham chiếu vòng thay vì lặp vô hạn; tách body / query / path params; hỗ trợ `in: body`, `formData`, `requestBody`.
5. **Chuyển tiếp**: chỉ path có trong swagger (không nhận path tuỳ ý); path params kiểm `^[A-Za-z0-9_-][A-Za-z0-9_.-]*$` rồi `encodeURIComponent`; query object → `searchParams`; `redirect: 'manual'`; đọc response theo stream và cắt khi quá 1 MB.
6. **Xác thực**: kết nối OAuth gửi token người dùng của hệ thống đích; kết nối apikey dùng tài khoản lưu trong kho (credentialHash) và tự đăng nhập lại khi hệ thống trả 401/403; endpoint `/partner*` nhận apikey đối tác khi apikey đó do chính hệ thống đích cấp.
7. **Phân loại đọc / ghi / xoá** theo method và tên action cuối path (get/find/search/list... = đọc; delete/remove/cancel... = xoá; còn lại = ghi), để đi đúng tool `call_api_read / write / delete`.
8. **Ẩn nhóm không được phép** theo tag swagger (cấu hình được): danh bạ connector của Anthropic không nhận connector chuyển tiền → mặc định ẩn tag thanh toán.

## Bẫy

- Response chuẩn `{statusCode, message, data}`: HTTP 200 nhưng `statusCode` khác 200 vẫn là lỗi; trả nguyên `message` (đã cắt ngắn) để người dùng biết lý do, không trả lỗi chung chung.
- Không chuyển tiếp token MCP của server sang hệ thống đích; token hệ thống đích nằm mã hoá trong access token.
- Test bằng HTTP server giả trả swagger mẫu có `$ref` vòng, endpoint cần token, endpoint path params, endpoint trả > 1 MB.
