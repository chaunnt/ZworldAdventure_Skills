---
name: cach-kiem-tra-ke-toan-lay-so-lieu-misa-qua-connector-dvc
description: Lấy số liệu MISA Kế toán (doanh thu, chi phí, thu chi tiền, tồn quỹ, công nợ, nợ quá hạn, top khách hàng) qua connector Dịch vụ công, module MISAKETOAN. Gồm đăng nhập 2FA, liệt kê và chọn đúng database (dữ liệu kế toán), gọi dashboard hai lần, đọc kết quả và các bẫy đã gặp như nhầm database hay dashboard không có tham số kỳ. Dùng khi người dùng hỏi "báo cáo doanh thu tháng", "so sánh doanh thu tháng này tháng trước", "số dư tiền mặt", "công nợ phải thu", "nợ quá hạn", "MISA", "misaketoan".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-kiem-tra-ke-toan
  level: don-le
  summary: "[Đơn lẻ] Lấy số MISA qua connector Dịch vụ công: login 2FA, chọn đúng database, gọi dashboard 2 lần, đọc item_code; bẫy nhầm sổ, không có tham số kỳ."
  keywords: "MISA, misaketoan, connector Dịch vụ công, doanh thu tháng, tồn quỹ, công nợ, dashboard kế toán"
---

# Lấy số liệu MISA qua connector Dịch vụ công

## Các API (module MISAKETOAN, trạng thái 29/11/2026)

| API | Việc |
|---|---|
| `POST /MISAKETOAN/user/loginMISAKETOAN` | `{username, password, twoFACode}`. `twoFACode` là **secret key Authenticator**, không phải mã 6 số; server tự sinh OTP. |
| `POST /MISAKETOAN/user/getDatabaseListMISAKETOAN` | `{username}` → danh sách database: `database_id`, `database_name`, `selected`, `last_active`, `created_date`. |
| `POST /MISAKETOAN/user/selectDatabaseMISAKETOAN` | `{username, databaseId}`. Connector **nhớ** database đã chọn qua các phiên. |
| `POST /MISAKETOAN/user/getDashboardMISAKETOAN` | `{username, branchId?, forceReload?}` → tổng quan tài chính. |

Quy trình chung của connector: `search_api` → `get_api_schema` → `call_api`. Body truyền thẳng các trường, không bọc `payload`. Lấy tài khoản từ chỗ người dùng đã cung cấp, không ghi tài khoản vào skill hay báo cáo.

## Các bước

1. Gọi `getDashboard`. Gặp `MISAKETOAN_LOGIN_REQUIRED` thì đăng nhập rồi gọi lại.
2. **Luôn gọi `getDatabaseList` trước khi đọc số.** Xem `selected` đang là sổ nào. Không đúng sổ thì gọi `selectDatabase`.
3. Gọi `getDashboard` với `forceReload: true`. Lần đầu chỉ trả `queue` với `status: 0`. Gọi lại lần nữa: khi `queue.status = 2` thì `result[]` mới có số. Gặp `MISA_INVALID_RESPONSE` thì gọi lại một lần.
4. Đọc `result[]` theo `item_code`:
   - Theo tháng, đuôi `MMYYYY`: `TotalRevenue`, `TotalExpenses`, `TotalReceived(Cash|Bank)`, `TotalSpent(Cash|Bank)`, `CashBalance`, `CashBankBalance`, `TotalReceivableBalance`, `TotalPayableBalance`.
   - Kỳ này so kỳ trước (`current_value` / `prev_value`): `TotalRevenue`, `TotalExpenses`… Đây là so **cùng số ngày**, ví dụ 1–27 tháng này với 1–27 tháng trước; ngày lấy từ `item_data`.
   - Top: `CurrentSaleTop1..3` (mặt hàng), `OverdueReceivableTop1..5` (khách nợ quá hạn), `CurrentReceivableBalanceTop*`, `CapitalOccupationTop*`. Tên nằm trong `item_data`, là một chuỗi JSON.
5. Tổng hợp bằng tool Vault `api-mcp/misa_dashboard_tong_hop_bang_so_lieu_theo_thang_tu_json_connector.py`: lưu response vào file JSON rồi chạy tool để ra bảng tháng kèm cảnh báo. Không tính nhẩm.
6. Xong việc thì `selectDatabase` về **sổ chính** của công ty.

## Bẫy đã gặp

- **Nhầm database.** Một công ty có thể có nhiều sổ: sổ theo năm, sổ "ARCHIEVE/KHONG SU DUNG" là bản sao. Đọc nhầm sổ lưu trữ thì doanh thu ra 0 và số dư đứng yên nhiều tháng. Thấy số đứng yên hoặc toàn 0 thì kiểm tra lại `selected` trước khi kết luận.
- **Dashboard không có tham số kỳ.** Dashboard luôn tính cho tháng hiện tại và trả chuỗi 6 tháng gần nhất. Với sổ của năm cũ, các ô tháng chỉ lặp lại số dư cuối của sổ đó, không lấy được số từng tháng năm cũ. Muốn soát năm cũ thì cần API báo cáo theo kỳ, ví dụ dashboard nhận `month/year` hoặc API bảng cân đối tài khoản. Nếu chưa có thì nói rõ với người dùng, đừng suy diễn.
- **Số âm có nghĩa.** Phải thu âm là khách trả trước hoặc hạch toán sai chiều. Phải trả âm là đã trả trước cho nhà cung cấp. Doanh thu tháng âm là có điều chỉnh hoặc hàng bán bị trả lại. Đều phải báo cho người dùng.
- Mã đối tượng (khách hàng) có thể khác nhau giữa các sổ. Cùng một mã có thể là hai khách khác nhau ở hai sổ. Khi đối chiếu, so theo **tên**, không so theo mã.

## Ví dụ (dữ liệu giả)

`TotalRevenue102026` có `current_value` 85.000.000 là doanh thu tháng 10/2026. `TotalRevenue` có `current_value` 45.000.000 và `prev_value` 71.000.000 nghĩa là ngày 1–27/11 thấp hơn cùng kỳ tháng 10 khoảng 37%.
