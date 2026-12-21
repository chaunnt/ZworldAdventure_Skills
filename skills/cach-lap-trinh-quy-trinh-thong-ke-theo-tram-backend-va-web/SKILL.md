---
name: cach-lap-trinh-quy-trinh-thong-ke-theo-tram-backend-va-web
description: Quy trình làm một tính năng chạy qua 2 repo (backend Node.js + web quản lý React antd) cho người dùng trạm, vd thêm tab thống kê lượt click link chia sẻ trong trang Cài đặt có bộ lọc. Dùng khi task yêu cầu vừa sửa API vừa thêm màn hình/tab/bảng trên web quản lý.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: quy-trinh
  uses: "cach-to-chuc-cong-viec-clone-push-repo-github-nong-an-toan, cach-lap-trinh-them-api-advanceuser-gioi-han-du-lieu-theo-tram"
  summary: "[Quy trình] Tính năng qua 2 repo: xác định repo web, sửa backend + API advanceUser, tách tab con, bảng có lọc, build, mở 2 PR trỏ nhau."
  keywords: "web quản lý, tab cài đặt, bảng thống kê, antd Tabs, Table, bộ lọc, 2 repo, pull request"
---

# Quy trình thêm thống kê theo trạm qua backend và web quản lý

## Thứ tự

1. **Lấy code**: clone nông cả 2 repo (skill `cach-to-chuc-cong-viec-clone-push-repo-github-nong-an-toan`). Xác định repo web bằng cách `grep` tên màn hình (vd "MiniApp") thay vì đoán theo tên repo.
2. **Backend trước** (skill `cach-lap-trinh-them-api-advanceuser-gioi-han-du-lieu-theo-tram`): thêm cột trạm, API advanceUser, kiểm tra bằng script giả lập.
3. **Web**:
   - Service: 1 file `<Module>ServiceAPI.js` trong `src/services`, chỉ gọi API, bỏ giá trị rỗng ở cả object `filter` lồng bên trong (hàm xoá rỗng thường chỉ xử lý cấp 1).
   - Tab con trong trang đã dùng component tab đồng bộ `?tab=` lên URL: dùng `antd Tabs` với state cục bộ cho tab con, nếu không 2 cấp tab sẽ đè query của nhau. Bọc màn cũ thành 1 tab, không sửa nội dung màn cũ.
   - Bảng: `Table` có `pagination.total` lấy từ API; bộ lọc chọn bản ghi cha (Select có tìm kiếm), ô số id (InputNumber trả `null` khi xoá, đổi thành `undefined` trước khi gửi vì Joi `number()` không nhận null), khoảng ngày đổi sang số `YYYYMMDD`.
   - Chữ hiển thị đưa vào file dịch `vi.json`/`en.json`; hàm định dạng ngày giờ đưa vào helper dùng chung.
4. **Kiểm tra web**: `CI=false npm run build`. Nếu thiếu gói kéo theo (vd `react-is`) thì `npm install --no-save` gói đó, không sửa `package.json`.
5. **Giao code**: mỗi repo 1 nhánh mới từ nhánh mặc định, mở PR riêng, mô tả Before/After, ghi rõ PR kia cần merge cùng và việc phải chạy migrate khi deploy.

## Điểm cần hỏi hoặc ghi rõ khi báo cáo

- Field lọc mơ hồ (vd `appUserId` là người tạo link hay người bấm link): chọn nghĩa hợp lý nhất, ghi rõ giả định.
- Dữ liệu cũ thiếu cột trạm sẽ không hiện cho trạm nào sau khi lọc.
