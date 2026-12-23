---
name: cach-kiem-tra-ke-toan-lay-so-lieu-misa-bang-credential-hash
description: Lấy số liệu MISA Kế toán (tình hình tài chính, doanh thu, chi phí, tiền, công nợ) qua connector Dịch vụ công, module MISAKETOAN, đăng nhập bằng credentialHash thay cho mật khẩu và 2FA. Gồm kết nối tài khoản qua form chung, liệt kê và chọn đúng database, gọi dashboard theo kỳ, các bẫy đã gặp như nhầm sổ lưu trữ. Bản thay cho cách đăng nhập bằng mật khẩu trong skill cach-kiem-tra-ke-toan-lay-so-lieu-misa-qua-connector-dvc. Dùng khi người dùng hỏi "báo cáo doanh thu tháng", "số dư tiền", "công nợ", "MISA", "misaketoan".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-kiem-tra-ke-toan
  level: don-le
  summary: "[Đơn lẻ] Lấy số MISA qua connector Dịch vụ công bằng credentialHash (bản mới, không mật khẩu): kết nối qua form chung, chọn đúng sổ, dashboard theo kỳ."
  keywords: "MISA, misaketoan, credentialHash, connector Dịch vụ công, doanh thu, tồn quỹ, công nợ, dashboard kế toán"
---

# Lấy số liệu MISA bằng credentialHash

Bản thay cho phần đăng nhập của `cach-kiem-tra-ke-toan-lay-so-lieu-misa-qua-connector-dvc`. Agent không gửi mật khẩu hay mã bí mật 2FA nữa; chỉ gửi `credentialHash`.

## Các API (module MISAKETOAN, trạng thái 23/12/2026)

Mọi API nghiệp vụ nhận **đúng 1** trong 2 trường: `credentialHash` (dùng) hoặc `username` (cách cũ). Gửi cả hai hoặc thiếu cả hai bị lỗi 400.

| API | Việc |
|---|---|
| `POST /MISAKETOAN/user/getDatabaseListMISAKETOAN` | `{credentialHash}` → danh sách database: `database_id`, `database_name`, `selected`, `last_active`, `created_date`, `tax_code`, `tenant_name`. |
| `POST /MISAKETOAN/user/selectDatabaseMISAKETOAN` | `{credentialHash, databaseId}`. Phiên nhớ database đã chọn; phiên mới mà chưa chọn thì dashboard tự lấy database có `created_date` mới nhất. |
| `POST /MISAKETOAN/user/getDashboardMISAKETOAN` | `{credentialHash, period?, fromDate?, toDate?, branchId?, ccyUnit?, forceReload?}` → `data` chứa `das_chartFinancialSituation`. |

`period`: `today`, `yesterday`, `this_month`, `last_month`, `this_quarter`, `last_quarter`, `this_year` (mặc định), `last_year`, `custom`. Với `custom` truyền cả `fromDate` và `toDate` dạng `YYYY-MM-DD` (tính trọn ngày theo giờ Việt Nam). `ccyUnit` mặc định 1000000 (đơn vị triệu đồng).

## Các bước

1. Lấy `credentialHash`: tìm trong ghi chú việc, hoặc `POST /CredentialVault/user/getSavedAccountListCredentialVault` `{moduleName: "MISAKETOAN"}`. Chưa có thì làm theo `cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash`. Người dùng nhập trên form: tên đăng nhập, mật khẩu và **mã bí mật Authenticator** (không phải mã 6 số).
2. **Luôn gọi `getDatabaseList` trước khi đọc số.** Xem `selected` đang là sổ nào. Không đúng sổ thì gọi `selectDatabase`.
3. Gọi `getDashboard` với `period` (hoặc `custom` + `fromDate`/`toDate`) đúng kỳ người dùng hỏi. Gặp `MISA_INVALID_RESPONSE` thì gọi lại một lần.
4. Đọc số trong `data.das_chartFinancialSituation`, ghi rõ kỳ và đơn vị (`ccyUnit`). Không tính nhẩm; dùng script để tổng hợp. Tool Vault cũ `api-mcp/misa_dashboard_tong_hop_bang_so_lieu_theo_thang_tu_json_connector.py` viết cho định dạng `queue`/`result` cũ, kiểm tra lại trước khi dùng.
5. Xong việc thì `selectDatabase` về **sổ chính** của công ty.

## Lỗi và cách xử lý

| Lỗi | Nghĩa | Làm gì |
|---|---|---|
| `MISAKETOAN_LOGIN_REQUIRED` | Chưa có thông tin lưu cho tài khoản (khi gọi bằng `username`). | Kết nối qua form chung, lấy hash. |
| `MISA_CREDENTIAL_HASH_NOT_FOUND` | Hash sai, đã xoá, hoặc của connector khác. | Xem danh sách tài khoản đã lưu hoặc tạo link mới. |
| `MISA_SAVED_CREDENTIAL_REJECTED` | MISA từ chối mật khẩu hoặc 2FA đã lưu; server ngừng tự thử. | Tạo link mới để người dùng nhập lại; hash giữ nguyên. |
| `MISA_CREDENTIAL_VAULT_NOT_CONFIGURED` | Server chưa đặt khoá kho tài khoản. | Báo người quản trị, không thử lại liên tục. |
| `MISA_AUTHENTICATOR_REQUIRED` | Tài khoản đang xác thực 2 bước qua email. | Người dùng vào id.misa.vn đổi sang ứng dụng Authenticator, lưu mã bí mật rồi nhập lại qua form. |

## Bẫy đã gặp

- **Nhầm database.** Một công ty có thể có nhiều sổ: sổ theo năm, sổ "ARCHIEVE/KHONG SU DUNG" là bản sao. Đọc nhầm sổ lưu trữ thì doanh thu ra 0 và số dư đứng yên nhiều tháng. Thấy số đứng yên hoặc toàn 0 thì kiểm tra lại `selected` trước khi kết luận.
- **Phiên mới quên sổ đã chọn.** Khi server tự đăng nhập lại, phiên mới chưa có sổ đã chọn và dashboard tự lấy database mới nhất. Vì vậy luôn kiểm tra `selected` ở bước 2.
- **Số âm có nghĩa.** Phải thu âm là khách trả trước hoặc hạch toán sai chiều. Phải trả âm là đã trả trước cho nhà cung cấp. Doanh thu âm là có điều chỉnh hoặc hàng bán bị trả lại. Đều phải báo cho người dùng.
- Mã đối tượng (khách hàng) có thể khác nhau giữa các sổ. Khi đối chiếu, so theo **tên**, không so theo mã.

## Ví dụ (dữ liệu giả)

`getDashboardMISAKETOAN` `{ "credentialHash": "a1b2…", "period": "custom", "fromDate": "2026-11-01", "toDate": "2026-11-30" }` → số tài chính tháng 11/2026 của sổ đang chọn, đơn vị triệu đồng.
