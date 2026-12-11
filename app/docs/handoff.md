# Bàn giao: đổi phòng lịch đặt phòng

## Đã xong
- Đã dựng xong giao diện chức năng **"Đổi phòng"** trong `src/MyBookings.jsx` (chỉ dựng UI, chưa lưu xuống server):
  - Tải danh sách phòng từ `GET /api/rooms` cùng lúc với `GET /api/bookings?owner=Nam`.
  - Thêm nút **"Đổi phòng"** trên mỗi thẻ lịch (`.booking-actions`), đóng các form/xác nhận khác trên thẻ khi mở.
  - Khi bấm **"Đổi phòng"**, mở form inline `.booking-edit-form` hiển thị phòng hiện tại + ngày/giờ giữ nguyên, dropdown **"Phòng đích"** (lọc bỏ phòng hiện tại), vùng hiển thị lỗi `.booking-edit-error`, nút **"Lưu phòng"** và **"Đóng"**.
  - Hiện tại `saveRoomChange` mới chặn submit mặc định, kiểm tra đã chọn phòng đích và hiện thông báo tạm do chưa có API backend.
- **Đã thử gì**:
  - Chạy `npm run build` trong `app/`: build sạch không lỗi (`31 modules transformed`, `712ms`).
  - Khởi động `server/index.js` và gọi kiểm tra `GET /api/rooms` (trả về 3 phòng: `Phòng Sen`, `Phòng Trúc`, `Phòng Mai`) cùng `GET /api/bookings?owner=Nam` (trả về 2 lịch, gồm lịch `id=2` tại `Phòng Mai` `2026-12-15` `14:00–15:30`).
  - Kiểm tra logic mở/đóng form trên thẻ đảm bảo không mở trùng đồng thời `"Đổi giờ"`, `"Đổi phòng"` và xác nhận `"Hủy lịch"`.

## Quyết định đã chốt
1. **Đổi phòng không sửa dòng cũ**: đánh dấu hủy lịch cũ (`cancelled_at = new Date().toISOString()`) và tạo một dòng lịch mới với `room_id` đích, giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time` (thực hiện trong SQLite transaction `BEGIN ... COMMIT`).
2. **Xử lý trùng phòng đích**: nếu phòng đích đã có người đặt trong cùng ngày và khoảng giờ giao nhau (`cancelled_at IS NULL AND start_time < end_time_cũ AND end_time > start_time_cũ`), API trả lỗi HTTP `409` với `{"error": "Phòng đã có người đặt trong giờ này"}`, UI hiển thị lỗi ngay trên form đổi phòng và **lịch cũ giữ nguyên** (không đánh dấu `cancelled_at`, không tạo lịch mới).

## Việc tiếp theo
1. Trong `server/index.js`, thêm endpoint `PATCH /api/bookings/:id/change-room` nhận JSON `{roomId}`:
   - Kiểm tra body hợp lệ, `roomId` tồn tại trong bảng `rooms` và khác `existing.room_id` (nếu không hợp lệ trả `400`).
   - Kiểm tra lịch `id` tồn tại và `cancelled_at IS NULL` (nếu không trả `404`).
   - Kiểm tra trùng khung giờ tại phòng đích (`room_id = targetRoomId AND date = existing.date AND cancelled_at IS NULL AND start_time < existing.end_time AND end_time > existing.start_time`); nếu trùng trả `409` `{"error": "Phòng đã có người đặt trong giờ này"}`.
   - Nếu không trùng: trong transaction, cập nhật `cancelled_at` cho lịch cũ và chèn lịch mới với `room_id = targetRoomId`, giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`; trả `200 {ok: true, booking}` (lấy theo `BOOKING_SELECT`).
2. Trong `src/MyBookings.jsx`, nối `saveRoomChange(event, id)` gọi `PATCH /api/bookings/${id}/change-room` với `{roomId: Number(targetRoomId)}`:
   - Thêm trạng thái `savingRoomId` để disable nút khi đang lưu.
   - Thành công: cập nhật state `bookings` thay thế lịch cũ bằng `result.booking` (giữ sắp xếp theo `date`, `startTime`) và đóng form.
   - Thất bại (`409` hoặc lỗi mạng): hiển thị thông báo lỗi ở `roomError`, giữ nguyên lịch cũ trên danh sách.
3. Chạy `npm run build` và kiểm tra cả hai trường hợp: đổi phòng thành công và đổi sang phòng đang bị trùng giờ, đối chiếu dữ liệu bằng `npm run show:bookings`.
