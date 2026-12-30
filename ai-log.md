# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Phân tích sự cố từ `docs/incident.md` trên `ex08/app`: tái hiện đúng hai bước (Minh đặt lẻ `29/03/2027`, Hà đặt lặp từ `22/03/2027`), chạy `node scripts/find-overlaps.js`, rồi thử đổi thứ tự (đặt lặp trước, lẻ sau) để thu hẹp vị trí lỗi. | Tái hiện đúng hai bước trên `server/data.db` cho ra `1 overlapping pair(s)` (`firstId: 4`, `secondId: 6`, ngày `2027-03-29`, `09:00-10:00`). Khi đổi thứ tự (đặt lặp trước, lẻ sau), lịch lẻ trả `409` và không bị trùng, thu hẹp lỗi về nhánh đặt lịch lặp trong `POST /api/bookings`. | Đối chiếu trực tiếp output của script tái hiện, kết quả `node scripts/find-overlaps.js` và đọc nhánh `repeatWeekly` tại `server/index.js:153-159`. |
| 2 | Áp dụng quy trình TDD với hai commit riêng:<br>1. Viết bài test tái hiện sự cố (đặt lẻ tuần 2 rồi đặt lặp từ tuần 1) vào `tests/booking.api.test.js`, chạy `npm test` để xác nhận test trượt (RED) và commit riêng.<br>2. Tìm nguyên nhân gốc rễ, sửa tối thiểu tại `server/index.js` để test qua (GREEN), chạy `npm test`, `npm run build` và commit thứ hai.<br>3. Chạy lại `node scripts/find-overlaps.js` sau khi sửa để kiểm tra dữ liệu trùng đã có và viết hướng dẫn cho lễ tân. | Commit 1 (`8512e24`) thêm test vào `tests/booking.api.test.js`, chạy `npm test` trượt (`27 pass, 1 fail`: `201 !== 409`).<br>Commit 2 (`8199231`) sửa `clashStmt.get(roomId, date, ...)` thành `clashStmt.get(roomId, candidateDate, ...)` tại `server/index.js:156`, chạy `npm test` đạt `28 pass, 0 fail` và `vite build` thành công. Chạy lại `find-overlaps.js` vẫn giữ nguyên `1 overlapping pair(s)` (không tự xóa lịch người dùng). | Kiểm tra `git log --oneline` thấy đúng 2 commit tách biệt cho test trượt và bản sửa; chạy lại `npm test`, `npm run build` và `node scripts/find-overlaps.js` xác nhận kết quả khớp hoàn toàn. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát sinh sai lệch khi thực hiện; khi viết test hồi quy không chỉ kiểm tra nhánh trả `409 partialConflict` (báo trùng ngày `2031-03-29` và ngày trống `2031-03-22`, `2031-04-05`) mà còn kiểm tra luôn trường hợp người dùng bấm xác nhận `skipConflicts: true` chỉ tạo đúng 2 buổi trống, tránh bỏ sót bước xác nhận thứ hai của quy tắc nghiệp vụ.
- Phát hiện bằng cách nào: Đối chiếu yêu cầu *"Lịch lặp bị trùng một số tuần thì web phải hỏi trước khi đặt các tuần còn lại"* và đọc luồng `BookingForm.jsx` + `POST /api/bookings`.
- Đã xử lý và kiểm lại ra sao: Gộp cả 2 bước kiểm tra (`partialConflict` -> `skipConflicts: true`) trong bài test mới ở `tests/booking.api.test.js:218-266`; xác nhận bài test trượt trước khi sửa (`RED`) và qua toàn bộ `28/28` test sau khi sửa (`GREEN`).
