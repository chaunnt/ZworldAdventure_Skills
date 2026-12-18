---
name: cach-tra-cuu-thong-tin-email-co-quan-nha-nuoc-34-tinh
description: Tìm email, số điện thoại liên hệ công khai của một loại cơ quan nhà nước ở cả 34 tỉnh, thành (vd Phòng CSGT, Công an tỉnh, Sở) từ máy chủ ngoài Việt Nam. Dùng khi cần lập bảng liên hệ theo tỉnh có nguồn và ngày đọc.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-tra-cuu-thong-tin
  level: don-le
  summary: "[Đơn lẻ] Lập bảng email/SĐT cơ quan nhà nước 34 tỉnh: tìm danh sách tổng hợp trước, đọc footer cổng bằng WebFetch, chia 4 nhóm tỉnh chạy song song, ghi nguồn."
  keywords: "email cơ quan nhà nước, 34 tỉnh, PC08, phòng CSGT, công an tỉnh, footer, đường dây nóng"
---

# Tìm email, điện thoại cơ quan nhà nước 34 tỉnh, thành

Bài học từ lần lập bảng email Phòng CSGT (PC08) 34 tỉnh (12/2026). Kết quả thật để ở kho data private, mục `05_tham-chieu/co-quan-nha-nuoc/`; xem kho đó trước, có rồi thì không tìm lại.

## Danh sách 34 đơn vị (từ 01/7/2025)

6 TP: Hà Nội, Huế, Hải Phòng, Đà Nẵng, TP.HCM, Cần Thơ. 28 tỉnh: Lai Châu, Điện Biên, Sơn La, Lạng Sơn, Quảng Ninh, Thanh Hóa, Nghệ An, Hà Tĩnh, Cao Bằng, Tuyên Quang, Lào Cai, Thái Nguyên, Phú Thọ, Bắc Ninh, Hưng Yên, Ninh Bình, Quảng Trị, Quảng Ngãi, Gia Lai, Khánh Hòa, Lâm Đồng, Đắk Lắk, Đồng Nai, Tây Ninh, Vĩnh Long, Đồng Tháp, Cà Mau, An Giang.

## Các bước

1. **Tìm danh sách tổng hợp trước** (1 bài báo/bộ ngành công bố cho cả 34 tỉnh). Vd số đường dây nóng Trưởng phòng CSGT 34 tỉnh được Cục CSGT công bố 26/7/2025, báo lớn đều đăng lại. Một bài như vậy lấp đầy cột điện thoại ngay.
2. **Email ít khi có trong danh sách tổng hợp** → đọc từng cổng:
   - `curl` tới `*.gov.vn` thường bị proxy chặn; trình duyệt cloud (IP nước ngoài) bị timeout nhiều cổng. Dùng **WebSearch rồi WebFetch URL có trong kết quả**, hỏi "trích nguyên văn footer: email, điện thoại, địa chỉ".
   - Trang con bất kỳ của cổng đều có footer; trang "Liên hệ", "Đường dây nóng", "Giới thiệu" hay có email hơn trang chủ.
   - Cổng chạy JavaScript hoặc chặn robots thì WebFetch không đọc được; ghi "chưa tìm thấy", đừng đoán theo mẫu `congan@<tinh>.gov.vn`.
3. **Chia 4 nhóm tỉnh** (Bắc 1, Bắc 2, Trung, Nam), mỗi nhóm một agent con chạy song song, trả JSON cùng một khuôn. Mỗi tỉnh tối đa 4-5 lượt tìm.
4. **Phân loại email**: riêng đơn vị (vd PC08) / chung cơ quan / ban biên tập cổng / hộp phản ánh / khác. Bỏ gmail cá nhân của người làm web; bỏ email của phòng khác (vd An ninh mạng) vì không phù hợp.
5. **Kiểm tra bẫy**: chữ hiển thị khác link `mailto` (có tỉnh sau sáp nhập còn trỏ về tỉnh cũ) → ghi chú "kiểm tra trước khi gửi". Nguồn bên thứ ba (trang luật) có thể là thông tin trước sáp nhập.
6. **Lưu kết quả**: CSV (utf-8-sig để mở Excel), JSON, MD; mỗi dòng có nguồn URL, loại nguồn, ngày đọc. Lưu vào kho data private theo skill `cach-quan-ly-du-lieu-nhap-bo-du-lieu-vao-kho-kem-readme-chi-muc`.

## Kết quả lần đầu để ước lượng

Email riêng Phòng CSGT gần như không công khai (chỉ 1/34 thấy được); email chung của Công an tỉnh tìm được khoảng 1/2 số tỉnh; số đường dây nóng có đủ 34/34 từ danh sách tổng hợp. Phần còn thiếu cần người dùng mở cổng bằng trình duyệt trong nước.
