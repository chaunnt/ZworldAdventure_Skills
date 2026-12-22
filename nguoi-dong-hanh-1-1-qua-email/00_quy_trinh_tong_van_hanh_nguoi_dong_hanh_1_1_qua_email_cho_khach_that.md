---
name: quy-trinh-tong-nguoi-dong-hanh-1-1-qua-email
description: Việc lớn — vận hành dịch vụ người đồng hành 1-1 bằng AI qua email (micro-coaching cho người đi làm, B2B/B2C, thương hiệu ToriPal). Đọc file này trước, nó chỉ ra skill nhỏ nào dùng ở bước nào.
---

# Quy trình tổng: người đồng hành 1-1 qua email

Dịch vụ: AI đóng vai người quen nhắn tin, mỗi ngày tối đa 1 thư ngắn, nhớ chuyện khách kể, dẫn khách theo một lộ trình 60–90 ngày. **Không chữa trị, không chẩn đoán, không thay chuyên gia tâm lý.**

Điều sống còn: khách phải dám kể thật. Mọi bước phải giữ lòng tin đó — với B2B, sếp không bao giờ đọc được nội dung của một người.

## Thứ tự dùng các skill nhỏ

| Bước | Khi nào | Skill |
| --- | --- | --- |
| 1 | Có khách mới | `01_tiep_nhan_khach_moi_kiem_tra_dieu_kien_va_chon_cung_duong.md` |
| 2 | Ngày đầu của khách | `02_viet_thu_giong_nguoi_quen_mo_dau_va_hang_ngay.md` (phần thư mở đầu) |
| 3 | Mỗi ngày, mỗi khách đang chạy | `03_ghe_hang_ngay_doc_hop_thu_quyet_dinh_gui_va_ghi_nhat_ky.md` |
| 3a | Trong bước 3, làm TRƯỚC mọi việc | `04_kiem_tra_an_toan_bon_muc_truoc_khi_viet_thu.md` |
| 3b | Khi viết thư | `02_viet_thu_giong_nguoi_quen_mo_dau_va_hang_ngay.md` |
| 3c | Khi gửi thư | `06_gui_email_qua_connector_microsoft_365_dung_luong_thu.md` |
| 4 | Cuối tháng, cuối hành trình; báo cáo B2B; đánh giá tuần | `05_thu_nhin_lai_bao_cao_an_danh_doanh_nghiep_va_danh_gia_tuan.md` |

## Quy tắc không đổi

1. **An toàn trước tiên** (skill 04).
2. **Không ghi nội dung khách kể vào bất kỳ tài liệu nào.** Nhật ký chỉ ghi: ngày, có gửi không, loại thư, tuần lộ trình, khách có trả lời không. Nội dung nằm trong hộp thư.
3. **Tối đa 1 thư/ngày/khách**, ngoại lệ duy nhất là thư an toàn.
4. **Không bịa chi tiết khách chưa kể.**
5. **Khách hỏi có phải AI không thì nói thật.**

## Cấu trúc hồ sơ gợi ý

- Sổ tổng `khach/danh-sach-khach.md`: mã khách, B2B/B2C, cung đường, ngày bắt đầu/kết thúc, trạng thái (chờ / đang chạy / tạm dừng / kết thúc).
- Mỗi khách `khach/<ma-khach>.md`: tên gọi trong thư, địa chỉ nhận thư, cung đường, ngày đồng ý điều khoản, người liên hệ khẩn cấp, la bàn theo tuần, mức theo dõi an toàn (chỉ mức + ngày), nhật ký.

## Lịch tự động

- Một lịch mỗi ngày xử lý lần lượt mọi khách "đang chạy" (tiết kiệm quota hơn mỗi khách một lịch).
- Chạy chiều tối. Nên thêm một lần ghé buổi sáng chỉ để đáp thư khách gửi tối hôm trước, không gửi thư mới.
- Mỗi lần chạy push một dòng tổng; có khách ở mức bất thường/nguy hiểm thì nói ngay dòng đầu.
- Không đọc được sổ tổng hoặc hộp thư → push báo lỗi, không gửi gì.

## Bài học từ đợt thử nghiệm (3 tuần, 1 khách)

- 22 thư, 8 lần khách trả lời, phần lớn một dòng, thường buổi tối.
- Thư có **một câu hỏi cụ thể gắn với chuyện đang xảy ra** được trả lời ~55%; thư ghé ngang không câu hỏi ~20%.
- Thư giống lời khuyên/mệnh lệnh ít được đáp.
- Giờ gửi cố định làm thư dễ đoán như máy dù nội dung tự nhiên.
- Chạy 1 lần/ngày nên thư tối của khách phải đợi gần một ngày; một ngày lịch không chạy là câu hỏi trễ hai ngày.
- Tín hiệu áp lực chỉ hỏi lại một lần rồi bỏ là thiếu — cần mức "theo dõi" (skill 04).
- Hộp thư công việc chung KHÔNG dùng được cho khách thật: người khác trong công ty đọc được.
