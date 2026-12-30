# Bài làm Session 13 – Ex08: Hai nhóm cùng đến một phòng

## 1. Bảng kết quả tái hiện và thu hẹp chỗ nghi

| Kịch bản thử | Thứ tự thao tác | Kết quả API / Web | Kết quả `node scripts/find-overlaps.js` |
|---|---|---|---|
| **Đúng lời kể (`docs/incident.md`)** | 1. Anh Minh đặt lịch lẻ Phòng Sen ngày `2027-03-29` (`09:00`–`10:00`).<br>2. Chị Hà đặt lịch lặp hằng tuần Phòng Sen từ `2027-03-22` (3 tuần, `09:00`–`10:00`). | Bước 1 trả `201`.<br>Bước 2 trả `201` (`createdCount: 3`), **không hỏi trùng tuần `2027-03-29`**. | Phát hiện `1 overlapping pair(s)`: `firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `firstSlot: '09:00-10:00'`, `secondSlot: '09:00-10:00'`. |
| **Đổi thứ tự (lặp trước, lẻ sau)** | 1. Chị Hà đặt lịch lặp hằng tuần Phòng Sen từ `2027-03-22` (3 tuần, `09:00`–`10:00`).<br>2. Anh Minh đặt lịch lẻ Phòng Sen ngày `2027-03-29` (`09:00`–`10:00`). | Bước 1 trả `201`.<br>Bước 2 trả `409 {"error":"Phòng đã có người đặt trong giờ này"}` (chặn đúng). | Không phát sinh cặp trùng. |

**Kết luận thu hẹp chỗ nghi:** Nhánh đặt lịch lẻ kiểm tra trùng giờ đúng, còn lỗi nằm ở **nhánh đặt lịch lặp hằng tuần** (`repeatWeekly === true`) trong `POST /api/bookings`.

## 2. Nguyên nhân gốc rễ và 2 commit sửa lỗi

- **Nguyên nhân:** Tại `server/index.js:156`, vòng lặp `for (const candidateDate of candidateDates)` lại gọi `clashStmt.get(roomId, date, endTime, startTime)` (dùng `date` — ngày bắt đầu `2027-03-22` — thay vì `candidateDate`). Vì ngày đầu `2027-03-22` trống nên toàn bộ các tuần sau (`2027-03-29`, `2027-04-05`) đều bị bỏ qua kiểm tra trùng.
- **Hai commit tách biệt:**
  1. `8512e24` (`test: add failing test for weekly recurring conflict`): Thêm test tái hiện vào `tests/booking.api.test.js`, chạy `npm test` trượt đúng như sự cố (`201 !== 409`).
  2. `8199231` (`fix: check each candidateDate for conflicts in weekly bookings`): Sửa `date` thành `candidateDate` ở `server/index.js:156`, chạy `npm test` (`28 pass, 0 fail`) và `npm run build` thành công.

## 3. Gửi lễ tân: Bản sửa có làm mất cặp trùng đã có không, nên xử lý thế nào?

Sau khi sửa mã, chạy lại `node scripts/find-overlaps.js` vẫn ghi nhận **`1 overlapping pair(s)`** (`firstId: 4`, `secondId: 6` tại Phòng Sen ngày `29/03/2027`, khung `09:00–10:00`).

- **Bản sửa có làm mất cặp trùng đã có không?** **Không.** Bản sửa chỉ chặn không cho phát sinh cặp trùng mới từ thời điểm cập nhật trở đi, và tuyệt đối không tự ý xóa hay hủy lịch đã lưu của người dùng trong cơ sở dữ liệu.
- **Nên xử lý thế nào?** Lễ tân liên hệ trực tiếp với **anh Minh** (lịch #4) và **chị Hà** (buổi ngày `29/03/2027` thuộc chuỗi lặp #6) để thống nhất chuyển một trong hai nhóm sang phòng còn trống (ví dụ Phòng Trúc hoặc Phòng Mai đang trống khung `09:00–10:00` ngày `29/03/2027`) hoặc đổi sang khung giờ khác, sau đó nhờ người nhường phòng bấm **Hủy lịch** (chỉ hủy buổi ngày `29/03/2027` nếu là lịch lặp của chị Hà) hoặc đổi giờ trên web rồi chạy lại `node scripts/find-overlaps.js` để xác nhận về `0 overlapping pair(s)`.
