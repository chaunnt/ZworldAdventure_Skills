# SKILL: cach-viet-van-ban-catalogue-san-pham-html5-in-a4

> Tệp này gộp toàn bộ skill thành một tài liệu duy nhất để dùng với ChatGPT, Gemini hoặc model bất kỳ.
> Hãy làm theo phần HƯỚNG DẪN CHÍNH; các phần TÀI LIỆU KÈM THEO là tài liệu tra cứu được nhắc tới trong hướng dẫn.
> Nguồn: https://github.com/chaunnt/ZworldAdventure_Skills/tree/main/skills/cach-viet-van-ban-catalogue-san-pham-html5-in-a4

**Mô tả / khi nào dùng:** Quy chuẩn trình bày tài liệu giới thiệu sản phẩm kiểu catalogue, brochure, hồ sơ năng lực bằng HTML5 tự chứa, in được khổ A4 và vẫn đẹp trên web, điện thoại. Gồm nguyên tắc bố cục, bảng màu vàng hổ phách + xanh dương, cỡ chữ Be Vietnam Pro + Roboto, lưới trang, thư viện khối (số liệu, sơ đồ, cây tổ chức, danh sách dấu tích, ô tính năng, bìa trước, bìa sau) và file mẫu chép dùng được. Dùng khi người dùng muốn "soạn catalogue", "làm brochure", "tài liệu giới thiệu phần mềm", "trình bày giống catalogue mẫu", "design spec HTML5", "in ra PDF A4 cho đẹp".

---

## HƯỚNG DẪN CHÍNH (SKILL.md)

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

---

## TÀI LIỆU KÈM THEO: `assets/quy-chuan-trinh-bay-catalogue-html5-mau-a4.html`

(Tệp mẫu — sao chép nguyên văn khi tạo đầu ra.)

````html
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Quy chuẩn trình bày tài liệu kiểu catalogue (HTML5)</title>
<meta name="claude:search" content="Bộ quy chuẩn thiết kế (design spec) để soạn tài liệu giới thiệu sản phẩm, catalogue, brochure khổ A4 bằng HTML5 và in ra PDF. Gồm nguyên tắc trình bày, bảng màu vàng hổ phách và xanh dương, cỡ chữ, lưới trang, thư viện khối mẫu có mã chép dùng được và ba trang A4 ví dụ. Giống một style guide hay brand book thu gọn.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:ital,wght@0,400;0,500;0,600;0,700;0,800;1,500&family=Roboto:ital,wght@0,400;0,500;0,700;1,400;1,500&display=swap" rel="stylesheet">
<style>
/* =====================================================================
   PHẦN 1. DESIGN TOKENS CỦA TÀI LIỆU (chép nguyên khối này khi soạn tài liệu mới)
   ===================================================================== */
:root{
  /* Màu chữ */
  --c-ink:#211F1E;        /* tiêu đề */
  --c-text:#1F1F1F;       /* chữ thân */
  --c-muted:#656769;      /* dòng đầu trang, chú thích */
  --c-line:#C9C9C9;       /* đường nối sơ đồ, gạch chia */
  /* Màu chủ đạo 1: vàng hổ phách (thương hiệu, icon, điểm nhấn) */
  --c-amber:#F9A90C;
  --c-amber-2:#FABB1E;
  --c-amber-line:#FBC123;
  --c-orange:#F79110;     /* tiêu đề nhỏ cạnh icon trên bìa */
  /* Màu chủ đạo 2: xanh dương (sơ đồ, nhãn, tiêu đề phụ, số liệu) */
  --c-blue:#486FBF;
  --c-blue-deep:#26428B;
  --c-blue-line:#879ED3;
  --c-blue-illus:#5880C8;
  /* Màu chức năng: chỉ dùng cho dấu tích */
  --c-green:#38B73E;
  /* Nền */
  --c-paper:#FFFFFF;
  --c-panel:#EEF8FD;      /* khối nền xanh rất nhạt */
  --c-panel-2:#F2FAFE;
  --c-pill:#F2F2F2;       /* nhãn xám trong sơ đồ */
  --c-cream:#FEF3D8;      /* nền kem của bìa */
  --c-cream-2:#FFFCF5;
  /* Chữ */
  --f-head:"Be Vietnam Pro","Segoe UI",Roboto,Arial,sans-serif;
  --f-body:Roboto,"Segoe UI",Arial,sans-serif;
  --fs-cover:28pt;  --fs-h2:20pt; --fs-h3:13.5pt; --fs-body:10.5pt;
  --fs-small:9pt;   --fs-cap:7.5pt; --fs-runhead:7pt;
  --lh-body:1.52;
  /* Khổ và lề A4 */
  --pg-w:210mm; --pg-h:297mm;
  --pg-pad:11mm 18.5mm 12mm;  /* trên / trái-phải / dưới */
  --gap:12mm;                  /* khoảng giữa 2 cột */
  --sp-1:2mm; --sp-2:4mm; --sp-3:6mm; --sp-4:9mm;
  --r:12px; --r-sm:8px;
}

/* =====================================================================
   PHẦN 2. KHỐI TRANG & CHỮ CỦA TÀI LIỆU (tiền tố d-)
   ===================================================================== */
.d-page{width:var(--pg-w);min-height:var(--pg-h);margin:0 auto;padding:var(--pg-pad);background:var(--c-paper);color:var(--c-text);
  font:400 var(--fs-body)/var(--lh-body) var(--f-body);position:relative;display:flex;flex-direction:column;gap:var(--sp-3);
  box-shadow:0 1px 3px rgb(0 0 0/.08),0 8px 28px rgb(0 0 0/.08);overflow:hidden;color-scheme:light}
.d-page *{box-sizing:border-box}
.d-page p{margin:0}
.d-runhead{display:flex;align-items:center;gap:2.5mm;font:500 var(--fs-runhead)/1 var(--f-head);text-transform:uppercase;letter-spacing:.02em;color:var(--c-muted);margin-bottom:var(--sp-1)}
.d-runhead .d-mark{width:6mm;height:6mm;border-radius:50%;background:var(--c-amber);flex:none}
.d-pageno{margin-top:auto;font:700 10pt/1 var(--f-head);color:var(--c-ink)}
.d-pageno.r{text-align:right}
.d-h1{font:800 var(--fs-cover)/1.06 var(--f-head);text-transform:uppercase;color:var(--c-ink);text-align:center;margin:0;letter-spacing:-.005em}
.d-h2{font:700 var(--fs-h2)/1.2 var(--f-head);color:var(--c-ink);margin:var(--sp-2) 0 0;letter-spacing:-.01em}
.d-h3{font:600 var(--fs-h3)/1.3 var(--f-head);color:var(--c-ink);margin:var(--sp-1) 0 0}
.d-h3.blue{color:var(--c-blue);font-size:11pt}
.d-h3.green{color:var(--c-green);font-size:11pt}
.d-lead{font-size:var(--fs-body)}
.d-lead.center{text-align:center;max-width:150mm;margin-inline:auto}
.d-cap{font:italic 400 var(--fs-small)/1.4 var(--f-body);color:var(--c-text);text-align:center}
.d-label{font:700 var(--fs-small)/1.3 var(--f-head);text-transform:uppercase;color:var(--c-ink)}
.d-two{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:var(--sp-2) var(--gap);align-items:start}
.d-blue{color:var(--c-blue);font-weight:600}

/* Danh sách: dấu tích xanh (mặc định), chấm xám (cấp thông tin phụ), dấu cộng (liệt kê con) */
.d-checks,.d-dots,.d-plus{list-style:none;margin:0;padding:0;display:grid;gap:2.2mm}
.d-checks li,.d-dots li{position:relative;padding-left:7mm}
.d-checks li::before{content:"";position:absolute;left:0;top:.28em;width:3.6mm;height:3.6mm;
  background:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath d='M2.5 8.5l3.6 3.4L13.5 4' fill='none' stroke='%2338B73E' stroke-width='1.8' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E") center/contain no-repeat}
.d-dots li::before{content:"";position:absolute;left:1mm;top:.5em;width:2mm;height:2mm;border-radius:50%;background:#E3E3E2;box-shadow:inset 0 0 0 .5px #BEBDBC}
.d-plus{gap:.6mm;margin-top:1mm}
.d-plus li{padding-left:5mm;position:relative}
.d-plus li::before{content:"+";position:absolute;left:0}
.d-checks.tight{gap:1.2mm;font-size:var(--fs-small)}

/* Icon tròn vàng (chứa icon nét trắng) */
.d-icon{width:13mm;height:13mm;border-radius:50%;background:var(--c-amber);display:grid;place-items:center;flex:none;color:#fff;box-shadow:0 0 0 1.2mm rgb(249 169 12/.16)}
.d-icon svg{width:55%;height:55%}
.d-icon.blue{background:var(--c-blue);box-shadow:0 0 0 1.2mm rgb(72 111 191/.14)}
.d-glyph{width:10mm;height:10mm;color:var(--c-blue);flex:none}
.d-glyph svg{width:100%;height:100%}

/* Lợi ích có icon (dùng trên bìa) */
.d-features{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:var(--sp-3) var(--gap)}
.d-feature{display:flex;gap:4mm;align-items:flex-start}
.d-feature.wide{grid-column:1/-1}
.d-feature h4{margin:0 0 1mm;font:600 12pt/1.25 var(--f-head);color:var(--c-orange)}

/* Khối số liệu + dải chú thích vàng */
.d-stats{background:var(--c-panel);border-radius:0;overflow:hidden}
.d-stats .row{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:var(--sp-3);padding:var(--sp-3) var(--sp-3) var(--sp-3)}
.d-stat .lab{font:600 var(--fs-cap)/1.35 var(--f-head);text-transform:uppercase;color:var(--c-blue-deep);min-height:2.7em}
.d-stat .num{font:700 22pt/1.1 var(--f-head);color:var(--c-blue);margin-top:2mm}
.d-stat .sub{font-size:var(--fs-cap);color:var(--c-text)}
.d-donut{width:22mm;aspect-ratio:1;border-radius:50%;margin-top:2mm;background:conic-gradient(var(--c-blue-deep) 0 var(--p,25%),#D6D6D6 0)}
.d-capbar{background:linear-gradient(90deg,var(--c-amber),var(--c-amber-2));color:#fff;font:italic 400 var(--fs-small)/1.3 var(--f-body);padding:2.2mm var(--sp-3)}

/* Khung (card) viền xanh / viền vàng, và khối nền nhạt */
.d-card{border:1.2px solid var(--c-blue-line);border-radius:var(--r);padding:var(--sp-2) var(--sp-3);background:#fff}
.d-card.hl{border-color:var(--c-amber-line);border-width:1.5px}
.d-card .t{font:700 11pt/1.3 var(--f-head);color:var(--c-ink);margin-bottom:1.5mm}
.d-panel{background:var(--c-panel);border-radius:var(--r);padding:var(--sp-3) var(--sp-4)}
.d-panel .t{font:700 11.5pt/1.3 var(--f-head);text-transform:uppercase;color:var(--c-ink);margin-bottom:var(--sp-2)}
.d-row{display:flex;gap:4mm;align-items:flex-start}

/* Sơ đồ trung tâm: 4 nhánh quanh một nhãn */
.d-hub{position:relative;display:grid;grid-template-columns:1fr auto 1fr;grid-template-rows:auto auto auto;gap:4mm 8mm;align-items:center;justify-items:center;padding:2mm 0}
.d-hub svg.lines{position:absolute;inset:0;width:100%;height:100%;z-index:0}
.d-hub > *{position:relative;z-index:1}
.d-hub .node{display:grid;justify-items:center;gap:2mm;text-align:center;font:600 12pt/1.2 var(--f-head);color:var(--c-blue)}
.d-hub .center{grid-column:2;grid-row:2;background:var(--c-pill);border-radius:var(--r-sm);padding:3mm 6mm;font:700 10pt/1 var(--f-head);text-transform:uppercase;color:var(--c-ink)}
.d-hub .n1{grid-column:1;grid-row:1}.d-hub .n2{grid-column:3;grid-row:1}.d-hub .n3{grid-column:1;grid-row:3}.d-hub .n4{grid-column:3;grid-row:3}

/* Cây tổ chức (đường xám mảnh, nhãn nền xám bo góc) */
.d-tree,.d-tree ul{list-style:none;margin:0;padding:0}
.d-tree ul{display:flex;justify-content:center;padding-top:6mm;position:relative}
.d-tree li{position:relative;padding:6mm 2mm 0;text-align:center;flex:1}
.d-tree ul::before{content:"";position:absolute;top:0;left:50%;height:6mm;border-left:1px solid var(--c-line)}
.d-tree li::before,.d-tree li::after{content:"";position:absolute;top:0;width:50%;height:6mm;border-top:1px solid var(--c-line)}
.d-tree li::before{left:0}.d-tree li::after{right:0;border-left:1px solid var(--c-line)}
.d-tree li:first-child::before,.d-tree li:last-child::after{border:0}
.d-tree li:first-child::after{border-radius:6px 0 0 0}.d-tree li:last-child::before{border-right:1px solid var(--c-line);border-radius:0 6px 0 0}
.d-tree li:only-child::before,.d-tree li:only-child::after{display:none}
.d-tree li:only-child{padding-top:0}
.d-tree > li{padding-top:0}.d-tree > li::before,.d-tree > li::after{display:none}
.d-tree .box{display:inline-grid;justify-items:center;gap:1.5mm;font:700 9pt/1.2 var(--f-head);color:var(--c-ink);text-transform:uppercase}
.d-tree .box .d-icon{width:11mm;height:11mm}
.d-tree .pill{display:inline-block;background:var(--c-pill);border-radius:var(--r-sm);padding:2mm 3mm;font:500 8.5pt/1.2 var(--f-head);color:var(--c-ink)}

/* Ô tính năng 4 cột (nền nhạt, icon trên, chữ dưới) */
.d-tiles{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:3mm}
.d-tile{background:var(--c-panel-2);border-radius:var(--r);padding:var(--sp-3) 4mm;display:grid;align-content:start;gap:3mm;font-size:var(--fs-small)}
.d-tile .d-glyph{justify-self:center;width:12mm;height:12mm}

/* Dải ghi chú có icon */
.d-note{background:var(--c-panel-2);border-radius:var(--r);padding:var(--sp-3) var(--sp-4);display:flex;gap:var(--sp-3);align-items:center}

/* Khung ảnh chụp màn hình có nhãn a. b. c. */
.d-shot{position:relative;border-radius:var(--r-sm);background:#fff;box-shadow:0 1px 6px rgb(0 0 0/.14);padding:3mm;aspect-ratio:16/7}
.d-shot .badge{position:absolute;right:-2mm;top:3mm;background:var(--c-blue);color:#fff;font:700 11pt/1 var(--f-head);padding:2mm 3.5mm;border-radius:6px}
.d-shot .badge::after{content:"";position:absolute;right:-2.2mm;top:50%;translate:0 -50%;border:2.2mm solid transparent;border-left-color:var(--c-blue);border-right:0}
.d-shot .ui{height:100%;border-radius:4px;background:repeating-linear-gradient(#fff 0 3mm,#F1F4F9 3mm 3.4mm);border-top:3mm solid #E7EDF8}

/* Ô minh họa (nền nhạt bo góc, giữ hình không lấn chữ) */
.d-illus{background:var(--c-panel-2);border-radius:var(--r);min-height:55mm;display:grid;place-items:center;padding:4mm}
.d-illus svg{width:80%;height:auto}

/* Bìa trước / bìa sau */
.d-cover{background:linear-gradient(180deg,#fff 0 30%,var(--c-cream-2) 52%,var(--c-cream) 100%);gap:var(--sp-4);padding-top:18mm}
.d-brand{display:flex;align-items:center;gap:4mm;justify-content:center}
.d-brand .logo{width:17mm;height:17mm;border-radius:50%;background:var(--c-amber);display:grid;place-items:center;color:#fff;font:800 13pt/1 var(--f-head)}
.d-brand b{display:block;font:800 18pt/1.1 var(--f-head);color:var(--c-ink)}
.d-brand span{font:500 8pt/1.3 var(--f-head);text-transform:uppercase;color:var(--c-ink)}
.d-hero{margin-top:auto;margin-inline:-18.5mm;height:78mm}
.d-hero svg{width:100%;height:100%;display:block}
.d-contactbar{margin:-12mm -18.5mm -12mm;background:var(--c-cream);padding:5mm 18.5mm 7mm;display:grid;grid-template-columns:repeat(3,auto);justify-content:space-between;gap:1mm 8mm;font-size:var(--fs-small)}
.d-contactbar b{font-weight:700}
.d-offices{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:var(--sp-3) var(--sp-3);font-size:8pt;line-height:1.55}
.d-offices b{font:700 8.5pt/1.5 var(--f-head);display:block}
.d-hr{border:0;border-top:1px solid var(--c-ink);margin:0}

/* Màn hình hẹp: tài liệu chuyển thành 1 cột, không giữ khổ A4 */
@media (max-width:840px){
  .d-page{width:100%;min-height:0;padding:22px 18px 26px;font-size:15px;--fs-cover:24px;--fs-h2:21px;--fs-h3:17px;--fs-small:13px;--fs-cap:12px;--fs-runhead:10.5px;--gap:16px;--sp-3:16px;--sp-4:20px}
  .d-two,.d-features{grid-template-columns:minmax(0,1fr)}
  .d-stats .row{grid-template-columns:minmax(0,1fr)}
  .d-tiles{grid-template-columns:repeat(2,minmax(0,1fr))}
  .d-offices{grid-template-columns:minmax(0,1fr)}
  .d-contactbar{grid-template-columns:minmax(0,1fr);margin:0 -18px -26px;padding:16px 18px 22px}
  .d-hero{margin-inline:-18px;height:200px}
  .d-tree .pill{padding:6px 6px;font-size:12px}
}

/* In ấn: mỗi .d-page đúng 1 tờ A4, bỏ toàn bộ phần hướng dẫn */
@page{size:A4;margin:0}
@media print{
  html,body{background:#fff!important}
  .no-print{display:none!important}
  .d-page{box-shadow:none;width:210mm;height:297mm;min-height:0;break-after:page;margin:0}
  .print-area{display:block!important;padding:0!important;gap:0!important}
  *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
}

/* =====================================================================
   PHẦN 3. GIAO DIỆN TRANG HƯỚNG DẪN (không chép vào tài liệu)
   ===================================================================== */
:root{color-scheme:light dark;--bg:light-dark(#F6F4EF,#16171A);--ink:light-dark(#211F1E,#EDEBE6);--soft:light-dark(#5C5E61,#A9ABAE);
  --card:light-dark(#FFFFFF,#202227);--rule:light-dark(#E2DED5,#33363C);--code:light-dark(#F1EEE7,#111214);--acc:light-dark(#B87400,#F9B73A)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 var(--f-body);overflow-x:clip}
html{scroll-padding-top:72px}
a{color:var(--acc)}
.wrap{max-width:1240px;margin:0 auto;padding:0 20px}
.top{background:var(--c-amber);color:#211F1E}
.top .wrap{display:grid;grid-template-columns:minmax(0,1.1fr) minmax(0,1fr);gap:32px;align-items:center;padding-block:44px 40px}
.top h1{font:800 clamp(32px,4.6vw,50px)/1.05 var(--f-head);margin:0 0 16px;letter-spacing:-.015em}
.top p{margin:0 0 10px;font-size:17px;max-width:60ch}
.top .meta{font-size:14px;opacity:.85}
.top .mini{justify-self:center;width:min(100%,360px);aspect-ratio:210/297;background:#fff;border-radius:6px;box-shadow:0 18px 40px rgb(80 50 0/.28);padding:7% 8%;display:flex;flex-direction:column;gap:5%}
.mini i{display:block;border-radius:3px;background:#E9E9E9}
.nav{position:sticky;top:0;z-index:5;background:var(--card);border-bottom:1px solid var(--rule)}
.nav .scroll{display:flex;gap:4px;padding:8px 0;white-space:nowrap}
.nav a{flex:none;color:var(--ink);text-decoration:none;font:500 14px/1 var(--f-head);padding:10px 12px;border-radius:8px}
.nav a:hover,.nav a:focus-visible{background:var(--bg);outline:none}
@media(max-width:900px){.nav{position:static}}
section.s{padding:44px 0 8px}
section.s > .wrap > h2{font:700 clamp(24px,3vw,32px)/1.15 var(--f-head);margin:0 0 8px}
section.s > .wrap > p.intro{color:var(--soft);max-width:72ch;margin:0 0 24px}
.why{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:16px}
.why div{background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:18px 20px}
.why b{display:block;font:700 17px/1.3 var(--f-head);margin-bottom:6px}
.why p{margin:0;color:var(--soft);font-size:15px}
.swatches{display:grid;grid-template-columns:repeat(auto-fill,minmax(170px,1fr));gap:12px}
.sw{background:var(--card);border:1px solid var(--rule);border-radius:12px;overflow:hidden;font-size:14px}
.sw i{display:block;height:64px}
.sw div{padding:10px 12px}
.sw b{display:block;font-family:var(--f-head)}
.sw code{font-size:13px;color:var(--soft)}
.ratio{display:flex;height:22px;border-radius:999px;overflow:hidden;margin:20px 0 6px;border:1px solid var(--rule)}
.ratio span{display:block}
table.t{width:100%;border-collapse:collapse;background:var(--card);border-radius:12px;overflow:hidden;font-size:15px}
table.t th,table.t td{text-align:left;padding:10px 14px;border-bottom:1px solid var(--rule);vertical-align:top}
table.t th{font:600 14px/1.3 var(--f-head);color:var(--soft)}
table.t tr:last-child td{border-bottom:0}
.grid2{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:24px;align-items:start}
@media(max-width:900px){.grid2,.top .wrap{grid-template-columns:minmax(0,1fr)}}
.comp{background:var(--card);border:1px solid var(--rule);border-radius:16px;margin-bottom:22px;overflow:hidden}
.comp header{padding:16px 20px 4px}
.comp h3{font:700 19px/1.3 var(--f-head);margin:0}
.comp header p{margin:4px 0 0;color:var(--soft);font-size:15px}
.stage{padding:18px 20px;overflow-x:auto}
.stage .demo{background:#fff;color:var(--c-text);font:400 var(--fs-body)/var(--lh-body) var(--f-body);padding:8mm;border-radius:10px;max-width:173mm;color-scheme:light}
.stage .demo p{margin:0}
@media(max-width:840px){.stage .demo{padding:16px;font-size:15px}}
details.code{border-top:1px solid var(--rule)}
details.code summary{cursor:pointer;padding:12px 20px;font:600 14px/1.2 var(--f-head);display:flex;justify-content:space-between;align-items:center;gap:10px;min-height:44px}
details.code pre{margin:0;padding:14px 20px 18px;background:var(--code);font:13px/1.5 ui-monospace,Menlo,Consolas,monospace;overflow-x:auto;white-space:pre}
button.copy{font:600 13px/1 var(--f-head);border:1px solid var(--rule);background:var(--card);color:var(--ink);border-radius:8px;padding:9px 12px;cursor:pointer;min-height:36px}
button.copy:focus-visible,details.code summary:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
.voice{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:16px}
.voice div{background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:18px 20px;font-size:15px}
.voice b{font-family:var(--f-head)}
.voice .no{color:#C2410C}.voice .ok{color:#15803D}
.print-area{display:grid;gap:28px;padding:28px 0 40px}
.note-s{font-size:14px;color:var(--soft)}
ol.steps{padding-left:22px;margin:0;display:grid;gap:10px;max-width:80ch}
pre.big{background:var(--code);border-radius:12px;padding:16px 18px;font:13px/1.55 ui-monospace,Menlo,Consolas,monospace;overflow-x:auto;white-space:pre-wrap}
footer.end{padding:30px 0 50px;color:var(--soft);font-size:14px}
@media (prefers-reduced-motion:no-preference){html{scroll-behavior:smooth}}
</style>
</head>
<body>

<!-- Bộ icon nét (chép khối <svg> này vào đầu <body> của tài liệu để dùng <use href="#i-...">) -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <symbol id="i-doc" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8z"/><path d="M14 3v5h5M9 13h6M9 17h4"/></symbol>
    <symbol id="i-chart" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M4 20V10M10 20V4M16 20v-7M22 20H2"/></symbol>
    <symbol id="i-calc" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><rect x="5" y="3" width="14" height="18" rx="2"/><path d="M8 7h8M8 11h.01M12 11h.01M16 11h.01M8 15h.01M12 15h.01M16 15v3"/></symbol>
    <symbol id="i-box" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M21 8l-9-5-9 5 9 5 9-5zM3 8v8l9 5 9-5V8M12 13v8"/></symbol>
    <symbol id="i-users" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="8" r="3.2"/><path d="M3 20c.6-3.4 3-5.2 6-5.2s5.4 1.8 6 5.2"/><circle cx="17" cy="9" r="2.4"/><path d="M16 14.4c2.6.2 4.4 1.9 5 5"/></symbol>
    <symbol id="i-shield" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3l8 3v6c0 4.6-3.4 8.2-8 9-4.6-.8-8-4.4-8-9V6z"/><path d="M8.5 12l2.4 2.4L15.5 10"/></symbol>
    <symbol id="i-cloud" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M7 18a4.5 4.5 0 0 1-.6-9A6 6 0 0 1 18 9.6 4.2 4.2 0 0 1 17.5 18z"/></symbol>
    <symbol id="i-bell" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M6 16V11a6 6 0 0 1 12 0v5l1.5 2h-15zM10 21h4"/></symbol>
    <symbol id="i-law" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9h18L12 4zM5 9v9M9.5 9v9M14.5 9v9M19 9v9M3 20h18"/></symbol>
    <symbol id="i-mail" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="M3.5 6.5L12 13l8.5-6.5"/></symbol>
  </defs>
</svg>

<header class="top no-print">
  <div class="wrap">
    <div>
      <h1>Quy chuẩn trình bày tài liệu kiểu catalogue</h1>
      <p>Bộ quy chuẩn này ghi lại cách trình bày của một catalogue phần mềm 8 trang A4 được đánh giá là gọn và đẹp, rồi chuyển thành HTML5: các biến màu, chữ, lưới trang, thư viện khối chép dùng được và ba trang mẫu in ra đúng khổ A4.</p>
      <p class="meta">Dùng cho: catalogue sản phẩm, brochure, hồ sơ năng lực, tài liệu giới thiệu giải pháp. Phông Be Vietnam Pro và Roboto, đều hỗ trợ tiếng Việt đầy đủ.</p>
    </div>
    <div class="mini" aria-hidden="true">
      <div style="display:flex;gap:6%;align-items:center"><i style="width:9%;aspect-ratio:1;border-radius:50%;background:#F9A90C"></i><i style="width:60%;height:5px"></i></div>
      <i style="height:14px;width:62%;background:#211F1E"></i>
      <div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:6%;background:#EEF8FD;padding:7%">
        <i style="aspect-ratio:1;border-radius:50%;background:conic-gradient(#26428B 0 25%,#D6D6D6 0)"></i>
        <i style="aspect-ratio:1;border-radius:50%;background:conic-gradient(#26428B 0 50%,#D6D6D6 0)"></i>
        <i style="aspect-ratio:1;border-radius:50%;background:conic-gradient(#F9A90C 0 43%,#FBD34D 0 58%,#FDE68A 0 66%,#D6D6D6 0)"></i>
      </div>
      <i style="height:8px;margin-top:-5%;background:#FABB1E"></i>
      <i style="height:11px;width:48%;background:#211F1E"></i>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:8%">
        <div style="display:grid;gap:9px"><i style="height:5px"></i><i style="height:5px"></i><i style="height:5px;width:70%"></i></div>
        <div style="display:grid;gap:9px"><i style="height:5px"></i><i style="height:5px"></i><i style="height:5px;width:60%"></i></div>
      </div>
      <i style="height:11px;width:56%;background:#211F1E"></i>
      <div style="display:flex;justify-content:space-around"><i style="width:18%;aspect-ratio:1;border-radius:50%;background:#F9A90C"></i><i style="width:18%;aspect-ratio:1;border-radius:50%;background:#F9A90C"></i><i style="width:18%;aspect-ratio:1;border-radius:50%;background:#F9A90C"></i></div>
    </div>
  </div>
</header>

<nav class="nav no-print" aria-label="Mục lục">
  <div class="wrap scroll">
    <a href="#vi-sao">Vì sao đẹp</a><a href="#trang">Khổ và lưới</a><a href="#mau">Màu</a><a href="#chu">Chữ</a>
    <a href="#cau-truc">Cấu trúc tài liệu</a><a href="#khoi">Khối mẫu</a><a href="#giong-van">Giọng văn</a>
    <a href="#mau-trang">Trang mẫu</a><a href="#quy-trinh">Quy trình soạn</a>
  </div>
</nav>

<main class="no-print">

<section class="s" id="vi-sao"><div class="wrap">
  <h2>Vì sao cách trình bày này trông gọn và đẹp</h2>
  <p class="intro">Tám điều làm nên phong cách, rút ra khi xem từng trang của bản gốc. Mỗi điều đều là một quy tắc có thể làm lại được.</p>
  <div class="why">
    <div><b>Hai màu, mỗi màu một việc</b><p>Vàng hổ phách là màu thương hiệu, dùng cho icon, logo, dải chú thích. Xanh dương dùng cho sơ đồ, nhãn, tiêu đề phụ, số liệu. Xanh lá chỉ xuất hiện ở dấu tích. Chữ tiêu đề luôn đen.</p></div>
    <div><b>Ít cỡ chữ</b><p>Chỉ khoảng sáu cỡ: tiêu đề bìa 28pt, tiêu đề mục 20pt, mục con 13–14pt, chữ thân 10,5pt, chữ nhỏ 9pt, chú thích 7–7,5pt. Tiêu đề dùng Be Vietnam Pro đậm, thân bài dùng Roboto thường.</p></div>
    <div><b>Đánh số mọi mục</b><p>"1. Tổng quan", "2. Cơ sở pháp lý"… mục con "a.", "b.". Người đọc luôn biết mình đang ở đâu, không cần mục lục.</p></div>
    <div><b>Mỗi mục có một hình</b><p>Một mục gồm tiêu đề, một dòng dẫn, rồi một khối thị giác: biểu đồ, sơ đồ, danh sách hai cột hay ảnh minh họa. Không có trang nào chỉ toàn chữ.</p></div>
    <div><b>Danh sách thay đoạn văn</b><p>Gần như mọi nội dung là gạch đầu dòng 1–3 dòng, có dấu tích xanh, chia hai cột. Đoạn văn dài chỉ có ở lời giới thiệu trên bìa.</p></div>
    <div><b>Lề rộng, nhịp lặp lại</b><p>Lề trái phải khoảng 18–19mm, dòng đầu trang nhỏ màu xám có logo tròn, số trang ở góc ngoài. Trang nào cũng giống nhau ở khung, chỉ khác phần ruột.</p></div>
    <div><b>Đường mảnh, góc bo, nền nhạt</b><p>Sơ đồ dùng đường xám 1px và mũi tên nhỏ. Khối nội dung đặt trên nền xanh rất nhạt hoặc khung viền mảnh, góc bo 10–14px. Không có viền đậm hay bóng đổ nặng.</p></div>
    <div><b>Hình minh họa cùng tông</b><p>Hình phẳng hoặc isometric dùng đúng hai màu chủ đạo, đặt trong ô nền nhạt bo góc nên không lấn chữ. Bìa có hình lớn chiếm nửa dưới trang.</p></div>
  </div>
  <p class="note-s" style="margin-top:18px">Ba điểm bản gốc nên làm tốt hơn, quy chuẩn này đã sửa: không căn đều hai bên (justify) trong cột hẹp vì tiếng Việt dễ bị hở chữ; trong một tài liệu chỉ dùng dấu tích cho lợi ích và chấm xám cho mô tả, không trộn tùy ý; soát lỗi chính tả trước khi xuất bản.</p>
</div></section>

<section class="s" id="trang"><div class="wrap">
  <h2>Khổ giấy, lề và lưới</h2>
  <p class="intro">Khổ A4 đứng 210 × 297mm. Mọi số đo dưới đây đã đổi từ bản gốc (đo trên trang 595 × 842pt).</p>
  <div class="grid2">
    <table class="t">
      <tr><th>Thành phần</th><th>Giá trị</th></tr>
      <tr><td>Lề trên</td><td>11mm tới dòng đầu trang, tiêu đề mục bắt đầu ở khoảng 20mm</td></tr>
      <tr><td>Lề trái, phải</td><td>18,5mm (vùng chữ rộng 173mm)</td></tr>
      <tr><td>Lề dưới</td><td>12mm, số trang nằm sát lề dưới</td></tr>
      <tr><td>Lưới</td><td>1 cột hoặc 2 cột bằng nhau, khoảng giữa 12mm; ô 4 cột cho tính năng</td></tr>
      <tr><td>Thụt danh sách</td><td>7mm từ lề tới chữ (chỗ cho dấu tích)</td></tr>
      <tr><td>Khoảng cách dọc</td><td>bậc 2 / 4 / 6 / 9mm; giữa hai mục lớn khoảng 9–12mm</td></tr>
      <tr><td>Bo góc</td><td>12px cho khung và khối nền, 8px cho nhãn</td></tr>
      <tr><td>Số trang</td><td>đậm 10pt, trang chẵn ở trái, trang lẻ ở phải</td></tr>
    </table>
    <div>
      <p style="margin-top:0">Trên màn hình hẹp hơn 840px, trang bỏ khổ A4: mọi lưới về một cột, chữ thân lên 15px, ô tính năng còn hai cột. Khi in, mỗi <code>.d-page</code> là đúng một tờ, phần hướng dẫn bị ẩn.</p>
      <pre class="big">@page { size: A4; margin: 0 }
.d-page { width: 210mm; min-height: 297mm;
          padding: 11mm 18.5mm 12mm; }
@media print {
  .d-page { height: 297mm; break-after: page; }
}</pre>
    </div>
  </div>
</div></section>

<section class="s" id="mau"><div class="wrap">
  <h2>Bảng màu</h2>
  <p class="intro">Mã màu lấy trực tiếp từ điểm ảnh của bản gốc. Tỉ lệ dùng trên một trang nội dung: trắng chiếm phần lớn, xanh và vàng là điểm nhấn.</p>
  <div class="ratio" aria-label="Tỉ lệ màu trên một trang nội dung"><span style="flex:66;background:#fff"></span><span style="flex:12;background:#EEF8FD"></span><span style="flex:9;background:#486FBF"></span><span style="flex:8;background:#F9A90C"></span><span style="flex:4;background:#211F1E"></span><span style="flex:1;background:#38B73E"></span></div>
  <p class="note-s" style="margin:0 0 18px">Trắng 66% · nền xanh nhạt 12% · xanh dương 9% · vàng 8% · chữ đen 4% · xanh lá 1%</p>
  <div class="swatches" id="sw"></div>
</div></section>

<section class="s" id="chu"><div class="wrap">
  <h2>Chữ</h2>
  <p class="intro">Hai họ chữ miễn phí trên Google Fonts. Be Vietnam Pro cho mọi thứ người đọc lướt (tiêu đề, nhãn, số), Roboto cho mọi thứ người đọc kỹ (câu văn).</p>
  <table class="t">
    <tr><th>Vai trò</th><th>Phông, độ đậm</th><th>Cỡ in / dòng</th><th>Mẫu</th></tr>
    <tr><td>Tiêu đề bìa</td><td>Be Vietnam Pro 800, viết hoa, căn giữa</td><td>28pt / 1,06</td><td style="font:800 22px/1.1 var(--f-head);text-transform:uppercase">Tên hệ thống</td></tr>
    <tr><td>Tiêu đề mục</td><td>Be Vietnam Pro 700, có số thứ tự</td><td>20pt / 1,2</td><td style="font:700 20px/1.2 var(--f-head)">1. Tổng quan</td></tr>
    <tr><td>Mục con</td><td>Be Vietnam Pro 600, "a." "b."</td><td>13,5pt / 1,3</td><td style="font:600 17px/1.3 var(--f-head)">a. Thống kê</td></tr>
    <tr><td>Tiêu đề cạnh icon</td><td>Be Vietnam Pro 600, màu cam</td><td>12pt</td><td style="font:600 16px/1.3 var(--f-head);color:#F79110">Dự toán tự động</td></tr>
    <tr><td>Nhãn khối</td><td>Be Vietnam Pro 700, viết hoa</td><td>9–11pt</td><td style="font:700 14px/1.3 var(--f-head);text-transform:uppercase">Khai thác dữ liệu</td></tr>
    <tr><td>Số liệu lớn</td><td>Be Vietnam Pro 700, xanh</td><td>18–24pt</td><td style="font:700 24px/1 var(--f-head);color:#486FBF">43%</td></tr>
    <tr><td>Chữ thân</td><td>Roboto 400, căn trái</td><td>10,5pt / 1,5</td><td>Câu ngắn, một ý.</td></tr>
    <tr><td>Chú thích</td><td>Roboto 400 nghiêng</td><td>9pt</td><td style="font-style:italic;font-size:14px">Số liệu năm 2025.</td></tr>
    <tr><td>Dòng đầu trang</td><td>Be Vietnam Pro 500, viết hoa, xám</td><td>7pt</td><td style="font:500 11px/1 var(--f-head);text-transform:uppercase;color:#656769">Tên sản phẩm - tên đầy đủ</td></tr>
  </table>
</div></section>

<section class="s" id="cau-truc"><div class="wrap">
  <h2>Cấu trúc tài liệu</h2>
  <p class="intro">Bản gốc 8 trang theo đúng trình tự bán hàng: hứa hẹn, bằng chứng, cách hoạt động, lợi ích cho từng nhóm người dùng, tính năng nổi bật, dịch vụ và liên hệ.</p>
  <table class="t">
    <tr><th>Trang</th><th>Vai trò</th><th>Khối dùng</th></tr>
    <tr><td>1. Bìa trước</td><td>Logo, tên đầy đủ viết hoa, 1 đoạn giới thiệu 3 dòng, 3 lợi ích chính có icon, hình minh họa nửa dưới, dải liên hệ</td><td>Bìa, Lợi ích có icon, Dải liên hệ</td></tr>
    <tr><td>2. Tổng quan</td><td>Số liệu vì sao cần sản phẩm, căn cứ pháp lý, đặc tính kỹ thuật</td><td>Khối số liệu, Sơ đồ trung tâm, Danh sách 2 cột</td></tr>
    <tr><td>3. Mô hình</td><td>Cả trang là một sơ đồ cây: ai dùng, dữ liệu đi đâu</td><td>Cây tổ chức</td></tr>
    <tr><td>4–6. Lợi ích</td><td>Mỗi nhóm người dùng một mục: dòng dẫn, sơ đồ luồng, khung kết quả, danh sách</td><td>Khung viền, Khối nền, Danh sách, Ô 4 cột, Dải ghi chú</td></tr>
    <tr><td>7. Tính năng nổi bật</td><td>Ảnh chụp màn hình gắn nhãn a. b. c., chữ so le trái phải</td><td>Khung ảnh chụp, Hai cột</td></tr>
    <tr><td>8. Bìa sau</td><td>Mục cuối (vận hành, dịch vụ) trong khung trắng, thông tin liên hệ, văn phòng 3 cột, pháp nhân, chứng nhận</td><td>Văn phòng, Gạch chia</td></tr>
  </table>
  <p class="note-s">Mật độ: mỗi trang nội dung có 1–3 mục. Một mục dài thì chiếm cả trang; hai mục ngắn thì chia đôi trang.</p>
</div></section>

<section class="s" id="khoi"><div class="wrap">
  <h2>Thư viện khối mẫu</h2>
  <p class="intro">Mỗi khối có bản xem trước và mã HTML chép dùng được. Khối nào dùng icon thì cần chép cả bộ icon (khối <code>&lt;svg&gt;</code> đầu trang này). CSS nằm trong Phần 1 và Phần 2 của thẻ <code>&lt;style&gt;</code>.</p>

  <article class="comp"><header><h3>Dòng đầu trang và tiêu đề mục</h3><p>Lặp lại trên mọi trang nội dung. Tiêu đề mục luôn có số.</p></header>
  <div class="stage"><div class="demo">
<div class="d-runhead"><span class="d-mark"></span>Tên sản phẩm - tên đầy đủ của sản phẩm</div>
<h2 class="d-h2">1. Tổng quan hệ thống</h2>
<h3 class="d-h3">a. Thống kê</h3>
<p class="d-lead">Một dòng dẫn nói mục này giúp người đọc điều gì.</p>
  </div></div></article>

  <article class="comp"><header><h3>Danh sách</h3><p>Dấu tích xanh cho lợi ích và tính năng. Chấm xám cho mô tả. Dấu cộng cho liệt kê con. Hai cột khi mỗi ý ngắn.</p></header>
  <div class="stage"><div class="demo">
<div class="d-two">
  <ul class="d-checks">
    <li>Truy cập từ máy tính, máy tính bảng hay điện thoại.</li>
    <li>Báo cáo có ngay khi có kết nối Internet.</li>
  </ul>
  <ul class="d-dots">
    <li>Lập dự toán theo các mốc:
      <ul class="d-plus"><li>Hàng năm</li><li>2 năm</li><li>5 năm</li></ul>
    </li>
  </ul>
</div>
  </div></div></article>

  <article class="comp"><header><h3>Lợi ích có icon</h3><p>Dùng trên bìa: icon tròn vàng, tiêu đề cam, 1–2 dòng mô tả. Ý dài thì chiếm cả hàng.</p></header>
  <div class="stage"><div class="demo">
<div class="d-features">
  <div class="d-feature"><span class="d-icon"><svg><use href="#i-law"/></svg></span>
    <div><h4>Đúng quy định</h4><p>Cập nhật đầy đủ văn bản pháp lý hiện hành.</p></div></div>
  <div class="d-feature"><span class="d-icon"><svg><use href="#i-calc"/></svg></span>
    <div><h4>Dự toán tự động</h4><p>Tính trước chi phí theo số liệu thực.</p></div></div>
  <div class="d-feature wide"><span class="d-icon"><svg><use href="#i-chart"/></svg></span>
    <div><h4>Tổng hợp nhiều cấp</h4><p>Gom số liệu từ đơn vị cơ sở lên đơn vị chủ quản, có báo cáo theo từng cấp.</p></div></div>
</div>
  </div></div></article>

  <article class="comp"><header><h3>Khối số liệu và dải chú thích</h3><p>Nền xanh nhạt tràn ngang vùng chữ, ba cột số liệu, dải vàng ghi nguồn ở dưới. Biểu đồ tròn vẽ bằng <code>conic-gradient</code>, đổi tỉ lệ qua biến <code>--p</code>.</p></header>
  <div class="stage"><div class="demo">
<div class="d-stats">
  <div class="row">
    <div class="d-stat"><div class="lab">Đơn vị đang dùng</div><div class="num">1.240</div><div class="sub">trên toàn quốc</div></div>
    <div class="d-stat"><div class="lab">Thời gian lập báo cáo</div><div class="d-donut" style="--p:30%"></div><div class="sub"><b class="d-blue">-70%</b> so với làm tay</div></div>
    <div class="d-stat"><div class="lab">Mức hài lòng</div><div class="num">96%</div><div class="sub">khảo sát người dùng</div></div>
  </div>
  <div class="d-capbar">Số liệu mẫu, minh họa cách trình bày.</div>
</div>
  </div></div></article>

  <article class="comp"><header><h3>Sơ đồ trung tâm</h3><p>Bốn nhánh quanh một nhãn xám bo góc, nối bằng đường xám mảnh. Hợp với căn cứ, thành phần, nguồn dữ liệu.</p></header>
  <div class="stage"><div class="demo">
<div class="d-hub">
  <svg class="lines" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true"><path d="M28 22H44V44M72 22H56V44M28 78H44V56M72 78H56V56" fill="none" stroke="#C9C9C9" stroke-width=".5" vector-effect="non-scaling-stroke"/></svg>
  <div class="node n1"><span class="d-icon"><svg><use href="#i-law"/></svg></span>Luật</div>
  <div class="node n2"><span class="d-icon"><svg><use href="#i-doc"/></svg></span>Nghị định</div>
  <div class="center">Cơ sở pháp lý</div>
  <div class="node n3"><span class="d-icon"><svg><use href="#i-doc"/></svg></span>Thông tư</div>
  <div class="node n4"><span class="d-icon"><svg><use href="#i-shield"/></svg></span>Quyết định</div>
</div>
<p class="d-cap">Chi tiết văn bản xem tại phụ lục đính kèm</p>
  </div></div></article>

  <article class="comp"><header><h3>Cây tổ chức</h3><p>Viết bằng danh sách lồng nhau, đường nối tự vẽ bằng CSS. Cấp trên có icon tròn, cấp dưới là nhãn xám.</p></header>
  <div class="stage"><div class="demo">
<ul class="d-tree">
  <li><span class="box"><span class="d-icon"><svg><use href="#i-box"/></svg></span>Trụ sở chính</span>
    <ul>
      <li><span class="box"><span class="d-icon"><svg><use href="#i-users"/></svg></span>Chi nhánh A</span>
        <ul><li><span class="pill">Kho 1</span></li><li><span class="pill">Kho 2</span></li></ul></li>
      <li><span class="box"><span class="d-icon"><svg><use href="#i-users"/></svg></span>Chi nhánh B</span>
        <ul><li><span class="pill">Kho 3</span></li></ul></li>
      <li><span class="box"><span class="d-icon blue"><svg><use href="#i-shield"/></svg></span>Kiểm soát</span></li>
    </ul>
  </li>
</ul>
  </div></div></article>

  <article class="comp"><header><h3>Khung viền và khối nền</h3><p>Khung viền xanh cho bước hay đối tượng, viền vàng cho điểm trung tâm. Khối nền xanh nhạt có nhãn viết hoa cho phần tổng kết.</p></header>
  <div class="stage"><div class="demo">
<div class="d-two">
  <div class="d-card"><div class="d-row"><span class="d-glyph"><svg><use href="#i-doc"/></svg></span><p>Duyệt dự toán của các đơn vị trực thuộc.</p></div></div>
  <div class="d-card hl"><div class="t">Kho dữ liệu chung</div><p>Mọi thay đổi được ghi lại theo thời gian.</p></div>
</div>
<div class="d-panel" style="margin-top:5mm">
  <div class="t">Khai thác theo đơn vị</div>
  <ul class="d-checks tight">
    <li>Chủ động nguồn ngân sách.</li>
    <li>Giảm các khoản chi phát sinh do trễ hạn.</li>
  </ul>
</div>
  </div></div></article>

  <article class="comp"><header><h3>Ô tính năng 4 cột và dải ghi chú</h3><p>Ô nền nhạt, icon xanh ở trên, chữ nhỏ ở dưới. Dải ghi chú gom một ý quan trọng cuối mục.</p></header>
  <div class="stage"><div class="demo">
<div class="d-tiles">
  <div class="d-tile"><span class="d-glyph"><svg><use href="#i-users"/></svg></span><p>Quản lý danh mục người dùng và quyền.</p></div>
  <div class="d-tile"><span class="d-glyph"><svg><use href="#i-chart"/></svg></span><p>Tạo báo cáo và gửi lên cấp trên.</p></div>
  <div class="d-tile"><span class="d-glyph"><svg><use href="#i-bell"/></svg></span><p>Cảnh báo trước các mốc đến hạn.</p></div>
  <div class="d-tile"><span class="d-glyph"><svg><use href="#i-doc"/></svg></span><p>Lưu hồ sơ dạng ảnh hoặc PDF.</p></div>
</div>
<div class="d-note" style="margin-top:4mm"><span class="d-glyph"><svg><use href="#i-doc"/></svg></span><p>Ghi lại toàn bộ lịch sử thay đổi theo quy định hiện hành.</p></div>
  </div></div></article>

  <article class="comp"><header><h3>Ảnh chụp màn hình có nhãn</h3><p>Ảnh giao diện có bóng nhẹ, nhãn "a." xanh hình mũi tên chỉ sang phần chữ. Ảnh và chữ so le trái phải theo từng bước.</p></header>
  <div class="stage"><div class="demo">
<div class="d-two" style="align-items:center">
  <div class="d-shot"><span class="badge">a.</span><div class="ui"></div></div>
  <div><h3 class="d-h3 blue">a. Đơn vị cơ sở lập dự toán</h3>
    <ul class="d-dots"><li>Chọn kỳ, nhập số liệu, hệ thống tự tính và gửi lên cấp trên.</li></ul></div>
</div>
  </div></div></article>

</div></section>

<section class="s" id="giong-van"><div class="wrap">
  <h2>Giọng văn</h2>
  <p class="intro">Cách viết quyết định một nửa độ "gọn" của tài liệu. Viết cho người bận, đọc lướt.</p>
  <div class="voice">
    <div><b>Câu bắt đầu bằng động từ</b><br>"Quản lý…", "Tạo báo cáo…", "Dự báo…". Mỗi gạch đầu dòng là một việc sản phẩm làm được.</div>
    <div><b>Một ý, tối đa ba dòng</b><br>Ý dài hơn thì tách. Không dùng "chúng tôi" lặp lại; chủ ngữ ngầm là sản phẩm.</div>
    <div><b>Tiêu đề là cụm danh từ</b><br>"Lợi ích của đơn vị chủ quản", "Đặc tính kỹ thuật". Không đặt câu hỏi, không khẩu hiệu.</div>
    <div><b>Số liệu có nguồn và năm</b><br>Mọi con số đi kèm nhãn nói nó là gì, và dải chú thích nói lấy từ đâu.</div>
    <div><b>Theo từng nhóm người đọc</b><br>Chia lợi ích theo ai dùng (lãnh đạo, phòng chuyên môn, đơn vị cơ sở), mỗi nhóm một mục.</div>
    <div><b>Ví dụ</b><br><span class="no">Không nên:</span> "Hệ thống của chúng tôi sẽ giúp quý khách có thể dễ dàng thực hiện việc lập báo cáo."<br><span class="ok">Nên:</span> "Lập báo cáo trong vài phút, gửi thẳng lên cấp trên."</div>
  </div>
</div></section>

<section class="s" id="mau-trang"><div class="wrap">
  <h2>Ba trang mẫu A4</h2>
  <p class="intro">Bìa trước, một trang nội dung và bìa sau, dựng hoàn toàn từ các khối ở trên. Nội dung là dữ liệu mẫu, tên sản phẩm và công ty đều không có thật. Mở file trong trình duyệt rồi in ra PDF (khổ A4, lề 0, bật in nền) để thấy đúng 3 tờ.</p>
</div></section>
</main>

<div class="wrap print-area">

<!-- ======================= TRANG MẪU 1: BÌA TRƯỚC ======================= -->
<section class="d-page d-cover">
  <div class="d-brand"><span class="logo">K</span><div><b>KHO360</b><span>Phần mềm quản lý kho</span></div></div>
  <h1 class="d-h1">Phần mềm quản lý kho<br>thông minh cho doanh nghiệp<br>(KHO360)</h1>
  <p class="d-lead center">KHO360 là phần mềm chạy trên nền tảng đám mây, gom dữ liệu nhập xuất tồn của mọi kho về một nơi. Cập nhật tức thời tại từng chi nhánh, giúp doanh nghiệp chủ động hàng hóa và dòng tiền:</p>
  <div class="d-features">
    <div class="d-feature"><span class="d-icon"><svg><use href="#i-box"/></svg></span><div><h4>Tồn kho tức thời</h4><p>Biết chính xác hàng còn bao nhiêu, ở kho nào.</p></div></div>
    <div class="d-feature"><span class="d-icon"><svg><use href="#i-bell"/></svg></span><div><h4>Cảnh báo sớm</h4><p>Báo trước hàng sắp hết, sắp hết hạn dùng.</p></div></div>
    <div class="d-feature wide"><span class="d-icon"><svg><use href="#i-chart"/></svg></span><div><h4>Báo cáo nhiều cấp</h4><p>Tổng hợp nhập xuất tồn theo kho, chi nhánh, vùng và toàn công ty, xuất ra Excel hoặc PDF.</p></div></div>
  </div>
  <div class="d-hero" aria-hidden="true">
    <svg viewBox="0 0 800 300" preserveAspectRatio="xMidYMax slice">
      <g fill="#fff" opacity=".7"><path d="M80 250 L330 70 l-10 30 M330 70 l-32 2" stroke="#fff" stroke-width="14" fill="none" stroke-linecap="round"/><path d="M520 260 L760 60" stroke="#fff" stroke-width="18" fill="none" stroke-linecap="round"/></g>
      <g><rect x="40" y="170" width="90" height="130" fill="#5880C8"/><rect x="130" y="170" width="40" height="130" fill="#486FBF"/>
      <rect x="190" y="110" width="80" height="190" fill="#6898D8"/><rect x="270" y="110" width="36" height="190" fill="#5078C0"/>
      <rect x="330" y="40" width="110" height="260" fill="#5880C8"/><rect x="440" y="40" width="50" height="260" fill="#4068B8"/>
      <rect x="510" y="130" width="90" height="170" fill="#6898D8"/><rect x="600" y="130" width="40" height="170" fill="#5078C0"/>
      <rect x="660" y="90" width="90" height="210" fill="#5880C8"/><rect x="750" y="90" width="50" height="210" fill="#486FBF"/></g>
      <g fill="#F9A90C" stroke="#fff" stroke-width="3"><circle cx="230" cy="100" r="17"/><circle cx="385" cy="30" r="20"/><circle cx="700" cy="80" r="18"/><circle cx="90" cy="160" r="16"/></g>
      <path d="M120 300 C 260 260 330 230 420 170" stroke="#9CC0EE" stroke-width="16" fill="none" stroke-linecap="round" opacity=".9"/>
    </svg>
  </div>
  <div class="d-contactbar">
    <span>Website: example.vn</span><span>Hotline: <b>0900 000 000</b></span><span>Zalo OA: Công ty Mẫu ABC</span>
    <span>Mail: lienhe@example.vn</span><span>Hỗ trợ: <b>0900 000 001</b></span><span></span>
  </div>
</section>

<!-- ======================= TRANG MẪU 2: NỘI DUNG ======================= -->
<section class="d-page">
  <div class="d-runhead"><span class="d-mark"></span>KHO360 - Phần mềm quản lý kho thông minh cho doanh nghiệp</div>
  <h2 class="d-h2">1. Tổng quan</h2>
  <div class="d-stats">
    <div class="row">
      <div class="d-stat"><div class="lab">Doanh nghiệp đang dùng</div><div class="num">1.240</div><div class="sub">tại 34 tỉnh, thành</div></div>
      <div class="d-stat"><div class="lab">Thời gian kiểm kho</div><div class="d-donut" style="--p:30%"></div><div class="sub"><b class="d-blue">-70%</b> so với kiểm tay</div></div>
      <div class="d-stat"><div class="lab">Sai lệch tồn kho</div><div class="num">0,4%</div><div class="sub">trung bình sau 6 tháng</div></div>
    </div>
    <div class="d-capbar">Số liệu mẫu, minh họa cách trình bày.</div>
  </div>

  <h2 class="d-h2">2. Cách hoạt động</h2>
  <ul class="d-checks"><li>Mọi kho cập nhật vào một cơ sở dữ liệu chung, trụ sở xem được ngay.</li></ul>
  <ul class="d-tree">
    <li><span class="box"><span class="d-icon"><svg><use href="#i-cloud"/></svg></span>Dữ liệu chung</span>
      <ul>
        <li><span class="box"><span class="d-icon"><svg><use href="#i-users"/></svg></span>Chi nhánh Bắc</span><ul><li><span class="pill">Kho 1</span></li><li><span class="pill">Kho 2</span></li></ul></li>
        <li><span class="box"><span class="d-icon"><svg><use href="#i-users"/></svg></span>Chi nhánh Nam</span><ul><li><span class="pill">Kho 3</span></li><li><span class="pill">Kho 4</span></li></ul></li>
        <li><span class="box"><span class="d-icon blue"><svg><use href="#i-shield"/></svg></span>Kế toán</span><ul><li><span class="pill">Đối chiếu</span></li></ul></li>
      </ul>
    </li>
  </ul>

  <h2 class="d-h2">3. Đặc tính kỹ thuật</h2>
  <div class="d-two">
    <ul class="d-checks">
      <li>Chạy trên trình duyệt, không cần cài đặt.</li>
      <li>Dùng được trên máy tính, máy tính bảng và điện thoại.</li>
    </ul>
    <ul class="d-checks">
      <li>Máy chủ đặt tại trung tâm dữ liệu đạt chuẩn.</li>
      <li>Sao lưu tự động mỗi ngày, giữ 30 bản gần nhất.</li>
    </ul>
  </div>
  <div class="d-pageno">2</div>
</section>

<!-- ======================= TRANG MẪU 3: BÌA SAU ======================= -->
<section class="d-page d-cover" style="padding-top:14mm">
  <div class="d-card" style="border:0;box-shadow:0 1px 10px rgb(0 0 0/.06)">
    <h2 class="d-h2" style="margin-top:0">5. Vận hành và dịch vụ</h2>
    <ul class="d-checks" style="margin-top:4mm">
      <li>Dễ dùng, bàn giao và đào tạo trong một ngày.</li>
      <li>Tìm hàng hóa nhanh, không đòi hỏi người dùng giỏi tin học.</li>
      <li>Hỗ trợ qua điện thoại, trực tuyến và tại nơi; nâng cấp miễn phí trong thời gian bảo trì.</li>
    </ul>
  </div>
  <div style="margin-top:auto;display:grid;gap:5mm">
    <div class="d-row" style="align-items:center"><span class="d-icon"><svg><use href="#i-mail"/></svg></span><div><div class="d-cap" style="text-align:left">Thông tin liên hệ</div><b style="font:700 11pt var(--f-head)">Mail: lienhe@example.vn</b></div></div>
    <hr class="d-hr">
    <div class="d-cap" style="text-align:left">Trụ sở và chi nhánh</div>
    <div class="d-offices">
      <div><b>Trụ sở chính</b>Số 1 đường Mẫu, Phường Mẫu, Thành phố A<br><b style="display:inline">Tel:</b> 0200 000 000</div>
      <div><b>Chi nhánh miền Trung</b>Số 2 đường Mẫu, Phường Mẫu, Thành phố B<br><b style="display:inline">Tel:</b> 0200 000 001</div>
      <div><b>Chi nhánh miền Nam</b>Số 3 đường Mẫu, Phường Mẫu, Thành phố C<br><b style="display:inline">Tel:</b> 0200 000 002</div>
    </div>
    <div style="font-size:8pt;line-height:1.55;margin-top:4mm"><b style="font:700 9pt var(--f-head);text-transform:uppercase">Công ty Mẫu ABC</b><br>Mã số thuế: 0301234567<br>Thông tin pháp nhân ghi tại đây.</div>
  </div>
</section>

</div>

<main class="no-print">
<section class="s" id="quy-trinh"><div class="wrap">
  <h2>Quy trình soạn một tài liệu mới</h2>
  <ol class="steps">
    <li>Viết dàn ý theo thứ tự: hứa hẹn (bìa), bằng chứng (số liệu, căn cứ), cách hoạt động (sơ đồ), lợi ích theo từng nhóm người dùng, tính năng nổi bật, dịch vụ và liên hệ.</li>
    <li>Với mỗi mục, chọn đúng một khối thị giác trong thư viện. Không mục nào chỉ có đoạn văn.</li>
    <li>Viết nội dung theo giọng văn ở trên: gạch đầu dòng bắt đầu bằng động từ, tối đa ba dòng.</li>
    <li>Chép Phần 1 và Phần 2 của CSS cùng bộ icon, rồi xếp mỗi trang trong một <code>&lt;section class="d-page"&gt;</code>. Đổi màu thương hiệu bằng cách sửa biến <code>--c-amber</code> và <code>--c-blue</code>.</li>
    <li>Mở bằng Chrome, chọn In, khổ A4, lề Không, bật Đồ họa nền, rồi lưu PDF. Kiểm tra không trang nào tràn sang tờ sau.</li>
    <li>Soát chính tả, số liệu có nguồn, số trang đúng chẵn trái lẻ phải.</li>
  </ol>
  <h3 style="font:700 19px/1.3 var(--f-head);margin:28px 0 8px">Mẫu yêu cầu gửi Claude</h3>
  <pre class="big">Soạn catalogue [tên sản phẩm] theo "Quy chuẩn trình bày tài liệu kiểu catalogue (HTML5)".
Đối tượng đọc: [ai]. Số trang: [n]. Màu thương hiệu: [mã màu, nếu khác vàng/xanh].
Nội dung chính: [các ý, số liệu có nguồn, thông tin liên hệ].
Xuất 1 file HTML tự chứa, mỗi trang một .d-page, in được A4.</pre>
</div></section>
<footer class="end"><div class="wrap">Quy chuẩn rút ra từ việc phân tích một catalogue phần mềm 8 trang. Không dùng lại logo, tên hay hình ảnh của tài liệu gốc; mọi ví dụ là dữ liệu mẫu.</div></footer>
</main>

<script>
{
  const colors=[
    ['--c-ink','#211F1E','Chữ tiêu đề'],['--c-text','#1F1F1F','Chữ thân'],['--c-muted','#656769','Dòng đầu trang'],
    ['--c-amber','#F9A90C','Vàng chủ đạo, icon'],['--c-amber-2','#FABB1E','Dải chú thích'],['--c-amber-line','#FBC123','Viền khung nhấn'],
    ['--c-orange','#F79110','Tiêu đề cạnh icon'],['--c-blue','#486FBF','Xanh chủ đạo, nhãn'],['--c-blue-deep','#26428B','Số liệu, biểu đồ'],
    ['--c-blue-line','#879ED3','Viền khung'],['--c-blue-illus','#5880C8','Hình minh họa'],['--c-green','#38B73E','Chỉ cho dấu tích'],
    ['--c-panel','#EEF8FD','Nền khối xanh nhạt'],['--c-pill','#F2F2F2','Nhãn sơ đồ'],['--c-cream','#FEF3D8','Nền bìa'],['--c-line','#C9C9C9','Đường nối']
  ];
  document.getElementById('sw').innerHTML=colors.map(([v,h,n])=>`<div class="sw"><i style="background:${h}"></i><div><b>${n}</b><code>${v} ${h}</code></div></div>`).join('');

  // Sinh khối mã từ chính bản xem trước để mã và hình luôn khớp
  for(const art of document.querySelectorAll('article.comp')){
    const demo=art.querySelector('.demo');
    const lines=demo.innerHTML.replace(/^\n+|\s+$/g,'').split('\n');
    const ind=Math.min(...lines.filter(l=>l.trim()).map(l=>l.match(/^ */)[0].length));
    const src=lines.map(l=>l.slice(ind)).join('\n');
    const d=document.createElement('details');d.className='code';
    d.innerHTML='<summary><span>Xem mã HTML</span><button class="copy" type="button">Chép mã</button></summary><pre></pre>';
    d.querySelector('pre').textContent=src;
    d.querySelector('button').addEventListener('click',async e=>{
      e.preventDefault();const b=e.currentTarget;
      try{await navigator.clipboard.writeText(src);b.textContent='Đã chép'}catch{b.textContent='Không chép được'}
      setTimeout(()=>b.textContent='Chép mã',1600);
    });
    art.appendChild(d);
  }
}
</script>
</body>
</html>
````
