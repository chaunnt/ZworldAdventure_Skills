---
name: cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash
description: Luồng chuẩn để agent xin, lưu và dùng tài khoản của người dùng cho các module của connector Dịch vụ công (MISA, VMG, BHXH...) mà không bao giờ cầm mật khẩu. Agent tạo link form đăng nhập chung dùng 1 lần, người dùng tự nhập và đồng ý uỷ quyền, server lưu mã hoá rồi trả credentialHash; agent gọi API nghiệp vụ bằng credentialHash thay cho tài khoản. Dùng khi API trả lỗi "LOGIN_REQUIRED", "SAVED_CREDENTIAL_REJECTED", "CREDENTIAL_HASH_NOT_FOUND", khi cần kết nối tài khoản một dịch vụ, hoặc khi người dùng định gửi mật khẩu trong chat.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-to-chuc-cong-viec
  level: don-le
  summary: "[Đơn lẻ] Kết nối tài khoản qua connector Dịch vụ công: tạo link form chung, người dùng tự nhập, lấy credentialHash, gọi API bằng hash; không hỏi mật khẩu."
  keywords: "credentialHash, CredentialVault, form đăng nhập chung, kết nối tài khoản, consent, LOGIN_REQUIRED, connector Dịch vụ công"
---

# Kết nối tài khoản dịch vụ qua credentialHash

Mục tiêu: agent dùng được tài khoản của người dùng (MISA, VMG, BHXH...) mà **không bao giờ thấy hay giữ mật khẩu, mã 2FA**. Người dùng nhập một lần trên form của server; agent chỉ giữ `credentialHash`.

## Các API (module CredentialVault, trạng thái 23/12/2026)

Gọi qua connector Dịch vụ công: `search_api` → `get_api_schema` → `call_api`. Server tự gắn apikey của connector.

| API | Việc |
|---|---|
| `POST /CredentialVault/user/getModuleListCredentialVault` | `{}` → các module hỗ trợ và các ô người dùng sẽ nhập. |
| `POST /CredentialVault/user/createLoginLinkCredentialVault` | `{moduleName, username?}` → `loginUrl` (link dùng 1 lần, hết hạn 30 phút) và `linkId`. Truyền `username` thì form khoá sẵn ô đó. |
| `POST /CredentialVault/user/getLoginLinkResultCredentialVault` | `{linkId}` → `linkStatus` `PENDING` / `COMPLETED` (kèm `credentialHash`) / `EXPIRED`. |
| `POST /CredentialVault/user/getSavedAccountListCredentialVault` | `{moduleName?}` → `credentialHash`, `moduleName`, `username`, `accountStatus` (`ACTIVE`/`REJECTED`). Không trả mật khẩu. |
| `POST /CredentialVault/user/deleteSavedAccountCredentialVault` | `{credentialHash}`. **Hỏi người dùng trước khi gọi.** |

## Các bước

1. Gọi API nghiệp vụ của module. Nếu đã có `credentialHash` của tài khoản đó (trong ghi chú task, hoặc tìm bằng `getSavedAccountListCredentialVault`) thì truyền `credentialHash` thay cho username.
2. Gặp lỗi đăng nhập (`<MODULE>_LOGIN_REQUIRED`, `..._SAVED_CREDENTIAL_REJECTED`, `..._CREDENTIAL_HASH_NOT_FOUND`) → gọi `createLoginLinkCredentialVault` với `moduleName` (và `username` nếu biết).
3. Gửi `loginUrl` cho người dùng, nói rõ: mở link, nhập tài khoản, đọc và đồng ý nội dung uỷ quyền, bấm lưu, rồi báo lại. **Không hỏi mật khẩu hay mã bí mật trong chat.** Người dùng tự gửi mật khẩu vào chat thì nhắc họ dùng link và không dùng thông tin đó.
4. Người dùng báo xong → gọi `getLoginLinkResultCredentialVault` với `linkId`.
   - `COMPLETED`: lấy `credentialHash`.
   - `PENDING`: người dùng chưa lưu. Hỏi lại người dùng, **không gọi lặp liên tục**.
   - `EXPIRED`: tạo link mới.
5. Gọi lại API nghiệp vụ với `credentialHash`. Server tự đăng nhập, phiên hết hạn thì tự đăng nhập lại.
6. Ghi `credentialHash` vào ghi chú của việc để lần sau dùng lại. Hash không phải mật khẩu, nhưng vẫn không đưa vào skill hay repo public.

## Đặc điểm cần biết

- **Hash ổn định:** cùng connector (apikey), cùng module, cùng username thì hash giữ nguyên khi người dùng nhập lại. Không phải đổi hash đã lưu sau khi người dùng đổi mật khẩu.
- **Hash gắn với connector:** hash tạo qua apikey này không dùng được với apikey khác (API trả không tìm thấy).
- **REJECTED:** nền tảng từ chối thông tin đã lưu (đổi mật khẩu, đổi 2FA). Server ngừng tự thử để tránh khoá tài khoản. Cách sửa: tạo link mới để người dùng nhập lại; hash giữ nguyên.
- **NOT_CONFIGURED:** `CREDENTIAL_VAULT_NOT_CONFIGURED` hoặc `<MODULE>_CREDENTIAL_VAULT_NOT_CONFIGURED` nghĩa là server chưa đặt biến `CREDENTIAL_VAULT_SECRET_KEY`. Báo người quản trị, không thử lại liên tục.
- Mỗi link chỉ dùng được 1 lần. Người dùng mở lại link đã dùng sẽ thấy báo hết hạn.
- API login trực tiếp cũ của từng module (gửi password trong body) vẫn còn để tương thích, nhưng **không dùng**: agent không được nhập mật khẩu thay người dùng.

## Module đã chuyển sang luồng này

- `MISAKETOAN` (23/12/2026): các API `getDatabaseList`, `selectDatabase`, `getDashboard` nhận `credentialHash`. Xem `cach-kiem-tra-ke-toan-lay-so-lieu-misa-bang-credential-hash`.
- Module khác (VMG, BHXH...) chưa chuyển: gọi `getModuleListCredentialVault` để xem danh sách hiện tại.

## Cho người lập trình thêm module mới

Trong repo backend connector, đọc `API/CredentialVault/README.md` (mục "Thêm module mới vào form chung") và skill `thirdparty-login-wrapper-module` trong `.copilot/skills/` của repo đó. Tóm tắt: khai báo `<MODULE>_CREDENTIAL_FORM_CONFIG` (danh sách ô nhập), thêm vào `CREDENTIAL_VAULT_MODULE_FORMS`, API nghiệp vụ nhận `credentialHash` (Joi `xor` với username cũ), đổi hash bằng `resolveCredentialHash`, nền tảng từ chối thì `markSavedCredentialRejected`.

## Ví dụ (dữ liệu giả)

1. `createLoginLinkCredentialVault` `{ "moduleName": "MISAKETOAN" }` → `linkId: "3f9a…"`, `loginUrl: "https://dvc.example.com/public/CredentialVault/loginCredentialVaultViaForm.html#token=…"`.
2. Người dùng lưu xong. `getLoginLinkResultCredentialVault` `{ "linkId": "3f9a…" }` → `linkStatus: "COMPLETED"`, `credentialHash: "a1b2…"` (64 ký tự hex).
3. `getDashboardMISAKETOAN` `{ "credentialHash": "a1b2…", "period": "this_month" }`.
