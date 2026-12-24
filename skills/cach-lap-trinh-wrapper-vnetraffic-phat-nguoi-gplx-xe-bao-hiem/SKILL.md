---
name: cach-lap-trinh-wrapper-vnetraffic-phat-nguoi-gplx-xe-bao-hiem
description: Tra phạt nguội, lịch sử vi phạm, biên bản, bằng lái (GPLX), danh sách xe, đăng kiểm và bảo hiểm của tài khoản VNeTraffic (eTraffic, Cục CSGT) qua wrapper API của connector Dịch vụ công bằng credentialHash; và cách module VNeTraffic trong backend giả lập app Android bằng HTTP request (Firebase, GMS checkin protobuf tự mã hoá, body đăng nhập AES/RSA). Dùng khi cần kết nối tài khoản eTraffic bằng CCCD + mật khẩu, tra thông tin giao thông của chủ tài khoản, hoặc khi sửa module VNeTraffic.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] VNeTraffic qua wrapper Dịch vụ công: CCCD + mật khẩu (+ passcode) bằng credentialHash; phạt nguội, vi phạm, GPLX, xe, đăng kiểm, bảo hiểm; HTTP thẳng."
  keywords: "VNeTraffic, eTraffic, phạt nguội, GPLX, bằng lái, đăng kiểm, bảo hiểm xe, CCCD, passcode, credentialHash, connector Dịch vụ công, Firebase, GMS checkin, protobuf"
---

# Tra thông tin giao thông qua tài khoản VNeTraffic (wrapper Dịch vụ công)

Chỉ hỗ trợ tài khoản VNeTraffic đăng nhập bằng **số CCCD (username) + mật khẩu**. Không dùng luồng OTP, không dùng mật khẩu mặc định, không gọi quên mật khẩu.

## Dùng qua connector (agent)

1. `search_api("VNeTraffic")` → `get_api_schema` từng API.
2. Đã có `credentialHash` (ghi chú việc, hoặc `POST /CredentialVault/user/getSavedAccountListCredentialVault` với `moduleName="VNeTraffic"`) thì dùng luôn. Chưa có thì làm theo skill `cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash` với `moduleName="VNeTraffic"`. Form có 3 ô: số CCCD (12 số), mật khẩu, passcode 6 số (tuỳ chọn). **Không hỏi mật khẩu, passcode trong chat.**
3. Gọi `POST /VNeTraffic/user/checkConnectionVNeTraffic` để kiểm tra: `connected`, `citizenName`, `hasSavedPasscode`.
4. Các API (POST, body `{ credentialHash, ... }`):

| API | Tham số thêm | Passcode |
|---|---|---|
| `lookupDeferredFinesVNeTraffic` (phạt nguội) | `licensePlate`, `vehicleType` = `oto`/`xemay`/`xedien` | không |
| `getViolationHistoryVNeTraffic` | tuỳ chọn `licensePlate`, `fromDate`, `toDate` (mặc định 1 năm) | không |
| `getViolationHistoryDetailVNeTraffic` | `violationHistoryId` | không |
| `getViolationRecordsVNeTraffic` | `recordType` = `thongBaoViPham`/`bienBanViPham`/`quyetDinhXuPhat`/`phatKhongLapBienBan`/`ketQuaXuLyTaiNan` | không |
| `getDriverLicenseVNeTraffic` (bằng lái) | – | **có** |
| `getVehicleListVNeTraffic` (xe đứng tên, có `frameNumber`) | – | **có** |
| `getVehicleInspectionVNeTraffic` (đăng kiểm) | `frameNumber` | không |
| `getVehicleInsuranceVNeTraffic` (bảo hiểm) | `frameNumber` | không |

Đăng kiểm / bảo hiểm cần số khung: lấy từ `getVehicleListVNeTraffic` trước (API này cần passcode).

5. Lỗi, làm theo `agentGuideline`:
   - `VNETRAFFIC_SAVED_CREDENTIAL_REJECTED`: sai mật khẩu, CCCD chưa đăng ký VNeTraffic, hoặc sai passcode. Server ngừng tự thử (passcode sai 5 lần VNeTraffic khoá 24 giờ). Người dùng nhập lại qua link mới; cùng CCCD thì hash giữ nguyên.
   - `VNETRAFFIC_PASSCODE_REQUIRED`: tài khoản đã lưu chưa có passcode → nhập lại form kèm passcode.
   - `VNETRAFFIC_PASSCODE_NOT_INITIALIZED`: tài khoản chưa tạo passcode → người dùng tự tạo trong app VNeTraffic. Wrapper không tự tạo (đổi cài đặt bảo mật tài khoản).
   - `VNETRAFFIC_DAILY_LIMIT_REACHED`: hết lượt tra trong ngày (phạt nguội bị giới hạn chặt) → không thử lại, hẹn ngày mai. Chỉ tra phạt nguội khi người dùng yêu cầu.

## VNeTraffic gọi thế nào (cho người lập trình)

Base `https://citizen-api.vnetraffic.gov.vn/api/citizen/v2`. App không có web; wrapper giả lập app Android bằng request:

1. Firebase Installations `POST firebaseinstallations.googleapis.com/v1/projects/<id>/installations` (body gzip) → `fid`, token. Lần sau dùng `authTokens:generate` với refresh token.
2. GMS checkin `POST android.clients.google.com/checkin` (protobuf `CheckinRequest` của microG) → `androidId`, `securityToken`. Tự mã hoá protobuf (varint, fixed64, string, message lồng) thay cho thư viện `protobufjs`.
3. FCM `POST android.clients.google.com/c2dm/register3` (form, header `AidLogin androidId:securityToken`) → `fcmToken`. androidId mới hay bị từ chối vài lần đầu: thử lại 5 lần cách 3 giây.
4. Remote Config `POST firebaseremoteconfig.googleapis.com/.../namespaces/firebase:fetch` → `VNeTRAFFIC_public_key` (RSA).
5. `POST auth/logins`: body `{ payload: base64(AES-256-ECB(json)) }`, khoá AES (base64) bọc RSA-PKCS1 trong header `client-secret`; json gồm `citizenIdentify`, `password`, `fcmToken`, `latitude`, `longitude`.
6. Header mọi request: `Platform: ANDROID`, `Device-Id`, `Ver`, `VerCode`, `Device-Info`, `Demo-Header` (md5 chuỗi dựng từ SHA-1 chữ ký app), `X-PASSCODE-TOKEN`, `Authorization: Bearer`.
7. `POST auth/refresh-token` khi accessToken hết hạn; `POST citizen/me/passcode/checks/new` (body mã hoá `{passcode}`) → `passcodeToken`.

Mã lỗi VNeTraffic: `CIT_008` sai mật khẩu, `CIT_009` CCCD chưa đăng ký, `CIT_029` hết lượt phạt nguội, `CIT_034` hết lượt yêu cầu, `CIT_072` chưa tạo passcode, `CIT_074` sai passcode, `CIT_078` API cần passcode.

Bẫy:

- OTP khi đăng nhập bằng mật khẩu **không** do VNeTraffic bắt; microservice AgentETraffic cũ tự thêm để xác nhận chủ tài khoản. Wrapper Dịch vụ công không gửi OTP.
- Giữ cố định 1 hồ sơ thiết bị cho mỗi tài khoản (lưu trong file phiên); đổi thiết bị liên tục dễ bị nghi ngờ. Hết hạn token chỉ xoá token, không xoá hồ sơ thiết bị.
- Biển số gửi dạng liền, in hoa (`30A12345`); wrapper tự bỏ dấu `-`, `.`, khoảng trắng.
- Máy chạy thử có proxy chặn `android.clients.google.com` thì không chạy được bước 2-3; kiểm tra thật trên server đã deploy.

## Vị trí code trong backend connector

`ThirdParty/VNeTraffic/` (`VNeTrafficCheckinProtobuf.js`, `VNeTrafficAndroidBootstrap.js`, `VNeTrafficAPI.js`, danh sách thiết bị và cấu hình Firebase lấy từ repo client eTraffic cũ) và `API/VNeTraffic/` (route, manager, `VNeTrafficFunctions.js` đổi credentialHash → CCCD + mật khẩu + passcode, tự đăng nhập lại khi 401, tự lấy passcodeToken khi gặp `CIT_078`). Test: `API/VNeTraffic/test/VNeTrafficFunctions.spec.js` (fetch giả). Máy chưa cài package thì chạy bằng tool Vault `api-mcp/chay_file_test_mocha_khong_cai_mocha_kem_stub_package_require_cache.js` với `--stub-package moment --stub-file API/CredentialVault/CredentialVaultFunctions.js`.

## Ví dụ (dữ liệu giả)

```json
POST /VNeTraffic/user/lookupDeferredFinesVNeTraffic
{ "credentialHash": "<64 ký tự hex>", "licensePlate": "30A-123.45", "vehicleType": "oto" }
→ { "data": { "...": "dữ liệu gốc của VNeTraffic" }, "meta": null, "message": null }
```
