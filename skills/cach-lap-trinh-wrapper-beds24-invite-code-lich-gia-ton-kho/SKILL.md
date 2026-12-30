---
name: cach-lap-trinh-wrapper-beds24-invite-code-lich-gia-ton-kho
description: Kết nối Beds24 (channel manager cho homestay, khách sạn nhỏ) qua wrapper API của connector Dịch vụ công bằng invite code và credentialHash, đọc property / phòng / rate plan, đọc và ghi lịch giá, tồn kho, số đêm tối thiểu, chặn nhận-trả phòng, đọc booking; và cách module Beds24 trong backend gọi Beds24 API V2 (token, hàng đợi tuần tự, credit). Dùng khi cần xem hay chỉnh giá phòng trên Beds24, làm tính năng tối ưu giá động, hoặc khi sửa module Beds24 của connector.
license: Xem LICENSE ở thư mục gốc repo
metadata:
  version: "1.0.0"
  language: vi
  category: cach-lap-trinh
  level: don-le
  summary: "[Đơn lẻ] Beds24 qua wrapper Dịch vụ công: invite code đổi refresh token, token tự làm mới, hàng đợi theo credit, ghi lịch giá có dryRun."
  keywords: "Beds24, channel manager, invite code, refreshToken, authentication/setup, inventory/rooms/calendar, price1, numAvail, minStay, noCheckIn, CTA, CTD, credit 5 phút, rate limit, OTA, homestay, revenue management, credentialHash"
---

# Beds24 qua wrapper Dịch vụ công

## Dùng qua connector (agent)

1. `search_api("Beds24")` → `get_api_schema` của API cần dùng.
2. Chưa có `credentialHash` → làm theo `cach-to-chuc-cong-viec-ket-noi-tai-khoan-qua-credential-hash` với `moduleName="Beds24"`. Form có 2 ô: **tên tài khoản tự đặt** (làm khoá, giữ hash khi nhập lại) và **invite code**. Không hỏi invite code trong chat.
   - Chủ nhà tạo code ở Beds24: Settings > Marketplace > API > Generate Invite Code, chọn quyền `read:properties`, `read:inventory`, `write:inventory`, `read:bookings`. Không cần `bookings-personal`.
   - Code **dùng 1 lần, hết hạn 24 giờ**, quyền **không đổi được** sau khi tạo: thiếu quyền thì tạo code mới, nhập lại form cùng tên tài khoản.
3. Gọi đầu tiên `POST /Beds24/user/getConnectionStatusBeds24` để xem quyền (scopes) và credit còn lại.
4. API: `getPropertyListBeds24` (cache 6 giờ, `forceRefresh`), `getRoomCalendarBeds24`, `updateRoomCalendarBeds24`, `getRoomAvailabilityBeds24`, `getBookingListBeds24`.
5. **Ghi giá mặc định `dryRun=true`** (chỉ trả payload). Cho người dùng xem đúng phòng, ngày, giá rồi mới gọi lại `dryRun=false`: ghi thật là đổi giá bán trên mọi sàn đã kết nối.
6. Lỗi: `BEDS24_RATE_LIMITED` → chờ `retryAfterSeconds`; `BEDS24_PERMISSION_DENIED` → thiếu quyền, tạo code mới; `BEDS24_SAVED_CREDENTIAL_REJECTED` → refresh token chết, tạo code mới. Làm theo `agentGuideline`.

## Beds24 API V2 (cho người lập trình)

Host `https://beds24.com/api/v2`. Header xác thực `token: <access token>`.

| Việc | Request | Ghi chú |
|---|---|---|
| Đổi invite code | `GET /authentication/setup`, header `code`, `deviceName` | Trả `token`, `expiresIn` (86400), `refreshToken`. Wiki có chỗ ghi POST nhưng swagger và cuộc gọi thật là **GET + header**. |
| Làm mới token | `GET /authentication/token`, header `refreshToken` | Trả `token`, `expiresIn`. Refresh token **không đổi**, chết nếu 30 ngày không dùng. |
| Thông tin token | `GET /authentication/details` | `token.ownerId`, `token.scopes`. |
| Property | `GET /properties?includeAllRooms=true&includePriceRules=true&includeOffers=true` | Phòng nằm ở `roomTypes[]`, rate plan ở `priceRules[]` (id 1-16 = slot giá, `priceLinking`). |
| Đọc lịch | `GET /inventory/rooms/calendar?startDate&endDate&roomId=..&roomId=..&includePrices=true...` | Không có `includeX` thì `calendar` rỗng. Không trả ngày đã qua. Mảng query viết lặp tên. |
| Ghi lịch | `POST /inventory/rooms/calendar` body `[{ roomId, calendar: [{ from, to, price1..price16, numAvail, minStay, maxStay, multiplier, override }] }]` | Trả HTTP 201, mảng `{ success, errors, warnings }` theo từng phòng: phải đọc từng phần tử, không tin HTTP status. `null` = xoá giá trị. |
| Booking | `GET /bookings?status=..&modifiedFrom=..` | Có tên, email, SĐT khách: wrapper chỉ trả trường lưu trú và tiền. |

Đối chiếu tên V1: `setRoomDates` / `setRates` = POST calendar; CTA / CTD = `override: noCheckIn / noCheckOut / noCheckInOrCheckOut`; `setRateLinks` **không có ở V2** (hệ số giá theo sàn chỉnh trong Channel Manager, API không trả giá theo sàn); webhook booking **không tạo được qua API V2**, cấu hình tay ở Settings > Properties > Access > Booking Webhook (payload `{ timeStamp, booking: { id, propertyId, roomId, ... } }`, không có chữ ký: dùng secret trong URL).

## Bẫy đã gặp

- **Credit theo tài khoản Beds24**, mặc định 100 credit / 5 phút, mọi token của cùng tài khoản dùng chung. Vượt là khoá tới hết 5 phút. Header: `X-FiveMinCreditLimit-Remaining`, `X-FiveMinCreditLimit-ResetsIn`, `X-RequestCost` (wiki có chỗ ghi `x-five-min-limit-*`: đọc cả hai).
- Vì vậy mọi request (kể cả lấy token) đi qua **hàng đợi tuần tự** theo `ownerId`; còn ≤ 5 credit thì request sau chờ tới reset, chờ quá 30 giây thì trả lỗi kèm thời gian chờ thay vì treo request.
- Token 24 giờ: làm mới khi còn dưới 12 giờ hoặc đã hết hạn. Làm mới trước hạn lỗi mạng thì dùng tiếp token cũ. Gộp các lần làm mới đồng thời (single-flight) để không tốn credit.
- Invite code dùng 1 lần nên form phải đổi code **ngay khi lưu** và lưu refresh token thay cho code (trả `credentialValuesPatch` với `inviteCode: ""`). Lưu form lúc Beds24 lỗi mạng thì giữ code để lần gọi đầu đổi tiếp.
- Bản sao swagger "API V2" có trong một số repo công khai trên GitHub (tìm `beds24 apiV2.yaml`); trang api.beds24.com/v2 chặn robot, wiki đọc được.

## Vị trí code trong backend connector

`ThirdParty/Beds24/Beds24API.js` (HTTP, đổi lỗi), `ThirdParty/Beds24/Beds24RequestQueue.js` (hàng đợi + credit), `API/Beds24/Beds24Functions.js` (token qua `CredentialVaultAutoLogin.runWithSavedCredential`, cache, lọc booking), `API/Beds24/Beds24Constants.js` (`BEDS24_CREDENTIAL_FORM_CONFIG`), verifier `Beds24` trong `API/CredentialVault/CredentialVaultLoginVerifier.js`. Test dựng server Beds24 giả: `API/Beds24/test/Beds24Functions.spec.js`.

## Ví dụ (dữ liệu giả)

```json
{ "credentialHash": "<hash>", "dryRun": true,
  "roomCalendarList": [ { "roomId": 111111, "calendar": [ { "from": "2027-01-10", "to": "2027-01-11", "price1": 820000, "minStay": 2, "override": "noCheckIn" } ] } ] }
```
