---
name: cach-lap-trinh-oauth-mcp-connector-claude-dcr-cimd-pkce
description: Thêm đăng nhập OAuth 2.0 cho MCP server để Claude kết nối được và đạt yêu cầu danh bạ connector của Anthropic, khi tài khoản do một hệ thống khác quản lý (gọi API đăng nhập / đăng ký của hệ thống đó). Dùng khi MCP server đang dùng apikey trong URL, khi chuẩn bị nộp danh bạ connector, hoặc khi Claude báo "Couldn't reach the MCP server" / "Authorization failed".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] OAuth cho MCP server kết nối Claude: 401 + resource_metadata, DCR + CIMD, PKCE S256, client public, refresh xoay vòng, đăng nhập qua API hệ thống gốc."
  keywords: "OAuth 2.0, MCP, Claude connector, DCR, CIMD, PKCE S256, WWW-Authenticate, oauth-protected-resource, authorization server metadata, refresh token, loopback redirect"
---

# OAuth cho MCP server (Claude, danh bạ connector)

Tài liệu gốc: https://claude.com/docs/connectors/building/authentication

## Yêu cầu của Claude (chỗ hay sai)

- Request không có token phải trả **401** kèm `WWW-Authenticate: Bearer resource_metadata="<base>/.well-known/oauth-protected-resource/mcp", scope="..."`. Header trên response 200 bị bỏ qua.
- `/.well-known/oauth-protected-resource[/mcp]`: `resource` phải **bằng đúng** URL MCP người dùng nhập (kể cả path `/mcp`); `authorization_servers[0]` là issuer (Claude chỉ dùng phần tử đầu).
- `/.well-known/oauth-authorization-server`: `authorization_endpoint`, `token_endpoint`, `registration_endpoint`, `code_challenge_methods_supported: ["S256"]`, `token_endpoint_auth_methods_supported: ["none"]`, `client_id_metadata_document_supported: true` (CIMD chỉ được chọn khi có cả `none`), thêm `offline_access` vào `scopes_supported` để có refresh token.
- DCR `POST /register` nhận JSON; `POST /token` nhận **form-urlencoded** (đăng ký thêm parser, không thì 415).
- Redirect: `https://claude.ai/api/mcp/auth_callback`; Claude Code dùng `http://localhost/callback` và `http://127.0.0.1/callback` với cổng đổi theo phiên → so khớp loopback **bỏ qua cổng**, còn lại khớp chính xác.
- Lỗi refresh trả `invalid_grant`. Client public nên **xoay vòng refresh token** (trả refresh token mới, token cũ hết dùng).
- Endpoint discovery / register / token trả lời dưới 10 giây (refresh 30 giây). Gọi chậm (đăng nhập hệ thống gốc) đặt ở bước trang đăng nhập, không đặt ở `/token`.
- Claude gọi từ dải `160.79.104.0/21`: nếu có whitelist IP thì thêm dải này.

## Cách làm không cần DB

- `client_id` của DCR: mã hoá AES-256-GCM `{redirectUris, clientName}` (AAD = mục đích) → không lưu bảng client.
- CIMD: `client_id` là URL https; tải JSON (timeout 5 giây, tối đa 64 KB, không redirect), kiểm `client_id` trong tài liệu bằng URL, chặn IP nội bộ (lookup DNS) để tránh SSRF; cache 10 phút.
- Trang `/authorize`: kiểm `client_id` + `redirect_uri` trước (sai thì hiện trang lỗi, **không redirect**); lỗi khác (thiếu PKCE, sai `response_type`, `resource` lạ) thì redirect về kèm `error`. Đóng gói tham số đã kiểm vào 1 trường ẩn đã mã hoá để bước POST không bị sửa.
- Form đăng nhập POST gọi API đăng nhập / đăng ký của hệ thống gốc; thành công thì cấp code (ngẫu nhiên, lưu băm trong bộ nhớ, 5 phút, dùng 1 lần) rồi 302 về `redirect_uri?code&state&iss`.
- Access token: gói mã hoá chứa token của hệ thống gốc, hạn = min(1 giờ, hạn token gốc). Refresh token: gói mã hoá có `refreshTokenId`, ghi id đã dùng vào bộ nhớ để chặn dùng lại.
- Trang đăng nhập: render phía server, escape HTML, CSP `form-action 'self' <origin redirect>` (Chrome áp form-action cả cho redirect sau POST), `frame-ancestors 'none'`, giới hạn số lần thử theo IP, hiện rõ host sẽ chuyển về (cảnh báo khi là localhost).
- Khoá mã hoá lấy từ biến môi trường riêng; có thể suy ra từ khoá sẵn có bằng HMAC để server thử nghiệm chạy ngay.

## Bẫy

- Lấy base URL từ biến môi trường, **không** từ header Host (bị giả mạo được).
- Kết nối OAuth là danh tính người dùng hệ thống gốc: không cho dùng lẫn dữ liệu / kho tài khoản gắn với apikey của chủ server.
- Khởi động lại server mất code đang chờ và danh sách refresh đã dùng (chấp nhận được với server 1 tiến trình; nhiều tiến trình thì cần kho chung).
- Test: tạo client bằng DCR, đi hết register → authorize → token → refresh bằng `fetch` với `redirect: 'manual'`, hệ thống gốc giả lập bằng `http.createServer`.
