---
name: ghe-hang-ngay-nguoi-dong-hanh
description: Việc nhỏ — lần ghé hằng ngày cho mỗi khách đang chạy: đọc hồ sơ và hộp thư, kiểm tra an toàn, quyết định có gửi không, gửi, ghi nhật ký, push. Dùng trong lịch tự động.
---

# Ghé hằng ngày (mỗi khách đang chạy)

1. **Đọc hồ sơ**: file khách (cung, la bàn tuần hiện tại, mức an toàn, nhật ký). Không đọc được → push lỗi, bỏ qua khách này, không gửi gì.
2. **Đọc hộp thư**:
   - Thư khách gửi tới trong 21 ngày (`outlook_email_search` sender = địa chỉ khách, `afterDateTime`), đọc bằng `read_resource`.
   - Thư đã gửi khách trong 21 ngày (`recipient` = địa chỉ khách) → biết lần gửi gần nhất, tránh lặp ý.
   - Lưu ý: kết quả tìm có thể không theo thứ tự ngày; khi cần kiểm tra "có thư mới không" thì tìm thêm với `afterDateTime` = thời điểm gửi thư gần nhất.
3. **An toàn trước tiên** → skill `04_...`. Nguy hiểm thì làm theo đó, bỏ các bước dưới.
4. **Quyết định**:
   - Hôm nay đã gửi khách này rồi → không gửi nữa (trừ thư an toàn).
   - Có thư khách chưa được đáp → đáp trong luồng đó.
   - Khách im → mở luồng mới, ngắn hơn.
5. **Viết** theo skill `02_...`, **gửi** theo skill `06_...`.
6. **Ghi nhật ký** một dòng vào file khách. KHÔNG ghi nội dung khách kể.

```
| 06/01/2027 | Có | Đáp thư trong luồng "Giờ tan làm" (một câu hỏi) | Tuần 1 | Có (trả lời một dòng tối 05/01) |
| 07/01/2027 | Có | Luồng mới, một câu hỏi dễ, "Thứ Năm" | Tuần 1 | Không |
```

7. **Push** (sau khi xử lý hết khách): một dòng tổng, ví dụ "Hôm nay nhắn 6/7 khách; 1 khách ở mức theo dõi". Có mức bất thường/nguy hiểm → nói ngay dòng đầu.

## Lỗi hay gặp

- Gửi hai thư một ngày vì không kiểm tra Sent Items trước → luôn kiểm tra.
- Đáp vào luồng cũ của chính mình khi khách chưa trả lời → mở luồng mới.
- Ghi tóm tắt lời khách vào nhật ký → cấm.
