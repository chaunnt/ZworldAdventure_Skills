---
name: cach-lap-trinh-airbnb-server-giu-phien-trinh-duyet-form-uy-quyen
description: Wrapper Airbnb host trên server Node có Puppeteer - request host bị DataDome chặn 403 thì server tự chạy lại bằng fetch() trong trình duyệt headless giữ phiên (agent chỉ gọi 1 API); form ủy quyền CredentialVault chỉ lưu email, mọi API nhận credentialHash, server tự giải mã email. Dùng khi sửa module Airbnb hoặc làm wrapper tương tự cho site có chống bot.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Airbnb: server chạy request trong trình duyệt headless khi bị 403, form ủy quyền chỉ lưu email, API nhận credentialHash."
  keywords: "Airbnb, Puppeteer, headless, DataDome, 403, fetch trong trình duyệt, giữ phiên, CredentialVault, credentialHash, consent, form ủy quyền, captcha, connector Dịch vụ công"
---

# Airbnb: server tự giữ phiên bằng trình duyệt headless + form ủy quyền

Dùng khi viết/sửa wrapper Airbnb host (đổi giá, giảm giá, giá thông minh) trong connector kiểu "Dịch vụ công".
Ví dụ dưới đây dùng dữ liệu giả (chu-nha@example.com).

## 1. Vì sao cần trình duyệt trên server
- Gọi thẳng `/api/v3/<Op>/<sha256>` bằng axios thường bị DataDome/Akamai trả 403 dù cookie đúng (thiếu fingerprint).
- Cách rẻ token: giữ 1 Chrome headless (Puppeteer, `--no-sandbox` trong Docker root, `PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium`),
  mỗi phiên 1 BrowserContext; nạp cookie phiên → `goto(origin + '/hosting')` để Airbnb cấp cookie chống bot → chạy
  `page.evaluate(fetch(path, {credentials:'include'}))`. Agent chỉ gọi 1 API, không thao tác giao diện.
- Trong `requestAirbnbApi`: 403 khi gọi thẳng → chạy lại trong trình duyệt; thành công thì đánh dấu `session.transport = 'serverBrowser'`
  (lưu cùng phiên) để lần sau đi thẳng trình duyệt. Có env tắt (`AIRBNB_SERVER_BROWSER_DISABLED=true`).
- Giữ trang ấm theo hash(apikey+email+sessionId), tối đa 5 trang, đóng sau 10 phút rảnh; Chrome dùng chung chỉ đóng khi bộ đếm
  của mọi nơi dùng (trang đăng nhập + trang request) bằng 0. Hàng đợi theo trang để request cùng phiên chạy tuần tự.
- Chép cookie 2 chiều: tough-cookie `hostOnly` → puppeteer `url`, không hostOnly → `domain` có dấu chấm; `expires` ISO → giây.
- Header fetch: bỏ `origin`, `cookie`, `user-agent` (trình duyệt tự gắn / cấm đặt).
- Trang bị chuyển về `/login` → LOGIN_REQUIRED; URL captcha-delivery/airlock/arkoselabs → SECURITY_CHECK_REQUIRED.

## 2. Đăng nhập server có thể bị captcha
- Đăng nhập email OTP bằng trình duyệt headless trên IP server/proxy có thể bị Airbnb bắt captcha ngay bước nhập email.
- Gặp captcha: DỪNG, không đổi proxy để lách. Chuyển sang đăng nhập trên trình duyệt của agent (máy ảo) rồi nhập cookie về server
  (importSession) — server vẫn chạy request trong trình duyệt của nó.
- Agent không tự đăng nhập trong Chrome cá nhân của người dùng; tầng "Claude in Chrome" để tắt cho tới khi cần.

## 3. Form ủy quyền (bắt buộc với mọi cách)
- Khai báo `<MODULE>_CREDENTIAL_FORM_CONFIG` (Airbnb chỉ cần field `email`, không lưu mật khẩu vì đăng nhập bằng OTP email),
  đăng ký vào danh sách form của CredentialVault.
- Route: `loginIdentifier` XOR `credentialHash` (`Joi.object({...}).xor(...)`, `.keys()` giữ nguyên xor khi mở rộng payload).
- Manager: bọc mọi handler bằng hàm giải mã `credentialHash` → `req.body.loginIdentifier`, ghi nhận consent của module
  (người dùng đã đồng ý trên form), map lỗi vault (ACCOUNT_NOT_FOUND → 404, CREDENTIAL_REJECTED → 401) kèm agentGuideline.
- API hướng dẫn đăng nhập nhận `credentialHash` và trả `loginIdentifier` để agent tự nhập email, không hỏi lại người dùng.

## 4. Kiểm thử không gọi Airbnb thật
- Tool Vault `api-mcp/kiem_thu_airbnb_chay_request_trong_trinh_duyet_server_gia_lap_khong_goi_that.js`: stub axios 403 + trình duyệt giả.
- Tool Vault `api-mcp/kiem_thu_airbnb_credential_hash_form_uy_quyen_gia_lap.js`: cần joi@17 (npm i ở thư mục tạm, NODE_PATH).
- Thử thật an toàn: chỉ gọi API đọc; credentialHash sai → mã lỗi + guideline; credentialHash đúng + sessionId giả → LOGIN_REQUIRED.
