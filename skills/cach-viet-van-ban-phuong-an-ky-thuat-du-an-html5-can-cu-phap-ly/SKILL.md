---
name: cach-viet-van-ban-phuong-an-ky-thuat-du-an-html5-can-cu-phap-ly
description: >-
  Quy chuẩn soạn bản trình bày phương án kỹ thuật cho dự án công nghệ thông tin, chuyển đổi số bằng HTML5 tự chứa, in được khổ A4. Gồm khung 11 mục (sự cần thiết, căn cứ pháp lý, mục tiêu, kiến trúc, chức năng, dữ liệu, hạ tầng, an ninh mạng và dữ liệu cá nhân, kế hoạch, rủi ro, khái toán), danh mục căn cứ pháp lý tham khảo có ghi mức kiểm tra (tra cứu 18/12/2026), cách viết mục Căn cứ pháp lý với mã CC dẫn chiếu, phong cách trình bày 2 màu vàng + xanh, thư viện khối và 4 trang mẫu. Dùng khi người dùng muốn "soạn phương án kỹ thuật", "thuyết minh giải pháp", "bản trình bày dự án", "thiết kế cơ sở", "đề xuất giải pháp kỹ thuật", "căn cứ pháp lý cho dự án CNTT".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-viet-van-ban
  level: don-le
  summary: "[Đơn lẻ] Soạn bản trình bày phương án kỹ thuật dự án CNTT bằng HTML5 in A4: khung 11 mục, danh mục căn cứ pháp lý có mức kiểm tra, mã CC dẫn chiếu, 4 trang mẫu."
  keywords: "phương án kỹ thuật, thuyết minh dự án, thiết kế cơ sở, căn cứ pháp lý, dự án công nghệ thông tin, chuyển đổi số, nghị định 45/2026, luật chuyển đổi số, luật an ninh mạng 2025, html5, in a4"
  source: "Phong cách rút từ phân tích một tài liệu mẫu 8 trang A4 (bản gốc không đưa vào repo); danh mục pháp lý tra cứu ngày 18/12/2026"
---

# Soạn bản trình bày phương án kỹ thuật dự án bằng HTML5 in A4

Bản trình bày phương án kỹ thuật cho dự án CNTT, chuyển đổi số, theo phong cách gọn đẹp của skill
`cach-viet-van-ban-catalogue-san-pham-html5-in-a4` nhưng đổi mục đích: chứng minh phương án **đúng quy định, đo được, làm được**.
Phần **căn cứ pháp lý** là phần quan trọng nhất về nội dung.

## Tài liệu trong skill

| Tệp | Khi nào dùng |
|---|---|
| `assets/quy-chuan-trinh-bay-ban-phuong-an-ky-thuat-du-an-html5-mau-a4.html` | Luôn mở khi soạn: khung 11 mục, bảng căn cứ pháp lý tham khảo có nhãn kiểm tra và nguồn, CSS tokens (Phần 1), CSS khối `d-*` (Phần 2, có thêm `d-legal`, `d-ref`, `d-kv`, `d-steps`), bộ icon SVG, 4 trang A4 mẫu. |

## Khung nội dung (bám Điều 13 Nghị định 45/2026/NĐ-CP về thiết kế cơ sở, cần đối chiếu bản gốc)

Bìa trước → 1. Sự cần thiết → 2. Căn cứ pháp lý → 3. Mục tiêu, phạm vi, quy mô → 4. Kiến trúc tổng thể (tổng thể, logic, vật lý; tuân thủ khung kiến trúc số) → 5. Chức năng và yêu cầu phi chức năng (có sẵn sàng IPv6) → 6. Dữ liệu, kết nối, chia sẻ → 7. Hạ tầng và thiết bị → 8. An ninh mạng và dữ liệu cá nhân (cấp độ dự kiến) → 9. Kế hoạch triển khai → 10. Rủi ro và cách xử lý → 11. Khái toán (nếu cần) → Bìa sau (đơn vị lập, phiên bản, ngày kiểm danh mục căn cứ).
Độ dài 8–16 trang; chi tiết, bản vẽ, dự toán để phụ lục.

## Căn cứ pháp lý: quy tắc bắt buộc

1. **Luôn kiểm lại** từng văn bản trên nguồn chính thức (vbpl.vn, vanban.chinhphu.vn, congbao.chinhphu.vn) tại ngày lập. Danh mục trong file mẫu chỉ là điểm bắt đầu (tra cứu 18/12/2026).
2. Văn bản chưa kiểm được thì **nói rõ là chưa kiểm**; không bịa số hiệu, ngày, điều khoản.
3. Thứ tự: luật → nghị định → quyết định Thủ tướng → thông tư → văn bản bộ, tỉnh → văn bản chủ đầu tư.
4. Mỗi dòng: loại, số hiệu, ngày ban hành, cơ quan, trích yếu; kết thúc bằng dấu chấm phẩy.
5. Tách **Căn cứ pháp lý** (bắt buộc) và **Tài liệu tham khảo** (tiêu chuẩn, khung kiến trúc, hướng dẫn).
6. Gắn mã `CC-xx` / `TK-xx`, dẫn ở cuối câu trong các mục kỹ thuật bằng `<span class="d-ref">CC-05</span>`.
7. Chỉ dẫn điều, khoản đã đọc trong bản gốc. Cuối mục ghi "Danh mục kiểm tra trên vbpl.vn ngày …".
8. Ghi chú: danh mục là tham khảo, không phải tư vấn pháp lý; dự án vốn nhà nước nên để pháp chế chủ đầu tư xác nhận.

### Thay đổi lớn từ 2026 (tra cứu 18/12/2026)

- Luật Chuyển đổi số 148/2025/QH15 (11/12/2025, hiệu lực 01/7/2026) làm hết hiệu lực Luật CNTT 67/2006/QH11 (Điều 47, trừ chuyển tiếp). Đã đối chiếu Công báo, VBHN.
- Luật An ninh mạng 116/2025/QH15 (10/12/2025, hiệu lực 01/7/2026) thay Luật ANM 2018 và Luật ATTTM 2015; 5 cấp độ hệ thống. Nghị định hướng dẫn 327–333/2026/NĐ-CP ngày 19/8/2026 (nguồn thứ cấp), trong đó 331/2026 về bảo vệ hệ thống thông tin.
- Nghị định 45/2026/NĐ-CP (26/01/2026, hiệu lực 01/3/2026) thay Nghị định 73/2019/NĐ-CP theo bài phân tích (nguồn thứ cấp).
- Nghị định 356/2025/NĐ-CP thay Nghị định 13/2023/NĐ-CP từ 01/01/2026 (nguồn thứ cấp); Luật BVDLCN 91/2025/QH15 hiệu lực 01/01/2026.
- Luật Giao dịch điện tử 20/2023/QH15 sửa tiếp bởi Luật 20/2026/QH16, hiệu lực 01/3/2027 (đã đối chiếu VBHN 154/VBHN-VPQH).
- Thông tư mang ký hiệu BTTTT: kiểm từng cái, đầu mối nay là Bộ Khoa học và Công nghệ.

Skill liên quan trong repo: `cach-viet-van-ban-the-thuc-van-ban-hanh-chinh-ndcp30-2020` (tờ trình, công văn gửi kèm phương án), `cach-viet-van-ban-quy-trinh-ho-so-de-xuat-gui-co-quan-nha-nuoc`.

Bảng đầy đủ 20 văn bản, nhãn kiểm tra và đường dẫn nguồn: xem mục `#can-cu` trong file mẫu.

## Giọng văn

- Câu khẳng định có chủ thể; tránh "sẽ", "có thể", "nhằm góp phần" khi mô tả phương án.
- Mỗi yêu cầu đo được (người dùng đồng thời, thời gian phản hồi, thời gian khôi phục…).
- Mỗi yêu cầu có căn cứ (mã CC) hoặc nguồn khảo sát; không có thì ghi là đề xuất của đơn vị lập.
- Tiêu đề là cụm danh từ có số; số liệu hiện trạng có nguồn và năm.

## Quy trình

1. Thu thập đầu vào: chủ trương, nhiệm vụ, hiện trạng có số liệu, yêu cầu, nguồn vốn. Chỗ thiếu ghi `[...]`, không bịa.
2. Lập danh mục căn cứ: lấy từ file mẫu, tra lại từng dòng (web search + mở văn bản trên nguồn nhà nước), ghi nhãn đã đối chiếu / nguồn thứ cấp / chưa kiểm được.
3. Dàn ý theo khung 11 mục; mỗi mục một khối thị giác.
4. Tạo file HTML: chép `<style>` Phần 1 + Phần 2 và khối `<svg>` icon; mỗi trang một `<section class="d-page">`.
5. Xuất PDF: Chrome → In → A4, lề Không, bật Đồ họa nền (hoặc Playwright `page.pdf({format:'A4',printBackground:true,preferCSSPageSize:true})`).

## Checklist

- [ ] Mọi văn bản trong mục 2 còn hiệu lực tại ngày lập, có ngày kiểm.
- [ ] Mọi mã CC/TK trong thân bài có trong bảng căn cứ, và ngược lại.
- [ ] Không dẫn Luật CNTT 2006, Luật ATTTM 2015, NĐ 73/2019, NĐ 13/2023 cho phương án lập sau ngày các văn bản này hết hiệu lực (trừ chuyển tiếp có ghi rõ).
- [ ] Yêu cầu phi chức năng có con số; có cấp độ hệ thống dự kiến.
- [ ] Mỗi `.d-page` vừa 1 tờ A4; trên màn hình < 840px về 1 cột.
- [ ] Dữ liệu mẫu, không có thông tin cá nhân thật trong ví dụ.
