---
name: cach-lap-trinh-beds24-sua-phong-va-gia-co-dinh-khuyen-mai
description: Sửa thông tin phòng đã có và tạo / sửa giá cố định, khuyến mãi theo khoảng ngày trên Beds24 qua wrapper API của connector Dịch vụ công (credentialHash), và giới hạn của Beds24 API V2 với khuyến mãi riêng của sàn OTA. Dùng khi cần đổi giá thấp nhất, số phòng, số khách, phí dọn phòng, hoặc tạo chương trình giảm giá theo số đêm, đặt sớm, phút chót, bật/tắt theo sàn. Đọc cùng skill cach-lap-trinh-wrapper-beds24-invite-code-lich-gia-ton-kho.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Beds24: sửa phòng đã có (POST /properties, bắt buộc roomId), giá cố định / khuyến mãi (/inventory/fixedPrices), dryRun; khuyến mãi OTA không có API."
  keywords: "Beds24, POST /properties, roomTypes, fixedPrices, khuyến mãi, discounts, refererDiscounts, rate code, Genius, Visibility Booster, dryRun, credentialHash"
---

# Sửa phòng và giá cố định / khuyến mãi Beds24

Kết nối và token: xem `cach-lap-trinh-wrapper-beds24-invite-code-lich-gia-ton-kho`. Invite code phải có thêm quyền `write:properties` nếu cần sửa phòng (quyền không đổi được sau khi tạo code).

## API của wrapper

| API | Việc |
|---|---|
| `POST /Beds24/user/updateRoomInfoBeds24` | Sửa phòng đã có: name, roomType, qty, minPrice, rackRate, maxPeople, maxAdult, maxChildren, minStay, maxStay, cleaningFee, securityDeposit, taxPercentage. Bắt buộc `propertyId` + `roomId`. |
| `POST /Beds24/user/getFixedPriceListBeds24` | Danh sách giá cố định / khuyến mãi, kèm rate code theo sàn. |
| `POST /Beds24/user/updateFixedPriceBeds24` | Có `id` = sửa; không `id` = tạo mới (cần roomId, name, firstNight, lastNight). |

Cả hai API ghi **mặc định `dryRun=true`**: cho người dùng xem `requestBody` rồi mới gọi `dryRun=false`.

## Beds24 API V2 phía sau

- Sửa phòng: `POST /properties` body `[{ id: <propertyId>, roomTypes: [{ id: <roomId>, ... }] }]`. **Phần tử roomTypes không có `id` thì Beds24 tạo phòng mới**: wrapper chặn trường hợp này. Endpoint đang beta. `maxAdult`, `maxChildren` không được lớn hơn `maxPeople`. Sửa xong thì xoá cache danh sách property.
- Giá cố định: `GET/POST /inventory/fixedPrices`, tối đa 100 mỗi phòng. Trường hay dùng: `firstNight`, `lastNight`, `roomPrice` + `roomPriceEnable`, `minNights`, `maxNights`, `minAdvance` / `maxAdvance` (đặt sớm / phút chót), `discounts[]` (index 1-8: nights, percent, perNight, onceOff, priceCap), `refererDiscounts[]` (index 1-4: code, percent...), `channels.<sàn>.enabled` / `rateCode`, `strategy` (default, noLowerPriceOrShorterStays, noOtherPrices).
- Response ghi: HTTP 201, mảng `{ success, new, modified, errors, warnings }` theo từng phần tử: đọc từng phần tử.
- Theo một tài liệu dùng thật: price rule (rate plan) chỉ sửa được cái đã có, không tạo mới qua API.
- Voucher (`discountVouchers`, `oneTimeVouchers` trên property) chỉ áp dụng cho trang đặt phòng của Beds24.

## Giới hạn

Khuyến mãi riêng của sàn (Genius, Visibility Booster của Booking.com, chương trình của Agoda...) **không có trong Beds24 API**. Phải chỉnh trên trang quản lý của từng sàn; điều khoản sàn thường cấm tự động hoá trang đó.

## Ví dụ (dữ liệu giả)

```json
{ "credentialHash": "<hash>", "dryRun": true,
  "fixedPriceList": [ { "roomId": 111111, "name": "Uu dai o dai", "firstNight": "2027-02-01", "lastNight": "2027-02-28",
    "roomPrice": 650000, "roomPriceEnable": true, "discounts": [ { "index": 1, "nights": 3, "percent": 10 } ],
    "channels": { "booking": { "enabled": false } } } ] }
```
