# SKILL: cach-lap-trinh-them-api-advanceuser-gioi-han-du-lieu-theo-tram

> Tệp này gộp toàn bộ skill thành một tài liệu duy nhất để dùng với ChatGPT, Gemini hoặc model bất kỳ.
> Hãy làm theo phần HƯỚNG DẪN CHÍNH; các phần TÀI LIỆU KÈM THEO là tài liệu tra cứu được nhắc tới trong hướng dẫn.
> Nguồn: https://github.com/chaunnt/ZworldAdventure_Skills/tree/main/skills/cach-lap-trinh-them-api-advanceuser-gioi-han-du-lieu-theo-tram

**Mô tả / khi nào dùng:** Thêm API vai trò advanceUser (người dùng của một trạm/đơn vị) vào backend Node.js Hapi + Joi + knex chia tầng route/manager/resourceAccess, chỉ cho đọc ghi dữ liệu của trạm đang đăng nhập; kèm thêm cột stationId cho bảng cũ và điền lại dữ liệu. Dùng khi được yêu cầu "thêm API advanceUser", "CRUD cho trạm", "chỉ hiển thị theo stationId".

---

## HƯỚNG DẪN CHÍNH (SKILL.md)

# Thêm API advanceUser giới hạn dữ liệu theo trạm

## Trước khi code

1. Đọc quy ước riêng của repo trước: `CLAUDE.md`, `AGENTS.md`, `.copilot/instructions/`, `.github/instructions/`. Thường có quy ước bắt buộc về thứ tự tầng, tên hàm, export theo alphabet, không query DB ngoài resourceAccess.
2. Tìm 1-2 module đã có API advanceUser (`grep -rn "advanceUser" API --include=index.js`) để chép đúng kiểu auth đang dùng, vd:
   ```js
   pre: [{ method: CommonFunctions.verifyApiKeyOrAdvanceUserToken }],
   auth: { mode: 'optional', strategy: 'jwt' },
   ```
3. Kiểm tra bảng đã có cột trạm chưa. Chú ý tên cột có thể khác nhau giữa bảng (`stationId`) và token người dùng (`req.currentUser.stationsId`).

## Quy tắc khi viết manager

- Lấy trạm từ token, không nhận từ payload: hàm private `_getAdvanceUserStationId(req)` ném `MISSING_AUTHORITY` nếu thiếu.
- getList / lịch sử: gán đè `filter.stationId = stationId` sau khi đọc filter người dùng gửi.
- getDetail / update / delete: hàm private `_findActive...(id, stationId)` ném `RECORD_NOT_FOUND` khi bản ghi thuộc trạm khác (không báo "không có quyền" để khỏi lộ id tồn tại).
- insert: gán `stationId` từ token; trường người tạo mặc định là `req.currentUser.appUserId`.
- Schema Joi của advanceUser KHÔNG có field `stationId`, để Joi chặn từ route.
- Logic trùng giữa API staff và advanceUser (kiểm tra mã trùng, xoá mềm...) tách thành hàm private dùng chung, API staff gọi lại hàm đó.

## Thêm cột cho bảng cũ (knex, MySQL)

Trong `migrateTable()` của resourceAccess:

```js
const hasCol = await DB.schema.hasColumn(tableName, 'stationId');
if (!hasCol) {
  await DB.schema.alterTable(tableName, t => { t.integer('stationId').nullable(); t.index('stationId'); });
  // điền lại dữ liệu cũ từ bảng cha
  await DB.raw(`UPDATE ${tableName} c JOIN ParentTable p ON c.parentId = p.parentId SET c.stationId = p.stationId`);
}
```

Thêm cột vào cả `createTable()` cho môi trường mới. Bảng log/activity nên copy `stationId` từ bản ghi cha ngay lúc ghi log để lọc nhanh, khỏi join.

## Kiểm tra nhanh khi không có DB

Viết script ngoài repo, nạp giả resourceAccess qua `require.cache` rồi gọi thẳng hàm manager: kiểm tra lọc đúng trạm, bản ghi trạm khác trả RECORD_NOT_FOUND, thiếu trạm trả MISSING_AUTHORITY. Script `require` cả `config/database` có thể giữ tiến trình sống: kết thúc bằng `process.exit(0)` và đặt `timeout`.

## Bẫy đã gặp

- `npm install` làm đổi `package-lock.json`/`yarn.lock`: chỉ `git add` thư mục module đã sửa.
- Prettier báo lỗi ở code cũ: không format lại cả file, chỉ giữ phần mới đúng chuẩn để diff gọn.
