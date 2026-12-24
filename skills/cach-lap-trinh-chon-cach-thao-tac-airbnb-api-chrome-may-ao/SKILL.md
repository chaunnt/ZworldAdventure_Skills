---
name: cach-lap-trinh-chon-cach-thao-tac-airbnb-api-chrome-may-ao
description: Chọn cách thao tác Airbnb host qua connector Dịch vụ công theo thứ tự ưu tiên tiết kiệm token - (1) API + máy ảo/server chỉ để đăng nhập, (3) trình duyệt desktop, (4) máy ảo thao tác tay; tầng (2) Claude in Chrome đang tạm tắt - bằng API getOperationGuidelineViaRemoteVPS, có probeLoginScript kiểm tra đăng nhập và tool CDP cho máy ảo. Dùng khi agent cần xem/sửa listing, giá Airbnb mà chưa biết nên dùng cách nào, hoặc khi sửa phần hướng dẫn này trong backend.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.1.0"
  language: vi
  category: cach-lap-trinh
  level: quy-trinh
  uses: "cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash, cach-lap-trinh-wrapper-airbnb-host-dang-nhap-vps-otp-gmail-gia"
  summary: "[Quy trình] Chọn cách thao tác Airbnb rẻ token nhất: form ủy quyền, API + đăng nhập server/máy ảo, trình duyệt desktop, cuối cùng máy ảo tay (Chrome tạm tắt)."
  keywords: "Airbnb, thứ tự ưu tiên, tiết kiệm token, Claude in Chrome, javascript_tool, fetchScript, probeLoginScript, CDP, máy ảo, VPS, trình duyệt desktop, CredentialVault, consent, getOperationGuidelineViaRemoteVPS"
---

# Chọn cách thao tác Airbnb theo thứ tự ưu tiên

Chức năng cố định (xem listing, giá, giảm giá, giá thông minh...) nên làm bằng **request API đã tóm tắt**, không đọc giao diện. Chỉ còn câu hỏi: request chạy ở đâu. API `POST /Airbnb/user/getOperationGuidelineViaRemoteVPS` trả lời câu đó.

## Quy trình (agent)

0. **Bắt buộc mọi cách**: consent + nhập email qua form chung CredentialVault `moduleName: "Airbnb"` (skill `cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash`). Đã có credentialHash ACTIVE thì dùng lại. Mọi API Airbnb nhận `credentialHash` thay `loginIdentifier`: server tự giải mã email và ghi nhận consent, không hỏi lại người dùng/developer.
1. Kiểm tra công cụ mình có (kể cả công cụ hoãn tải), rồi gọi **một lần**:
   `getOperationGuidelineViaRemoteVPS { capabilities: [...], operation?, ...tham số }`
   - `serverSessionId` (đã có sessionId), `shellWithBrowser` (máy ảo có shell + trình duyệt), `claudeInChrome` (vẫn nhận nhưng đang bỏ qua), `desktopBrowserJs` / `desktopBrowserClick` (trình duyệt trong app desktop), `remoteBrowserClick` (máy ảo chỉ bấm/gõ), `apiTierBlocked` (đã thử tầng 1 và thất bại).
   - Không truyền `capabilities` → nhận cả 3 tầng đang bật (~8 KB). Truyền → chỉ nhận tầng cần dùng.
2. **Tầng 1 luôn thử trước**: có sessionId → gọi thẳng API host. Chưa có → đăng nhập OTP email trên server (`requestEmailOtp { credentialHash }` → đọc mã bằng connector Gmail → `confirmEmailOtp`). Server tự giữ phiên bằng trình duyệt headless, 403 tự chạy lại trong trình duyệt server. Server bị captcha mà có máy ảo: đăng nhập trên máy ảo rồi chạy tool CDP `import-session`.
3. Tầng 1 thất bại → gọi lại với `apiTierBlocked` + khả năng đang có:
   - **Tầng 2 Claude in Chrome: TẠM TẮT** (24/12/2026). Agent không được tự đăng nhập trong Chrome cá nhân của người dùng nên tầng này luôn phải chờ người dùng. Code giữ dạng comment trong backend.
   - **Tầng 3 trình duyệt desktop**: có chạy JS → chạy `probeLoginScript` trong tab airbnb, mỗi thao tác `buildRequestViaRemoteVPS { operation, siteOrigin: <origin probe trả>, ... }` → chạy `fetchScript` → JSON gọn; chỉ bấm → `navigateUrl` (đọc) + `getManualStepsViaRemoteVPS` (sửa).
   - **Tầng 4 máy ảo tay**: đăng nhập theo `getLoginGuidelineViaRemoteVPS { credentialHash }` (trả email để tự nhập), làm theo `getManualStepsViaRemoteVPS`, chỉ chụp màn hình khi cây accessibility thiếu hộp thoại.
4. Thao tác thay đổi (`isWriteOperation=true`): người dùng xác nhận listing + giá trị trước; xong đọc lại `getListingPricingSummary`.

## Ví dụ (dữ liệu giả)

```json
POST /Airbnb/user/getOperationGuidelineViaRemoteVPS
{ "capabilities": ["apiTierBlocked", "desktopBrowserJs"], "operation": "getHostListings", "limit": 5 }
→ { "data": { "requiredFirstStep": [...], "recommendedTier": { "priority": 3, "name": "Trình duyệt trên desktop", ... },
     "fallbackTiers": [{ "priority": 4 }], "probeLoginScript": "(async function () {...})()",
     "operation": { "operation": "getHostListings", "isWriteOperation": false, "fetchScript": "..." } } }
probeLoginScript chạy trong tab → {"onAirbnb":true,"origin":"https://www.airbnb.com.vn","httpStatus":200,"loggedIn":false}
```

## Tool cho máy ảo có shell (tầng 1)

- Vault: `api-mcp/airbnb_xuat_cookie_va_chay_fetchscript_qua_cdp_chrome_goi_api_dvc_khong_in_cookie.js` (Node ≥ 22, không npm install). Không có quyền Vault: `POST /Airbnb/user/getCdpToolScriptViaRemoteVPS {}` trả `fileName`, `sha256`, `content` (kiểm sha256 trước khi chạy).
- Lệnh: `import-session --credential-hash <hash>` (hoặc `--login-identifier <email>`) (lấy cookie qua CDP, gọi importSession, chỉ in sessionId), `probe`, `run --operation <op> [--params JSON] [--yes-write]`. Cần `DVC_BASE_URL`, `DVC_APIKEY`, Chrome mở với `--remote-debugging-port`.

## Bẫy

- Airbnb chuyển người dùng VN từ `www.airbnb.com` sang `www.airbnb.com.vn`: fetchScript dựng cho origin khác tab bị chặn CORS → luôn truyền `siteOrigin` = `origin` mà probe trả. probeLoginScript dùng đường dẫn tương đối nên chạy được cả hai.
- Chưa đăng nhập Airbnb vẫn trả HTTP 200 nhưng `data.viewer.user` rỗng → xét `loggedIn`, không chỉ status.
- Script trong tab luôn là JavaScript; Python/Node chỉ chạy ngoài trình duyệt (tool CDP).
- Khi mở lại tầng Claude in Chrome: mở tab riêng, đóng khi xong; `javascript_tool` bị từ chối nếu tab vừa chuyển trang → `tabs_context_mcp` lấy lại tab rồi chạy lại.
- Không in, gửi, lưu cookie/token. Không đặt phòng, không thanh toán.

## Sửa backend

`API/Airbnb/AirbnbOperationGuideline.js` (các tầng, tầng Chrome comment lại, chọn tầng theo capabilities, probeLoginScript, requiredFirstStep, đọc tool CDP để trả qua API), route trong `API/Airbnb/route/AirbnbRoute.js`, bản sao tool ở `ThirdParty/Airbnb/tools/` (giữ trùng bản Vault), test `ThirdParty/Airbnb/test/AirbnbOperationGuideline.spec.js`.
