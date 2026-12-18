---
name: cach-viet-van-ban-catalogue-san-pham-html5-in-a4
description: >-
  Quy chuẩn trình bày tài liệu giới thiệu sản phẩm kiểu catalogue, brochure, hồ sơ năng lực bằng HTML5 tự chứa, in được khổ A4 và vẫn đẹp trên web, điện thoại. Gồm nguyên tắc bố cục, bảng màu vàng hổ phách + xanh dương, cỡ chữ Be Vietnam Pro + Roboto, lưới trang, thư viện khối (số liệu, sơ đồ, cây tổ chức, danh sách dấu tích, ô tính năng, bìa trước, bìa sau) và file mẫu chép dùng được. Dùng khi người dùng muốn "soạn catalogue", "làm brochure", "tài liệu giới thiệu phần mềm", "trình bày giống catalogue mẫu", "design spec HTML5", "in ra PDF A4 cho đẹp".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-viet-van-ban
  level: don-le
  summary: "[Đơn lẻ] Soạn catalogue, brochure sản phẩm bằng HTML5 in A4: 2 màu vàng + xanh, chữ Be Vietnam Pro/Roboto, lề 18,5mm, thư viện khối và file mẫu."
  keywords: "catalogue, brochure, hồ sơ năng lực, tài liệu giới thiệu sản phẩm, design spec, html5, in a4, pdf, bố cục, bảng màu"
  source: "Phân tích một catalogue phần mềm 8 trang A4 (bản gốc không đưa vào repo)"
---

# Soạn tài liệu kiểu catalogue bằng HTML5 in A4

Ghi lại cách trình bày của một catalogue phần mềm 8 trang được đánh giá là gọn, đẹp, thành quy chuẩn HTML5.
Mục tiêu: soạn tài liệu mới cùng phong cách mà không phải phân tích lại từ đầu.

## Tài liệu trong skill

| Tệp | Khi nào dùng |
|---|---|
| `assets/quy-chuan-trinh-bay-catalogue-html5-mau-a4.html` | Luôn mở khi soạn: chứa CSS tokens (Phần 1), CSS khối `d-*` (Phần 2), bộ icon SVG, thư viện khối có mã, 3 trang A4 mẫu. Chép Phần 1 + Phần 2 + bộ icon sang tài liệu mới. |

## Vì sao trông gọn, đẹp (8 nguyên tắc)

1. **Hai màu, mỗi màu một việc**: vàng hổ phách = thương hiệu, icon, dải chú thích; xanh dương = sơ đồ, nhãn, tiêu đề phụ, số liệu; xanh lá chỉ cho dấu tích; tiêu đề luôn đen.
2. **Ít cỡ chữ** (khoảng 6 cỡ), tiêu đề Be Vietnam Pro đậm, thân Roboto thường.
3. **Đánh số mọi mục** "1.", "2."; mục con "a.", "b.".
4. **Mỗi mục có một khối thị giác** (biểu đồ, sơ đồ, danh sách 2 cột, ảnh). Không trang nào toàn chữ.
5. **Danh sách thay đoạn văn**: gạch đầu dòng 1–3 dòng, dấu tích xanh, chia 2 cột.
6. **Lề rộng, khung lặp lại**: dòng đầu trang xám nhỏ có logo tròn, số trang ở góc ngoài.
7. **Đường mảnh, góc bo, nền nhạt**: đường xám 1px, bo góc 10–14px, nền xanh rất nhạt; không viền đậm.
8. **Hình minh họa cùng tông** đặt trong ô nền nhạt bo góc; bìa có hình lớn ở nửa dưới.

Sửa so với bản gốc: không căn đều hai bên trong cột hẹp (tiếng Việt dễ hở chữ); một tài liệu chỉ dùng dấu tích cho lợi ích, chấm xám cho mô tả; soát chính tả trước khi xuất bản.

## Bảng tra nhanh

| Hạng mục | Giá trị |
|---|---|
| Khổ | A4 đứng 210 × 297mm, `@page { size: A4; margin: 0 }` |
| Lề | trên 11mm (dòng đầu trang), trái/phải 18,5mm, dưới 12mm |
| Lưới | 1 hoặc 2 cột, khoảng giữa 12mm; ô tính năng 4 cột |
| Khoảng cách dọc | 2 / 4 / 6 / 9mm; giữa 2 mục lớn 9–12mm |
| Màu | chữ `#211F1E`, vàng `#F9A90C`, dải `#FABB1E`, cam tiêu đề `#F79110`, xanh `#486FBF`, xanh đậm `#26428B`, viền xanh `#879ED3`, xanh lá `#38B73E`, nền khối `#EEF8FD`, nhãn xám `#F2F2F2`, nền bìa `#FEF3D8` |
| Tỉ lệ màu 1 trang | trắng ~66%, nền xanh nhạt ~12%, xanh ~9%, vàng ~8%, chữ ~4%, xanh lá ~1% |
| Chữ | bìa 28pt/800 viết hoa; mục 20pt/700; mục con 13,5pt/600; thân 10,5pt/1,5; nhỏ 9pt; chú thích 7–7,5pt; dòng đầu trang 7pt viết hoa xám |
| Bo góc | 12px khung/khối, 8px nhãn |

## Cấu trúc tài liệu (trình tự bán hàng)

1. **Bìa trước**: logo, tên đầy đủ viết hoa căn giữa, 1 đoạn giới thiệu 3 dòng, 3 lợi ích có icon tròn vàng, hình minh họa nửa dưới, dải liên hệ.
2. **Tổng quan**: khối số liệu (3 cột, dải chú thích vàng ghi nguồn), căn cứ (sơ đồ trung tâm 4 nhánh), đặc tính kỹ thuật (danh sách 2 cột).
3. **Mô hình**: một sơ đồ cây cả trang (ai dùng, dữ liệu đi đâu).
4. **Lợi ích theo từng nhóm người dùng**: mỗi nhóm một mục, dòng dẫn + sơ đồ luồng/khung + danh sách.
5. **Tính năng nổi bật**: ảnh chụp màn hình gắn nhãn a. b. c., chữ so le trái phải.
6. **Bìa sau**: mục cuối (vận hành, dịch vụ) trong khung trắng, liên hệ, văn phòng 3 cột, pháp nhân, chứng nhận.

Mỗi trang nội dung 1–3 mục.

## Giọng văn

- Gạch đầu dòng bắt đầu bằng động từ ("Quản lý…", "Tạo báo cáo…"), một ý, tối đa 3 dòng.
- Tiêu đề là cụm danh từ ("Lợi ích của …"), không câu hỏi, không khẩu hiệu.
- Số liệu luôn có nhãn và nguồn, năm.
- Chủ ngữ ngầm là sản phẩm; không lặp "chúng tôi".

## Quy trình

1. Viết dàn ý theo cấu trúc trên; với mỗi mục chọn đúng một khối trong file mẫu.
2. Tạo file HTML mới: chép `<style>` Phần 1 + Phần 2 và khối `<svg>` icon từ file mẫu; mỗi trang là một `<section class="d-page">` (bìa thêm `d-cover`).
3. Đổi màu thương hiệu (nếu cần) chỉ bằng biến `--c-amber`, `--c-blue`.
4. Nội dung thật lấy từ người dùng; chỗ thiếu ghi `[...]`, không bịa số liệu.
5. Xuất PDF: Chrome → In → A4, lề Không, bật Đồ họa nền. Nếu có Playwright: `page.pdf({format:'A4',printBackground:true,preferCSSPageSize:true})`.
6. Kiểm tra theo checklist.

## Checklist

- [ ] Mỗi `.d-page` vừa đúng 1 tờ, không tràn.
- [ ] Mọi mục có số và một khối thị giác.
- [ ] Không căn đều hai bên trong cột hẹp.
- [ ] Chỉ 2 màu chủ đạo, xanh lá chỉ ở dấu tích.
- [ ] Số trang chẵn trái, lẻ phải; dòng đầu trang có trên mọi trang nội dung.
- [ ] Số liệu có nguồn; chính tả đã soát.
- [ ] Trên màn hình < 840px tài liệu về 1 cột, đọc được.

## Công cụ liên quan (repo Vault)

- `van-ban/trich_bang_mau_chu_dao_tu_anh_trang_pdf.py`: trích mã màu chủ đạo từ ảnh render trang PDF (dùng khi phân tích một mẫu mới; render bằng `pdftoppm -r 100 -png file.pdf trang`).
- `van-ban/do_co_chu_va_vi_tri_dong_chu_trong_pdf_tu_bbox.py`: ước lượng cỡ chữ, lề từ toạ độ chữ (`pdftotext -bbox`).
