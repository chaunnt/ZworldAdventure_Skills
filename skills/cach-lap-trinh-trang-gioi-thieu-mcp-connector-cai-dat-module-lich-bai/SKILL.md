---
name: cach-lap-trinh-trang-gioi-thieu-mcp-connector-cai-dat-module-lich-bai
description: Làm một trang giới thiệu connector MCP trên website công ty kiểu trang MCP của các cổng thanh toán (hướng dẫn cài đặt từng bước cho Claude, ChatGPT, Claude Code; nút mở cài đặt; danh sách module và tính năng; bảo mật; điều khoản), dựng từ một file JSON vừa là danh mục vừa là lịch viết bài theo tính năng, kèm khối tin mới nhất tự cập nhật ở trang chủ. Dùng khi cần trang landing cho MCP server, hoặc lên lịch viết bài cho từng tính năng của connector.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Trang landing connector MCP: cài 3 bước, CTA mở Connectors, module/tính năng từ JSON kiêm lịch bài, bảo mật, điều khoản; tin mới nhất trang chủ theo trường date."
  keywords: "MCP, connector, landing page, hướng dẫn cài đặt, Claude custom connector, ChatGPT tiện ích MCP, Claude Code mcp add, lịch viết bài, tin tức mới nhất, website tĩnh, build.py"
---

# Trang giới thiệu connector MCP: cài đặt, module, lịch bài

## Khi nào dùng
Website công ty cần một trang cho connector MCP (giống trang MCP của các cổng thanh toán), có hướng dẫn cài, danh sách module và lịch viết bài cho từng tính năng.

## Lấy dữ liệu thật trước
1. Gọi `list_modules` của connector, rồi `search_api("<Module>")` cho từng module. Chỉ đọc, không gọi đăng nhập, gửi, xoá.
2. Gom thành tính năng người dùng hiểu (bỏ consent, login cũ); đánh dấu tính năng có thao tác ghi (gửi, đăng, sửa, xoá) là "hỏi trước".
3. Đọc README backend để biết cách client kết nối: đường dẫn `/mcp`, khoá qua header `apikey` hoặc tham số `?apikey=` (custom connector của Claude web không đặt được header).

## File JSON kiêm danh mục và lịch bài
```json
{"nhom": {"doanh-nghiep": "Kế toán, văn phòng"},
 "modules": [{"ma": "ModuleA", "ten": "Tên hiển thị", "nhom": "doanh-nghiep", "nen_tang": "Hệ thống X",
   "mo_ta": "…", "tinh_nang": [
     {"ten": "Tra cứu …", "mo_ta": "…", "loai": "doc", "bai": "du-an/bai-da-dang.html"},
     {"ten": "Gửi …", "mo_ta": "…", "loai": "ghi", "bai_du_kien": "du-an/slug-it-nhat-5-tu.html", "ngay_du_kien": "2027-01-05"}]}]}
```
- Trang đọc file này: tính năng có `bai` thì hiện link, có `ngay_du_kien` thì ghi "Bài viết dự kiến dd/mm/yyyy".
- Đăng xong bài: đổi `bai_du_kien` thành `bai`, xoá `ngay_du_kien`, build lại. Lịch bài và trang không bao giờ lệch nhau.
- Thứ tự lịch: tính năng nền (đăng nhập chung) trước, module chưa có bài, rồi tính năng sâu của module đã có bài.

## Bố cục trang (một trang)
1. Hero: lợi ích bằng lời thường, 3 nút: Đăng ký nhận khoá, Mở trang Connectors (`https://claude.ai/settings/connectors`, mở tab mới), Xem cách cài đặt (`#cai-dat`). Ghi giá nếu chủ sở hữu đã chốt.
2. Vấn đề → giải pháp.
3. Cài 3 bước: nhận địa chỉ + khoá; thêm connector; đăng nhập một lần qua biểu mẫu chung và hỏi bằng lời. Thêm khối mở rộng (`<details>`) cho Claude, ChatGPT (Tiện ích → Thêm máy chủ MCP tùy chỉnh), Claude Code (`claude mcp add --transport http …`), client khác.
4. Module và tính năng theo nhóm.
5. Bảo mật: không gửi mật khẩu trong chat, lưu mã hoá và thời hạn xoá, thao tác ghi hỏi trước, khoá riêng thu hồi được.
6. Tóm tắt điều khoản + link trang pháp lý (bổ sung mục riêng vào Điều khoản, Chính sách bảo mật).
7. Căn cứ pháp lý, phản biện, FAQ, CTA cuối.

## Bẫy
- Không đưa địa chỉ máy chủ thật, khoá, mã tham chiếu tài khoản lên trang: ghi `https://<máy chủ>/mcp?apikey=<khoá riêng>`.
- Chuỗi URL trong `<code>` làm tràn ngang trên điện thoại: thêm `overflow-wrap:anywhere`.
- Tên nền tảng chưa được phép nêu: dùng tên chung.
- Nếu site có quy tắc "hướng dẫn cấu hình chỉ ở trang tài liệu", ghi đây là ngoại lệ chờ chủ sở hữu xác nhận.

## Tin mới nhất ở trang chủ
Mỗi bài trong danh sách có trường `date` (YYYY-MM-DD). Script thêm bài tự ghi ngày hôm nay; build lấy 6 bài mới nhất chèn vào trang chủ thành HTML tĩnh. Bài cũ chưa có ngày: lấy ngày commit đầu tiên của file (`gh api repos/<o>/<r>/commits?path=<file>` lấy phần tử cuối). Tool mẫu: Vault `web/sinh_muc_tin_tuc_moi_nhat_trang_chu_tu_projects_json_theo_truong_date.py`.
