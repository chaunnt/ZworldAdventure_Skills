---
name: cach-viet-van-ban-quy-trinh-ho-so-de-xuat-gui-co-quan-nha-nuoc
description: Quy trình soạn và sửa bộ hồ sơ doanh nghiệp đề xuất lên cơ quan nhà nước (công văn, văn bản đề xuất, thuyết minh, dự toán, phụ lục báo giá), từ đọc khuôn của cơ quan nhận, dựng bố cục, dẫn căn cứ, tách phần kinh phí ra phụ lục, đến sửa theo góp ý, tô vàng, quản lý phiên bản và rút kinh nghiệm từ bản người duyệt sửa. Dùng khi người dùng giao "soạn hồ sơ đề xuất gửi Sở", "sửa bộ hồ sơ", "thuyết minh đề xuất", "đề xuất thuê dịch vụ phần mềm", "xã hội hoá", "công văn gửi UBND".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-viet-van-ban
  level: quy-trinh
  uses: "cach-viet-van-ban-nam-nguyen-tac-loi-van-gui-co-quan-nha-nuoc, cach-viet-van-ban-the-thuc-van-ban-hanh-chinh-ndcp30-2020, cach-viet-van-ban-sua-file-word-to-vang-phan-sua-giu-mot-ban, cach-viet-van-ban-hoc-tu-ban-nguoi-duyet-sua-chu-do, cach-to-chuc-cong-viec-chia-nho-viec-va-ghi-kinh-nghiem-skill"
  summary: "[Quy trình] Soạn, sửa bộ hồ sơ đề xuất gửi cơ quan nhà nước: khuôn cơ quan nhận, bố cục, căn cứ, phụ lục báo giá, tô vàng, phiên bản, rút kinh nghiệm."
  keywords: "hồ sơ đề xuất, công văn gửi Sở, thuyết minh, phụ lục báo giá, xã hội hoá, thuê dịch vụ công nghệ thông tin, sẵn có trên thị trường"
---

# Quy trình soạn, sửa hồ sơ đề xuất gửi cơ quan nhà nước

Ví dụ trong skill dùng tên giả: `CÔNG TY ABC` đề xuất `phần mềm XYZ` lên `Sở X`.

## Bộ hồ sơ thường gồm

| Văn bản | Vai trò |
|---|---|
| Công văn đề xuất | 1–2 trang, Kính gửi lãnh đạo cơ quan, nêu đề xuất và danh mục hồ sơ kèm theo. |
| Văn bản đề xuất | Căn cứ, sự cần thiết, giải pháp, hình thức – phạm vi – kinh phí – lộ trình, kiến nghị. |
| Thuyết minh | Chi tiết kỹ thuật, phương án triển khai, cơ sở lập dự toán. |
| Dự toán / Phụ lục báo giá | Mọi con số tiền nằm ở đây, ghi "tạm tính". |
| Tài liệu tích hợp, kỹ thuật | Phụ lục kỹ thuật nếu cơ quan cần. |

## Các bước

1. **Nhận việc, chia nhỏ** theo `cach-to-chuc-cong-viec-chia-nho-viec-va-ghi-kinh-nghiem-skill`: liệt kê từng file, từng góp ý thành việc nhỏ.
2. **Đọc khuôn:** 1–2 văn bản thật của cơ quan nhận (thường có trong thư mục dự án). Ghi lại cách họ đặt tiêu đề mục, dẫn căn cứ, từ ngữ.
3. **Dựng bố cục** văn bản đề xuất theo thứ tự: I. Căn cứ (pháp lý trước, thực tiễn sau) → II. Sự cần thiết → III. Giải pháp
   → … → Hình thức, phạm vi, kinh phí và lộ trình (mục đánh số, không dùng bảng khi không so sánh phương án) → Kiến nghị.
4. **Viết lời văn** theo `cach-viet-van-ban-nam-nguyen-tac-loi-van-gui-co-quan-nha-nuoc`.
5. **Soát thể thức** theo `cach-viet-van-ban-the-thuc-van-ban-hanh-chinh-ndcp30-2020`.
6. **Sửa theo góp ý** bằng `cach-viet-van-ban-sua-file-word-to-vang-phan-sua-giu-mot-ban`: mỗi góp ý một chỗ sửa tô vàng,
   giữ nhất quán giữa các file (một thay đổi ở đề xuất thường phải sửa theo ở thuyết minh và công văn).
7. **Khi người duyệt gửi lại bản đã sửa:** chạy `cach-viet-van-ban-hoc-tu-ban-nguoi-duyet-sua-chu-do`, cập nhật skill nguyên tắc,
   lần sửa sau lấy bản của người duyệt làm gốc.
8. **Kết thúc:** báo người dùng danh sách file bản mới nhất; ghi kinh nghiệm mới vào skill (bỏ tên thật).

## Bài học về nội dung hồ sơ

- **Kinh phí:** thân văn bản không ghi giá. Hạng mục có kinh phí → "Phụ lục báo giá" riêng, ghi "tạm tính", hạng mục ghi "Thuê …".
  Hạng mục doanh nghiệp tự bỏ chi phí (xã hội hoá) → chỉ ghi "không sử dụng ngân sách nhà nước", **không** ghi số tiền doanh nghiệp đã bỏ ra.
- **Gọi tên hệ thống, không đánh nhãn:** không "Mảng 1", "Mảng 2"; gọi đúng tên từng hệ thống, tiện ích.
- **Quy chuẩn kỹ thuật:** một yêu cầu được quy định ở hai chỗ (vd một điểm trong phần quy định kỹ thuật và một mục trong phần quản lý) thì dẫn cả hai.
- **Đề xuất thuê dịch vụ phần mềm có sẵn:** dẫn quy định hiện hành về thuê dịch vụ công nghệ thông tin / công nghệ số "sẵn có trên thị trường".
  Các điều kiện thường gặp: nhà cung cấp đã phát triển và công bố dịch vụ, cung cấp rộng rãi, cơ quan dùng theo điều kiện nhà cung cấp đã công bố;
  giá thuê căn cứ báo giá của nhà cung cấp. Đặt điều kiện này thành một mục riêng (vd "Phát triển tại Việt Nam, đáp ứng quy chuẩn và sẵn có trên thị trường")
  và ở thuyết minh phần "Hình thức đề xuất", "Cơ sở lập dự toán". Kiểm tra số hiệu, điều khoản, hiệu lực của văn bản tại thời điểm viết.
- **Website sản phẩm:** chỉ dẫn **tên miền gốc** (vd `https://example.com`), không dẫn trang con, vì trang con còn đổi.
  Thông tin công bố (tính năng, bảng giá, khách hàng đã dùng) để trên website, văn bản không liệt kê tên khách hàng.
- **Tiêu đề mục:** viết thành cụm danh từ đầy đủ ý (vd "Hình thức, phạm vi, kinh phí và lộ trình"), không viết tắt.

## Những việc không làm thay người dùng

- Không gửi văn bản cho ai, không nộp lên cổng dịch vụ công, không ký.
- Không tự thêm cam kết kinh phí, thời hạn mà người dùng chưa nói.
