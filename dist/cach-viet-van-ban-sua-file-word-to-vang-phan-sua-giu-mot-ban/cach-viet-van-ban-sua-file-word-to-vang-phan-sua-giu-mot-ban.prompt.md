# SKILL: cach-viet-van-ban-sua-file-word-to-vang-phan-sua-giu-mot-ban

> Tệp này gộp toàn bộ skill thành một tài liệu duy nhất để dùng với ChatGPT, Gemini hoặc model bất kỳ.
> Hãy làm theo phần HƯỚNG DẪN CHÍNH; các phần TÀI LIỆU KÈM THEO là tài liệu tra cứu được nhắc tới trong hướng dẫn.
> Nguồn: https://github.com/chaunnt/ZworldAdventure_Skills/tree/main/skills/cach-viet-van-ban-sua-file-word-to-vang-phan-sua-giu-mot-ban

**Mô tả / khi nào dùng:** Sửa nội dung file Word (.docx) của hồ sơ bằng script, giữ nguyên định dạng, tô vàng mọi chỗ đã sửa, kiểm tra bản in (số trang, chữ) rồi lưu thành phiên bản mới và xoá bản cũ ngay để mỗi văn bản chỉ còn một bản. Dùng khi người dùng nói "sửa file Word", "highlight phần sửa", "tô vàng chỗ sửa", "đừng tạo nhiều bản", "giữ file Word", hoặc khi file nằm trên Google Drive mà công cụ không ghi đè được nội dung.

---

## HƯỚNG DẪN CHÍNH (SKILL.md)

# Sửa file Word: tô vàng chỗ sửa, chỉ giữ một bản

## Quy tắc người dùng hay đặt

- Mọi chỗ sửa **tô vàng** để người duyệt thấy ngay.
- Giữ định dạng Word (.docx), không đổi sang Google Docs khi người dùng không yêu cầu.
- Mỗi lần sửa ra **bản mới số phiên bản cao hơn** (`... v8.docx` → `... v9.docx`), để trong thư mục dự thảo,
  rồi **xoá ngay bản cũ** của chính mình: mỗi văn bản chỉ còn một bản.
- Không gửi văn bản cho ai. Không ký, không điền phần chữ ký.

## Quy trình

1. **Lấy bản mới nhất.** Nếu người duyệt đã sửa và gửi lại (kể cả chỉ gửi PDF), xin bản .docx của họ làm gốc.
2. **Sửa bằng script** (vd Python `python-docx`):
   - Thay chữ **trong từng run** để giữ phông, cỡ, đậm nghiêng; chữ cần thay nằm vắt qua nhiều run thì gộp run trước khi thay.
   - Tô vàng phần mới: đặt highlight của run là vàng (`WD_COLOR_INDEX.YELLOW`).
   - Thêm câu, đoạn mới: sao chép run cuối của đoạn (giữ định dạng), đổi chữ, tô vàng.
   - Duyệt cả đoạn trong bảng, header, footer, không chỉ đoạn thân.
   - Sau mỗi thay thế, kiểm tra số lần khớp đúng như mong đợi (0 lần là sai chữ gốc, nhiều lần là thay lan).
3. **Soát bản in:** chuyển sang PDF bằng LibreOffice headless (`soffice --headless --convert-to pdf`),
   xem `pdfinfo` (số trang không nhảy bất thường) và `pdftotext` (chữ mới có mặt, chữ cũ cần bỏ đã hết).
4. **Lưu bản mới, xoá bản cũ:**
   - Máy có quyền ghi đè: ghi file mới tên phiên bản mới, xoá file cũ.
   - Google Drive qua connector: connector thường **không ghi đè được nội dung** file → tải lên file mới
     (không chuyển sang định dạng Google, đặt đúng thư mục dự thảo), so kích thước với bản trên máy, rồi đưa bản cũ vào thùng rác
     (khôi phục được 30 ngày).
   - File người dùng tự tải lên thường connector không xoá, không di chuyển được: để nguyên và nói với người dùng.
5. **Báo người dùng:** tên bản mới, các ý đã sửa (mỗi ý một dòng), bản cũ đã xoá.

## Lỗi hay gặp

- Thay theo đoạn (`paragraph.text = ...`) làm mất định dạng toàn đoạn → luôn thay theo run.
- Quên tô vàng phần thêm ở cuối đoạn.
- Để lại nhiều bản v2, v3… làm người duyệt mở nhầm bản.
- Sửa trên bản cũ của mình trong khi người duyệt đã có bản mới hơn.

## Công cụ

Script sửa docx dùng lại: tra `index.json` repo Vault trước khi viết mới; viết mới thì lưu vào Vault, skill chỉ trỏ đường dẫn.
