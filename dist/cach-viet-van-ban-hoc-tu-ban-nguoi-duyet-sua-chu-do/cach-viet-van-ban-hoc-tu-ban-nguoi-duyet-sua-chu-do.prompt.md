# SKILL: cach-viet-van-ban-hoc-tu-ban-nguoi-duyet-sua-chu-do

> Tệp này gộp toàn bộ skill thành một tài liệu duy nhất để dùng với ChatGPT, Gemini hoặc model bất kỳ.
> Hãy làm theo phần HƯỚNG DẪN CHÍNH; các phần TÀI LIỆU KÈM THEO là tài liệu tra cứu được nhắc tới trong hướng dẫn.
> Nguồn: https://github.com/chaunnt/ZworldAdventure_Skills/tree/main/skills/cach-viet-van-ban-hoc-tu-ban-nguoi-duyet-sua-chu-do

**Mô tả / khi nào dùng:** Rút kinh nghiệm từ bản văn bản người duyệt đã sửa (PDF hoặc Word, phần thêm tô chữ đỏ) - lấy riêng chữ đỏ, so khác biệt cấp từ với bản mình gửi, quy mỗi chỗ sửa về nguyên tắc, rồi cập nhật skill nguyên tắc thay vì học thuộc từng từ. Dùng khi người dùng gửi lại bản đã sửa và nói "xem họ sửa gì", "rút kinh nghiệm", "phần màu đỏ là họ thêm vào", "tại sao người ta sửa nhiều vậy".

---

## HƯỚNG DẪN CHÍNH (SKILL.md)

# Học từ bản người duyệt sửa (chữ đỏ)

Mục tiêu: biến một lần bị sửa thành **nguyên tắc dùng lại được**, không phải danh sách từ thay thế.
Người dùng không muốn agent "bắt kỹ năng theo từng từ".

## Đầu vào

- Bản người duyệt sửa (thường PDF, phần thêm chữ đỏ; phần xoá có thể gạch ngang hoặc biến mất).
- Bản mình gửi (docx hoặc PDF) cùng phiên bản trước đó.

## Quy trình

1. **Đọc qua bằng mắt** 2–3 trang (render ra ảnh, vd `pdftoppm -r 80 -png`) để biết họ đánh dấu kiểu gì: chữ đỏ, gạch, highlight.
2. **Tách chữ đỏ:** dùng thư viện đọc PDF có màu từng ký tự (vd Python `pdfplumber`, `extract_words` với thuộc tính màu `non_stroking_color`).
   Coi là đỏ khi R > 0,6, G < 0,4, B < 0,4 (màu dạng RGB 3 số; màu xám 1 số hoặc CMYK 4 số thì quy đổi trước).
   Gom các từ đỏ liền nhau thành cụm, ghi kèm số trang.
   Cảnh báo `FontBBox` của pdfplumber là vô hại.
3. **So khác biệt cấp từ:** chuyển cả hai bản ra văn bản thuần (docx → pdf bằng LibreOffice headless, rồi `pdftotext`),
   tách từ, so bằng `difflib.SequenceMatcher` (Python chuẩn). Lấy cả phần bị xoá (chữ đỏ không thấy được phần xoá).
4. **Lập bảng phân loại:** mỗi dòng `trang – trước – sau – nguyên tắc`. Nguyên tắc lấy từ
   `cach-viet-van-ban-nam-nguyen-tac-loi-van-gui-co-quan-nha-nuoc` (5 nguyên tắc) hoặc
   `cach-viet-van-ban-the-thuc-van-ban-hanh-chinh-ndcp30-2020` (thể thức).
5. **Tổng hợp:** đếm số chỗ sửa theo nguyên tắc, chọn 3–5 ví dụ tiêu biểu. Chỗ sửa nào không thuộc nguyên tắc cũ
   → viết nguyên tắc mới (một câu, có lý do), không viết luật cho từng từ.
6. **Cập nhật skill:** thêm nguyên tắc/ví dụ mới vào skill tương ứng, tăng `metadata.version`. Bỏ tên người, tổ chức, sản phẩm thật.
7. **Báo người dùng:** vài dòng: họ sửa vì những nguyên tắc nào, nguyên tắc mới (nếu có), skill đã cập nhật ở đâu.

## Lưu ý

- Script đọc màu, so diff: tra `index.json` của repo Vault trước; chưa có thì viết ngắn theo các bước trên và lưu vào Vault, skill chỉ trỏ đường dẫn.
- Bản người duyệt sửa có thể đổi cả số liệu, tên dự án: không chép số liệu thật vào skill.
- Lần sửa tiếp theo của hồ sơ đó: lấy **bản của người duyệt** làm gốc, không sửa tiếp trên bản cũ của mình.

## Đầu ra

- Bảng phân loại (lưu trong ghi chú làm việc của việc đó, không đưa vào skill public).
- Skill nguyên tắc đã cập nhật.
