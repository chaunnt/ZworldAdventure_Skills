---
name: cach-lap-trinh-wrapper-airbnb-host-dang-nhap-vps-otp-gmail-gia
description: Quản lý chỗ ở Airbnb của host (danh sách phòng, tóm tắt giá, giảm giá tuần/tháng, giá từng ngày, bật/tắt giá thông minh với giá tối thiểu) qua wrapper connector Dịch vụ công theo luồng viaRemoteVPS - đăng nhập bằng trình duyệt thật trên VPS của agent, đọc OTP email bằng connector Gmail, rồi nhập cookie về server hoặc chạy fetchScript ngay trong trình duyệt. Dùng khi server tự đăng nhập Airbnb bị chặn (DataDome, captcha) hoặc khi sửa module Airbnb.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Airbnb host qua wrapper Dịch vụ công: đăng nhập trình duyệt VPS, OTP qua Gmail, nhập cookie hoặc fetchScript; xem, sửa giá, giá thông minh."
  keywords: "Airbnb, host, listing, giá thông minh, smart pricing, giá tối thiểu, giảm giá tuần, giá theo ngày, viaRemoteVPS, OTP email, Gmail, cookie, fetchScript, DataDome, connector Dịch vụ công"
---

# Airbnb host qua wrapper Dịch vụ công (luồng viaRemoteVPS)

Server không tự đăng nhập Airbnb ổn định (DataDome/Akamai, captcha). Nên chia đôi: **đăng nhập bằng trình duyệt thật** (agent thao tác), **mọi việc sau đó bằng API** (ít token, chính xác).

## Các bước (agent)

1. `search_api("Airbnb")`, rồi `POST /Airbnb/user/getLoginGuidelineViaRemoteVPS` lấy `loginSteps` + `sessionExportOptions`. Làm đúng thứ tự trong đó.
2. Hỏi người dùng đồng ý `consent` → `POST /Airbnb/user/acceptConsent { loginIdentifier, consent: true }`.
3. Trình duyệt: mở `https://www.airbnb.com/hosting/listings`. Đã thấy danh sách phòng = đã đăng nhập (trình duyệt dùng chung có thể còn phiên cũ, kiểm tra đúng tài khoản).
4. Chưa đăng nhập: `/login` → email → chọn nhận mã qua **email** ("Tùy chọn khác" nếu mặc định SMS). **Đọc mã bằng connector Gmail** (`from:airbnb newer_than:15m`, chỉ thư đến sau lúc bấm gửi). Chưa có Gmail → yêu cầu người dùng kết nối; **chỉ khi họ từ chối** mới chờ họ tự nhập mã. Airbnb có thể hỏi xác minh lần 2 → lại chọn email, đọc mã mới. Gặp captcha → dừng, báo người dùng.
5. Lấy phiên, chọn theo khả năng của agent:
   - **A (tốt nhất)**: chạy được script (Playwright/CDP) → `context.cookies("https://www.airbnb.com")` + `navigator.userAgent` → script gọi thẳng `POST /Airbnb/user/importSessionViaRemoteVPS { loginIdentifier, cookies, userAgent, siteOrigin }` → nhận `sessionId`. Cookie không đi qua hội thoại.
   - **B**: chỉ chạy được JS trong trang → `POST /Airbnb/user/buildRequestViaRemoteVPS { operation, ... }` → chạy `fetchScript` trong tab airbnb.com; kết quả đã tóm tắt.
   - **C**: chỉ điều hướng/bấm → đọc: mở `navigateUrl` (GET có `key` trên query, mở thẳng được, đã chạy thử); sửa: `POST /Airbnb/user/getManualStepsViaRemoteVPS { operation, listingId }` rồi làm trên giao diện (hộp thoại Settings không có trong cây accessibility → chụp màn hình).
6. Có `sessionId`: `getHostListingSummary`, `getListingPricingSummary` (đọc gọn), `updateSmartPricing { enabled, minimumPrice, maximumPrice }`, `updateStayDiscount { period, factor }`, `updateDatePrice { startDate, endDate, nightlyPriceAmount }`.

`operation` cho buildRequest/manualSteps: `getHostListings`, `getListingPricingSummary`, `updateSmartPricing`, `updateStayDiscount`, `updateDatePrice`, `createMinimumNightsRule`.

## Ví dụ (dữ liệu giả)

```json
POST /Airbnb/user/importSessionViaRemoteVPS
{ "loginIdentifier": "host@example.com", "cookies": [{ "name": "_aat", "value": "<từ trình duyệt>" }], "userAgent": "Mozilla/5.0 ...", "siteOrigin": "https://www.airbnb.com" }
→ { "data": { "sessionId": "1b2c...", "hostListings": { "listings": [{ "listingId": "1111222233334444", "name": "Phòng mẫu", "status": "LISTED" }] } } }
```

## Bẫy

- `AIRBNB_REMOTE_VPS_DIRECT_REQUEST_BLOCKED`: Airbnb chặn IP server dù cookie đúng → chuyển B/C, không thử lại liên tục.
- Giá theo ngày (`updateDatePrice`) tắt giá thông minh cho các ngày đó. Giá tối thiểu của giá thông minh là giá hiển thị mỗi đêm, chưa trừ phí Airbnb.
- Chưa có request đọc giá từng ngày; đọc trên lịch `/multicalendar/<listingId>` (mở cửa sổ rộng).
- Mọi thay đổi giá/khuyến mãi/lịch: người dùng phải xác nhận listing + giá trị trước. Không đặt phòng, không thanh toán.
- Không ghi cookie/token vào code, repo, memory, báo cáo.

## Sửa module (backend)

`ThirdParty/Airbnb/AirbnbRemoteVPS.js` (dựng request, fetchScript, nhập cookie, tóm tắt), builder `build*Request` trong `AirbnbListings.js`/`AirbnbPricing.js` dùng chung cho cả server và trình duyệt, guideline trong `API/Airbnb/AirbnbConstants.js`. Hàm tóm tắt phải tự chứa (không dùng biến ngoài) vì được nhúng bằng `toString()` vào fetchScript. Phiên lưu thêm `apiOrigin`, `userAgent`. Kiểm thử offline: Vault `api-mcp/kiem_thu_airbnb_remote_vps_gia_lap_khong_goi_that.js`.
