---
name: cach-lap-trinh-wrapper-caprover-danh-sach-app-domain-repo-nhanh
description: Lấy danh sách app trên server CapRover (tên app, domain mặc định và custom domain, repo git và nhánh deploy) qua wrapper API của connector Dịch vụ công bằng credentialHash, và cách module CapRover trong backend connector gọi API CapRover v2. Dùng khi cần liệt kê app CapRover, tra app nào deploy từ repo/nhánh nào, hoặc khi sửa module CapRover của connector.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Liệt kê app CapRover (tên, domain, repo, nhánh) qua wrapper Dịch vụ công bằng credentialHash; API v2 login + appDefinitions, bỏ secret."
  keywords: "CapRover, captain, appDefinitions, x-captain-auth, repoInfo, domain, nhánh deploy, wrapper API, credentialHash, connector Dịch vụ công"
---

# Lấy danh sách app CapRover qua wrapper Dịch vụ công

Nguyên tắc: mọi dữ liệu CapRover lấy qua **API** và đóng thành wrapper API trong connector Dịch vụ công, không cào giao diện. Giao diện CapRover ẩn giá trị ô Repository/Branch (và tab Deployment có cả mật khẩu, SSH key), nên đọc UI vừa chậm vừa dễ lộ secret.

## Dùng qua connector (agent)

1. `search_api("CapRover")` → `get_api_schema("POST", "/CapRover/listApps")`.
2. Đã có `credentialHash` (ghi chú việc, hoặc `POST /CredentialVault/user/getSavedAccountListCredentialVault` với `moduleName="CapRover"`) → gọi `POST /CapRover/listApps` `{ "credentialHash": "<hash>" }`.
3. Chưa có → làm theo skill `cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash` với `moduleName="CapRover"`. Form hỏi 2 ô: địa chỉ trang quản trị Captain (có hoặc không `https://`) và mật khẩu. **Không hỏi mật khẩu trong chat.**
4. Kết quả: `{ data, total, rootDomain }`. Mỗi app: `appName`, `domains[]` (`domain`, `isDefaultSubDomain`, `hasSsl`), `sourceRepository`, `sourceBranch` (`null` nếu app không deploy từ git), `instanceCount`, `notExposeAsWebApp`...
5. Lỗi: `CAPROVER_SAVED_CREDENTIAL_REJECTED` (sai/đổi mật khẩu, tài khoản bật OTP) → người dùng nhập lại qua link mới; `CAPROVER_CREDENTIAL_HASH_NOT_FOUND` → tìm lại hash hoặc nhập mới. Làm theo `agentGuideline`.

Tài khoản CapRover bật OTP chưa dùng được luồng lưu sẵn (mã OTP đổi liên tục).

## API CapRover v2 mà wrapper gọi (cho người lập trình)

| Bước | Request | Ghi chú |
|---|---|---|
| Đăng nhập | `POST <captain>/api/v2/login` body `{ "password": "..." }`, header `x-namespace: captain` | Trả `data.token`. `status` 100 = OK; 1105/1106/1109 = phiên/mật khẩu lỗi; 1108 sai mật khẩu; 1114 cần `otpToken`. |
| Danh sách app | `GET <captain>/api/v2/user/apps/appDefinitions`, header `x-captain-auth: <token>`, `x-namespace: captain` | Trả `data.appDefinitions[]`, `data.rootDomain`. |

Trường cần lấy trong mỗi `appDefinition`:

- Domain mặc định: `<appName>.<rootDomain>` khi `notExposeAsWebApp` khác `true`; SSL theo `hasDefaultSubDomainSsl`.
- Custom domain: `customDomain[].publicDomain`, `hasSsl`.
- Repo và nhánh: `appPushWebhook.repoInfo.repo`, `.branch`. **Bỏ** `user`, `password`, `sshKey`, `pushWebhookToken` và phần `user:pass@` trong URL repo.
- Không trả `envVars`, `volumes` (có thể chứa secret).

Bẫy:

- Server nhiều app (vài chục app kèm lịch sử version) có response vài MB: đặt giới hạn response đủ lớn (module đang để 20MB).
- Token CapRover hết hạn: wrapper tự đăng nhập lại bằng mật khẩu đã lưu trong kho tài khoản rồi gọi lại 1 lần; nếu CapRover từ chối thì đánh dấu REJECTED, không thử tiếp.

## Vị trí code trong backend connector

`API/CapRover/` (route, manager, `CapRoverFunctions.js` xử lý credentialHash, `CapRoverConstants.js` khai báo `CAPROVER_CREDENTIAL_FORM_CONFIG`) và `ThirdParty/CapRover/CapRoverAPI.js` (gọi CapRover, lọc trường). Thêm API CapRover mới thì theo cùng mẫu: route nhận `credentialHash`, Functions đổi hash → Captain URL + mật khẩu, ThirdParty chỉ trả trường an toàn.

## Ví dụ (dữ liệu giả)

```json
{ "data": [ { "appName": "shop-web", "sourceRepository": "github.com/example/shop-web", "sourceBranch": "main",
  "domains": [ { "domain": "shop-web.apps.example.com", "isDefaultSubDomain": true, "hasSsl": true },
               { "domain": "shop.example.com", "isDefaultSubDomain": false, "hasSsl": true } ] } ],
  "total": 1, "rootDomain": "apps.example.com" }
```
