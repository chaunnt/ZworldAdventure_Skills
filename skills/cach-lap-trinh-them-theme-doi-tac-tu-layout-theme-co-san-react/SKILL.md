---
name: cach-lap-trinh-them-theme-doi-tac-tu-layout-theme-co-san-react
description: Thêm theme giao diện cho đối tác mới (mini app nhúng trong app đối tác) trên web React đã có theme đối tác khác, dùng chung layout mới của theme cũ mà không làm đổi giao diện theme cũ. Theme bật bằng URL param (vd appThemeName) gắn body[data-theme]. Dùng khi được yêu cầu "thêm theme mới giống theme X", "tách nhánh cho đối tác mới", "lưu design spec vào code".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Thêm theme đối tác dùng lại layout theme có sẵn trên web React: lưu design spec, token data-theme, danh sách theme, var có fallback cũ."
  keywords: "theme, data-theme, design spec, design token, mini app, đối tác, appThemeName, scss, css variables, React, createThemeIcon"
---

# Thêm theme đối tác mới dùng chung layout theme cũ (web React)

Ví dụ dưới đây dùng tên giả: theme cũ `ALPHA` (đã có giao diện kiểu mới), theme mới `BETA`.

## Bước 0: xác định nhánh và cách theme cũ được làm

1. Tìm nhánh dev đang deploy (file hệ sinh thái / CapRover), tách nhánh mới cho đối tác từ đó. Nếu đã có nhánh đối tác sẵn, so sánh với nhánh gốc (`gh api repos/O/R/compare/A...B`) để biết nó là bản sao của nhánh nào.
2. Tìm theme cũ: `grep -rn "ALPHA\|data-theme" src`. Thường có 3 lớp:
   - Token CSS: block `[data-theme='ALPHA'] { --primary-color: ...; }` trong file biến chung.
   - JS: so sánh cứng `appThemeName === 'ALPHA'` để bật component giao diện mới (popup, bottom sheet, header...).
   - SCSS: block `[data-theme='ALPHA'] { ... }` trong file scss của từng component, đôi khi để cứng màu/font/icon.
3. Đọc AGENTS.md / coding rule của repo nếu có.

## Bước 1: lưu design spec vào code

- Chép nguyên văn file spec (HTML/MD) vào `agents/design-spec/` hoặc `docs/design-spec/`, kèm README: cách bật theme, bảng map token spec → biến trong source, việc còn thiếu.
- Nếu repo có AGENTS.md thì thêm dòng trỏ tới spec.

## Bước 2: token theme mới

- Tạo block `[data-theme='BETA']` cùng **bộ tên biến** với block theme cũ (để layout dùng chung tự nhận), giá trị theo spec. Thêm token gốc của spec (`--color-*`, `--radius-*`, `--shadow-*`, `--focus-ring`, `--duration-*`) để code mới dùng.
- Block theme cũ dài thì sinh tự động: chép block cũ, đổi hex theo bảng map, đặt lại radius/font theo spec (tool Vault `web/sinh_block_token_theme_moi_tu_block_theme_cu_doi_mau_radius_theo_design_spec.py`).
- Cẩn thận biến trùng tên khác nghĩa (vd `--border-default` là màu ở repo này nhưng là shorthand border ở spec): bỏ dòng spec bị trùng.

## Bước 3: JS bật giao diện mới theo danh sách

- Thêm hằng `NEW_UI_THEME_LIST = ['ALPHA', 'BETA']` + hàm `isNewUITheme(name)` (so sánh chữ hoa). Thay mọi `=== 'ALPHA'` dùng để bật giao diện mới bằng hàm này. Giữ nguyên so sánh dùng cho nghiệp vụ riêng của ALPHA (đăng nhập SSO, cổng thanh toán).
- Repo có config theo tính năng (vd `APP_THEME_NAME_CONFIG.ALPHA`) thì thêm `BETA` copy phần layout, bỏ phần gắn với ALPHA (thanh toán, banner/ảnh có màu thương hiệu ALPHA).
- Icon theo theme (`createThemeIcon({ default, ALPHA })`): thêm `BETA` bằng bản SVG đổi màu (`sed` màu stroke/fill); ảnh PNG có màu thương hiệu cũ thì để BETA dùng `default`.

## Bước 4: SCSS dùng chung

- Đổi `[data-theme='ALPHA'] {` thành `[data-theme='ALPHA'],\n[data-theme='BETA'] {`; `body:not([data-theme='ALPHA'])` thêm `:not([data-theme='BETA'])`.
- Màu/font ALPHA để cứng trong các block đó: đổi sang `var(--ten-bien, <giá trị cũ>)`, chọn biến mà ALPHA đang có đúng giá trị đó hoặc biến mới ALPHA chưa khai báo (fallback = giá trị cũ) → ALPHA không đổi, BETA khai báo biến đó.
- Component dùng chung nhưng để cứng font ngoài block theme (ảnh hưởng theme mặc định): không sửa, ghi đè trong file theme mới bằng `body[data-theme='BETA'] .class { ... !important }`.
- Icon nền `url(...)` màu cũ: thêm bản màu mới trong `assets/icons/BETA/` và ghi đè `background-image`.

## Bẫy đã gặp

- **Python đọc/ghi file CRLF ở text mode làm đổi cả file** (diff vài trăm dòng). Kiểm tra `git diff --stat` sau mỗi lần sửa; file CRLF thì sửa ở chế độ bytes và giữ `\r\n`.
- Dockerfile có thể chép `public/${THEME}/*`: build bằng env theme mới sẽ lỗi nếu chưa có thư mục `public/BETA`; giống theme cũ thì bật theme qua URL param.
- Mini app kiểu "danh sách đơn vị" mỗi loại một app thường chỉ khác tham số `type` của trang có sẵn: không cần trang mới, chỉ cần ghi lại đường dẫn.

## Kiểm tra trước khi mở PR

- `esbuild --loader:.js=jsx file.js` để kiểm cú pháp JS khi chưa cài dependencies; `sass` biên dịch từng file scss đã sửa.
- Mỗi phần một PR vào nhánh đối tác, ghi rõ nhánh gốc đã chọn và lý do, phần chưa làm (SSO, thanh toán, điều khoản riêng).
