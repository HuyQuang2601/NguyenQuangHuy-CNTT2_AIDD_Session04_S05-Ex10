# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Trong `app/src/MyBookings.jsx`, thêm ô tìm kiếm phía trên danh sách lịch. Lọc theo tiêu đề lịch (`booking.title`), không phân biệt chữ hoa chữ thường, lọc ngay khi gõ trên dữ liệu đã tải — không gọi lại API. Khi đang có lịch nhưng kết quả lọc rỗng, hiển thị đúng câu "Không tìm thấy lịch phù hợp." Giữ nguyên empty-state "Bạn chưa có lịch đặt phòng nào." khi chưa có lịch nào. Thêm style tối thiểu trong `app/src/styles.css`. Tự kiểm bằng cách chạy app, vào màn "Lịch của tôi", gõ từ khóa hoa/thường khác nhau và gõ từ khóa không tồn tại." | Sửa `MyBookings.jsx` (state `query`, `visibleBookings`, ô `input[type=search]`, thông báo rỗng) và `styles.css` (`.booking-search`); commit `644cba6` | Chạy `npm run server` + `npm run dev`, dùng puppeteer-core + Edge headless: vào "Lịch của tôi", gõ `dEmO` → còn đúng 1 thẻ "Demo cho khách"; gõ `zzz` → hiện "Không tìm thấy lịch phù hợp." Ảnh trong `evidence/02`–`04`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có — agent làm đúng phạm vi, không đụng server hay màn khác.
- Phát hiện bằng cách nào: Đọc `git show 644cba6 --stat` chỉ thấy 2 file frontend; `git diff` so với starter xác nhận không đổi logic fetch/API.
- Đã xử lý và kiểm lại ra sao: Kiểm thủ công trên trình duyệt headless (3 kịch bản: full list, lọc `dEmO`, từ khóa không tồn tại), kết quả đúng yêu cầu của Nam và chị Linh.
