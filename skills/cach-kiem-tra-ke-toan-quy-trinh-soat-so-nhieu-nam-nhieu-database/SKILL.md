---
name: cach-kiem-tra-ke-toan-quy-trinh-soat-so-nhieu-nam-nhieu-database
description: Quy trình soát sổ sách kế toán nhiều năm khi dữ liệu bị chia thành nhiều database (sổ theo năm, sổ lưu trữ, sổ chính). Chạy thử một khoảng nhỏ trước, rồi chia thành các phiên theo lịch (mỗi năm một phiên), ghi tiến độ vào một tài liệu chung, đối chiếu số dư cuối kỳ năm trước với đầu kỳ năm sau giữa các sổ, truy tới tháng có vấn đề, và phiên cuối chốt báo cáo rủi ro thuế, kế toán. Dùng khi người dùng yêu cầu "báo cáo kế toán từng năm", "đánh giá rủi ro thuế", "kiểm tra chênh lệch số liệu", "dữ liệu bị phân mảnh nhiều database", "truy rõ tháng nào".
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-kiem-tra-ke-toan
  level: quy-trinh
  uses: "cach-kiem-tra-ke-toan-lay-so-lieu-misa-qua-connector-dvc, cach-to-chuc-cong-viec-chia-nho-viec-va-ghi-kinh-nghiem-skill"
  summary: "[Quy trình] Soát sổ kế toán nhiều năm, nhiều database: chạy thử nhỏ, chia phiên theo lịch, đối chiếu đầu/cuối kỳ liên sổ, truy tới tháng, chốt báo cáo rủi ro."
  keywords: "soát sổ kế toán, rủi ro thuế, nhiều database, đối chiếu số dư, tồn quỹ tiền mặt, báo cáo từng năm"
---

# Soát sổ sách nhiều năm khi dữ liệu nằm ở nhiều database

## 1. Chạy thử trước (một phiên, ngắn)

1. Liệt kê mọi database của công ty: tên, ngày tạo, `last_active`. Đánh dấu sổ chính, sổ theo năm và sổ "lưu trữ".
2. Với từng sổ, lấy số dư cuối gồm tiền mặt, tiền gửi, phải thu, phải trả, nợ quá hạn và top khách. Cách lấy theo skill `cach-kiem-tra-ke-toan-lay-so-lieu-misa-qua-connector-dvc`.
3. Từ đó lập danh sách **nghi vấn N1, N2…** để các phiên sau truy tới tháng.
4. Kiểm tra API có lấy được số **theo kỳ** của năm cũ không. Không lấy được thì dừng, báo người dùng, đề xuất bổ sung API.
5. Người dùng đã chọn nguồn (connector, trình duyệt, hay file xuất) thì giữ đúng nguồn đó. Không tự đổi sang trình duyệt.

## 2. Chia phiên theo lịch

- Mỗi phiên làm một năm, hoặc nửa năm nếu năm đó nặng. Phiên cuối là phiên **chốt**.
- Đặt lịch vào các khung quota còn trống của người dùng, xem lịch hiện có trước khi đặt. Phiên chỉ dùng connector thì chạy trên cloud, không cần máy người dùng.
- Mọi phiên đọc và ghi **một tài liệu chung** gồm: danh sách database, cách gọi API đã chạy được, nghi vấn, kết quả từng năm, bảng lịch có trạng thái, nhật ký.
- Phiên nào dở dang thì ghi "dở dang: còn …". Phiên sau làm phần dở trước.
- Tài liệu chung có thể chứa lệnh dừng, ví dụ khi người dùng đổi hướng làm. Mọi phiên phải đọc tài liệu trước khi làm.
- Cuối mỗi phiên, chọn lại sổ chính để những người dùng connector sau không đọc nhầm sổ.

## 3. Việc của mỗi phiên năm

- Lấy số đủ 12 tháng. Lưu số thô vào file JSON, tổng hợp bằng script (tool Vault `api-mcp/misa_dashboard_tong_hop_bang_so_lieu_theo_thang_tu_json_connector.py`).
- Bảng tháng gồm doanh thu, chi phí, lãi/lỗ, thu chi tiền mặt và ngân hàng, tồn quỹ, phải thu, phải trả.
- Mỗi điểm bất thường phải ghi **tháng** và số tiền.

## 4. Checklist điểm bất thường và rủi ro

| Dấu hiệu | Vì sao đáng lo |
|---|---|
| Tồn quỹ tiền mặt lớn hoặc tăng vọt trong khi thu chi chủ yếu qua ngân hàng | Thường bị nghi "quỹ ảo" do hạch toán chi phí hoặc vốn góp bằng tiền mặt không có thật |
| Quỹ tiền mặt âm | Sai sót ghi sổ hoặc thiếu chứng từ |
| Chi tiền mặt lớn | Có ngưỡng thanh toán không dùng tiền mặt mới được khấu trừ thuế GTGT và tính chi phí được trừ; ngưỡng thay đổi theo thời kỳ, phải tra văn bản hiện hành |
| Số dư cuối năm N ≠ đầu kỳ năm N+1 ở sổ khác | Kết chuyển sai hoặc thiếu, nhất là khi tách sổ |
| Công nợ của một khách biến mất giữa hai sổ | Có thể bị bỏ sót khi chuyển sổ, hoặc đã thu mà không có chứng từ |
| Mã khách khác nhau giữa các sổ | Đối chiếu nhầm người, cộng sai công nợ |
| Phải thu hoặc phải trả dư sai chiều, kéo dài | Khách trả trước chưa xuất hoá đơn, hoặc hạch toán sai |
| Doanh thu tháng âm, lỗ nhiều tháng liên tiếp, thuế GTGT đầu vào dư lớn kéo dài | Dễ bị cơ quan thuế chú ý |
| Số dư đứng yên nhiều tháng | Sổ chưa được ghi, hoặc đang đọc nhầm sổ |
| Sổ "lưu trữ" có số giống hệt sổ khác | Là bản sao; xác nhận rồi loại khỏi phần tổng hợp |

## 5. Phiên chốt

- Bổ sung phần dở nhỏ. Nếu thiếu cả một năm thì không chốt.
- Tra quy định hiện hành từ nguồn chính thống: ngưỡng tiền mặt, thời hạn quyết toán, mức phạt.
- Viết báo cáo gồm:
  - Tóm tắt và 5 rủi ro lớn nhất.
  - **Mỗi năm một mục riêng**, có rủi ro thuế và rủi ro kế toán chấm mức Cao/Trung bình/Thấp.
  - Bảng đối chiếu liên sổ.
  - Kết luận cho từng nghi vấn.
  - Câu hỏi cho kế toán.
  - Giới hạn: không thay ý kiến chuyên môn kế toán hay thuế.
- Đọc lại và đối chiếu từng con số với tài liệu chung.
- Ghi kinh nghiệm mới vào các skill này và tool Vault.
