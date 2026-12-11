# CNTT3_AIDD_Session05_Ex09

Bài tập Session 05 - Bài 09: Đổi phòng qua hai hội thoại (nối bằng `app/docs/handoff.md`).

## Cấu trúc thư mục

- `app/`: Mã nguồn ứng dụng đặt phòng họp phát triển từ `starter-booking-app`:
  - Hội thoại 1: dựng giao diện `"Đổi phòng"` trong `app/src/MyBookings.jsx` (chưa lưu) và viết bàn giao `app/docs/handoff.md`.
  - Hội thoại 2: đọc `app/docs/handoff.md`, bổ sung `PATCH /api/bookings/:id/change-room` trong `app/server/index.js` và nối lưu/xử lý lỗi ở `app/src/MyBookings.jsx`.
- `ai-log.md`: Nhật ký giao việc qua 2 hội thoại và kết quả kiểm chứng.
- `evidence/`: Kết quả kiểm thử trường hợp trùng giờ (`409`) và thành công (`200`) kèm đầu ra `npm run show:bookings`.

## Chạy và kiểm tra

```bash
cd app
npm install
npm run server
# Mở terminal khác:
npm run dev
# Xem dữ liệu bảng bookings:
npm run show:bookings
```
