# Handoff — lời giao cho hai việc còn lại

Dùng theo Cách 2 đã chọn ở `docs/analysis.md`: **mỗi việc mở một hội thoại mới**, làm trên repo `app/` (đã có commit `feat: them o tim kiem...` cho Việc A). Sau mỗi việc: tự kiểm rồi commit riêng.

Bối cảnh chung dán vào đầu mỗi hội thoại:

> Repo là app đặt phòng họp: frontend React + Vite (`app/src/`), backend Node `http` + SQLite (`app/server/`). Chạy: `npm install`, `npm run server` (API :5191), `npm run dev` (web :5190). Giao diện tiếng Việt. Chỉ sửa đúng phạm vi việc được giao, không đụng phần việc khác.

## Việc B — Số lịch mỗi phòng theo ngày ở màn "Phòng họp"

> Màn "Phòng họp" (`app/src/Rooms.jsx`) cần hiện **số lịch đã đặt của mỗi phòng trong một ngày**.
>
> Yêu cầu đã chốt (bao gồm yêu cầu của chị Linh, vẫn có hiệu lực):
> - Mỗi phòng hiển thị số lịch (booking count) cho **một ngày do người dùng chọn** — thêm ô chọn ngày (`<input type="date">`) trên màn Phòng họp.
> - **Ngày mặc định là 14/12/2026** (`2026-12-14`).
> - **Lịch đã hủy không được đếm** — chỉ đếm booking có `cancelled_at IS NULL`.
> - Đổi ngày thì số lịch cập nhật ngay.
>
> Gợi ý hướng làm (agent tự quyết chi tiết): thêm endpoint kiểu `GET /api/rooms?date=YYYY-MM-DD` trả kèm `bookingCount` cho từng phòng, hoặc endpoint riêng `/api/bookings/count?date=...`; `Rooms.jsx` giữ state `date`, fetch lại khi date đổi. Backend hiện đã lọc `cancelled_at IS NULL` trong `/api/bookings` — giữ nguyên điều kiện đó khi đếm.
>
> Tự kiểm: chạy app, vào màn "Phòng họp", xác nhận ngày mặc định 14/12/2026; đối chiếu số lịch từng phòng với dữ liệu mẫu (xem `npm run show:bookings`); hủy một lịch rồi tải lại để chắc lịch hủy không được đếm; đổi sang ngày khác (ví dụ 2026-12-15) kiểm số liệu đổi đúng.

## Việc C — Đổi tiêu đề màn Đặt phòng

> Đổi tiêu đề màn "Đặt phòng" thành **"Đặt phòng mới"**.
>
> Chỗ cần sửa: `TITLES.book` trong `app/src/main.jsx` (hiện `'Đặt phòng họp'`). Cân nhắc cả nút điều hướng "Đặt phòng" — chỉ đổi tiêu đề `h1` của màn, không đổi label nút nav trừ khi thấy cần thiết và ghi rõ trong commit.
>
> Tự kiểm: chạy app, bấm nav "Đặt phòng", xác nhận `h1` hiển thị "Đặt phòng mới"; các màn khác không đổi.

## Thứ tự commit gợi ý

1. `feat: hien so lich dat cua moi phong theo ngay o man Phong hop` (Việc B)
2. `feat: doi tieu de man Dat phong thanh Dat phong moi` (Việc C)

(Mỗi commit chỉ chứa file của việc đó — kiểm `git show --stat` trước khi commit.)
