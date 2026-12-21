---
name: cach-lap-trinh-them-che-do-demo-mode-web-react-model-du-lieu-mau
description: Thêm chế độ demo (isDemoMode) cho web React gọi API backend qua lớp services, để web chạy bằng dữ liệu mẫu mà không gọi API. Mỗi API có 1 model dữ liệu riêng (demoDataItem, demoDataList) chỉ gồm field frontend dùng, gộp với CommonApiResponseModel cho phần vỏ statusCode/error/message/data. Dùng khi được yêu cầu "làm demo mode", "isDemoMode", "dữ liệu mẫu thay cho API", "giả lập response backend".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Thêm isDemoMode cho web React: model dữ liệu mẫu theo field frontend dùng, CommonApiResponseModel làm vỏ response, service trả bản gộp thay vì gọi API."
  keywords: "isDemoMode, demo mode, dữ liệu mẫu, mock API, model, demoDataItem, demoDataList, CommonApiResponseModel, React, services"
---

# Thêm chế độ demo (isDemoMode) cho web React

## Kết quả cần có

- Cờ bật/tắt: biến môi trường `REACT_APP_IS_DEMO_MODE=true|false` (mặc định false), đọc ở `src/constants/demoMode.js` (export `isDemoMode` và hàm `waitDemoResponse` giả lập độ trễ ~300ms để màn hình vẫn hiện loading).
- `src/models/CommonApiResponseModel.js`: vỏ chung `{ statusCode, error, message, data }` với `demoDataItem(data)`, `demoDataList(list, total)` (data dạng `{ data: [...], total }` theo backend), `demoError(error, statusCode)`.
- `src/models/<TênDữLiệu>Model.js` cho từng API: `demoDataItem(overrides)` và `demoDataList(count)`, chỉ phần `data`.
- Service: kiểm tra `isDemoMode` trước khi gọi request, trả bản gộp 2 model.
- `src/models/README.md`: đoạn quy chuẩn ngắn cho người làm tiếp.

## Cách xác định field cho model

1. Đọc service gọi API, xem nó lấy gì từ response (`statusCode`, `data`, `error`...).
2. Lần theo nơi dữ liệu được dùng tiếp: trang gọi service, redux (vd. `state.member` sau login), localStorage (vd. key `data`), lớp request (gắn token, refresh token).
3. Quét field được đọc bằng script đơn giản: tìm biến gán từ `useSelector(state => state.<slice>)` rồi gom `bien.field` và destructure `{ a, b } = bien`. Kiểm tra lại bằng tay các file đọc localStorage.
4. Field backend trả mà frontend không đọc thì bỏ. Field do frontend tự thêm (vd. `isUserLoggedIn`, `firebaseToken`) không đưa vào model.
5. Đọc backend (route/manager) để giá trị mẫu đúng kiểu và đúng dạng (vd. login có 2FA chỉ trả `appUserId`, `twoFAEnable`).
6. Ghi chú đầu file model: tên API, từng field dùng ở đâu. Dữ liệu mẫu là dữ liệu giả.

## Sửa service

```js
const handleResult = (result = {}) => { /* đoạn xử lý cũ, tách ra để dùng chung */ };

static async Signin(data = {}) {
  if (isDemoMode) {
    const demoResponse = CommonApiResponseModel.demoDataItem(
      AppUserLoginModel.demoDataItem(data.username ? { username: data.username } : {}),
    );
    return waitDemoResponse(handleResult(demoResponse));
  }
  // gọi API như cũ, rồi handleResult(result)
}
```

- Tách đoạn xử lý kết quả ra hàm chung để demo và API thật đi cùng một đường, tránh lệch dữ liệu.
- Bẫy: `demoDataItem({ username: undefined })` sẽ ghi đè thành undefined. Chỉ truyền override khi có giá trị.
- Không import file constant có import ngược `App` (vòng lặp import); ghi giá trị mẫu trực tiếp.

## Lớp request khi demo

Khi mới làm demo cho vài API, các API khác vẫn gọi backend thật với token giả và sẽ lỗi 401/403/505. Nếu lớp request tự đăng xuất khi lỗi xác thực, người dùng demo bị đá ra ngay sau login. Khi `isDemoMode`:
- không chạy kiểm tra lại người dùng/token lúc khởi động,
- không gửi cảnh báo lỗi (Telegram, Sentry...) để khỏi báo động giả,
- trả lỗi về cho màn hình thay vì xoá localStorage và chuyển trang.

## Kiểm tra không cần cài package

- `node --check` từng file sau khi copy sang đuôi `.mjs` (file không có JSX).
- Chạy thử model bằng 1 file `.mjs` nhỏ import 2 model và in JSON gộp.
- Chạy prettier theo `.prettierrc` của repo nếu có sẵn.
