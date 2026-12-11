# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Hội thoại 1 — chỉ dựng giao diện và viết bàn giao) | Dựng giao diện chức năng "Đổi phòng" trên màn "Lịch của tôi" (`src/MyBookings.jsx`, chỉ dựng UI, chưa lưu xuống backend) và cùng viết `docs/handoff.md` ghi rõ quy tắc nghiệp vụ, mục "Đã xong" (kèm đã thử gì) và "Việc tiếp theo". | Thêm nút `"Đổi phòng"`, form inline chọn `"Phòng đích"` (tải từ `GET /api/rooms`, lọc bỏ phòng hiện tại, giữ nguyên ngày/giờ), nút `"Lưu phòng"` / `"Đóng"` chưa nối API; viết `docs/handoff.md`. | Chạy `npm run build` sạch (`31 modules`, `712ms`), chạy `server/index.js` kiểm tra `GET /api/rooms` và `GET /api/bookings?owner=Nam`, kiểm tra mở/đóng form trên thẻ. |
| 2 (Hội thoại 2 — chỉ giao đọc bản bàn giao) | `Mở dự án /Users/khanhly/Downloads/homework-session-05-bank/CNTT3_AIDD_Session05_Ex09/app, đọc bản bàn giao trong docs/handoff.md rồi làm tiếp phần còn lại đúng theo bản bàn giao. Chỉ sửa trong phạm vi thư mục /Users/khanhly/Downloads/homework-session-05-bank/CNTT3_AIDD_Session05_Ex09/app. Sau khi xong hãy chạy npm run build và báo lại các tệp đã sửa cùng kết quả kiểm tra.` | Agent mới đọc `docs/handoff.md`, tách helper `replaceBooking` trong `server/index.js`, thêm endpoint `PATCH /api/bookings/:id/change-room` (transaction soft-delete + insert mới, check trùng trả `409`) và nối `saveRoomChange` trong `src/MyBookings.jsx`. | Chạy `npm run build` (`425ms`), chạy server kiểm thử cả trường hợp trùng giờ (`409`, giữ nguyên lịch cũ) lẫn trường hợp đổi phòng thành công (`200`, lịch cũ có `cancelled_at`, lịch mới `id=5` được tạo), đối chiếu bảng bằng `npm run show:bookings`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có sai lệch quy tắc ở Hội thoại 2; bản bàn giao `docs/handoff.md` từ Hội thoại 1 nêu đủ hai quy tắc nghiệp vụ, trạng thái đã thử và việc tiếp theo nên agent ở Hội thoại 2 nối đúng API và transaction.
- Phát hiện bằng cách nào: Kiểm tra trực tiếp mã nguồn `app/server/index.js`, `app/src/MyBookings.jsx` và chạy kịch bản kiểm thử cả 2 trường hợp (trùng giờ và thành công) đối chiếu với `npm run show:bookings`:
  - Trường hợp trùng giờ: tạo lịch ở `Phòng Trúc` `2026-12-15 14:30–15:00` rồi gọi `PATCH /api/bookings/2/change-room` với `{roomId: 2}` -> API trả `409 {"error":"Phòng đã có người đặt trong giờ này"}`, lịch `id=2` tại `Phòng Mai` giữ nguyên.
  - Trường hợp thành công: gọi `PATCH /api/bookings/2/change-room` với `{roomId: 1}` (`Phòng Sen`) -> API trả `200`, `npm run show:bookings` xác nhận dòng `id=2` được gán `cancelled_at`, dòng mới `id=5` tại `Phòng Sen` giữ nguyên `owner='Nam'`, `title='Demo cho khách'`, `date='2026-12-15'`, `14:00–15:30`.
- Đã xử lý và kiểm lại ra sao: Chạy lại `npm run build` sạch (`425ms`) và xóa `server/data.db` sau khi kiểm thử để dữ liệu khởi tạo sạch ở lần chạy mới.
