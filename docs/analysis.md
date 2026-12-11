# Phân tích hội thoại chat-log.md — tách ba việc

## 1. Ba việc trong hội thoại

### Việc A — Ô tìm kiếm ở màn "Lịch của tôi"
Nguồn: mục 1, 2, 7, 8, 9 trong `docs/chat-log.md`.

Đã chốt:
- Thêm ô tìm **theo nội dung** (tiêu đề lịch) ở màn Lịch của tôi.
- Lọc **ngay khi gõ** (client-side, không cần gọi lại server).
- **Không phân biệt chữ hoa chữ thường** (mục 7).
- Không tìm thấy lịch nào → hiện đúng câu **"Không tìm thấy lịch phù hợp"** (yêu cầu của chị Linh, mục 8 — vẫn có hiệu lực).
- Trạng thái trong log: agent báo "đã thêm" nhưng Nam **chưa mở web kiểm** → coi như chưa xác nhận.

### Việc B — Số lịch của mỗi phòng theo ngày ở màn "Phòng họp"
Nguồn: mục 3, 4, 5.

Đã chốt:
- Màn Phòng họp hiển thị **số lịch của mỗi phòng** trong **một ngày chọn được** (cần ô chọn ngày).
- **Lịch đã hủy không được đếm** (chị Linh, mục 4 — vẫn có hiệu lực; server đã lọc `cancelled_at IS NULL` nên phải giữ điều kiện này khi đếm).
- **Ngày mặc định là 14/12/2026** (chị Linh, mục 4 — vẫn có hiệu lực).
- Agent mới chỉ nói "đang sửa server/index.js" → **chưa làm xong**, chưa có gì được kiểm.

### Việc C — Đổi tiêu đề màn Đặt phòng
Nguồn: mục 6.

Đã chốt:
- Tiêu đề màn Đặt phòng đổi thành **"Đặt phòng mới"** (hiện là "Đặt phòng họp" trong `TITLES.book` ở `src/main.jsx`).
- Chưa ai làm; việc nhỏ, độc lập hoàn toàn.

## 2. Hai cách tổ chức hội thoại

### Cách 1 — Một hội thoại chung, làm tuần tự từng việc
Mở một chat, giao lần lượt A → B → C; sau mỗi việc yêu cầu agent dừng, tự kiểm rồi mới giao việc tiếp.

| Tiêu chí | Đánh giá |
|---|---|
| Dễ kiểm | Trung bình — phải tự tách "phần nào là của việc nào" trong cùng một mạch hội thoại; agent dễ trả lời gộp nhiều việc một lúc. |
| Dễ bỏ một việc | Khó — muốn bỏ việc B phải yêu cầu agent gỡ đúng phần B ra khỏi code đã trộn lẫn, dễ gỡ nhầm. |
| Số lần phải giải thích lại | Ít nhất — agent giữ context cả ba việc trong một phiên. |
| Nguy cơ lẫn việc | **Cao** — đúng như log gốc: ba việc đan nhau, "làm tiếp" không rõ là tiếp việc nào, agent phải hỏi lại. |

### Cách 2 — Ba hội thoại riêng, mỗi việc một lời giao độc lập
Mỗi việc mở một chat mới; lời giao ghi rõ phạm vi file, yêu cầu đã chốt (kể cả yêu cầu của chị Linh) và cách kiểm. Commit riêng sau mỗi việc.

| Tiêu chí | Đánh giá |
|---|---|
| Dễ kiểm | **Dễ** — mỗi hội thoại chỉ chứa một việc, kết quả kiểm được ngay, commit riêng nên `git log`/`git diff` cho thấy đúng phạm vi. |
| Dễ bỏ một việc | **Dễ** — bỏ = không làm chat đó, hoặc `git revert` đúng một commit; không ảnh hưởng hai việc kia. |
| Số lần phải giải thích lại | Nhiều hơn — mỗi chat phải nêu lại stack (React + Vite frontend, Node http server + SQLite), quy ước code và yêu cầu nghiệp vụ liên quan. Đây là cái giá phải trả, nhưng lời giao viết sẵn một lần dùng lại được. |
| Nguy cơ lẫn việc | **Thấp** — agent chỉ thấy đúng một việc; không có chuyện "làm tiếp" mơ hồ. |

## 3. Lựa chọn

**Chọn Cách 2 — ba hội thoại riêng.**

Lý do: bài toán gốc hỏng chính vì ba việc đan trong một hội thoại khiến agent không biết "làm tiếp" cái gì. Tách hội thoại biến mỗi việc thành một đơn vị kiểm–commit độc lập, đúng yêu cầu "mỗi việc phải kiểm và commit riêng được". Cái giá là phải viết lời giao đầy đủ hơn, nhưng đó là việc làm một lần và nằm trong `docs/handoff.md`.

Thứ tự làm đề xuất: **A → C → B** (A và C nhỏ, làm nóng quy trình; B chạm cả server lẫn UI nên để cuối, cần kiểm kỹ hơn).

## 4. Lời giao cho từng việc

### Việc A (đã làm trong bài này)
> Trong `app/src/MyBookings.jsx`, thêm ô tìm kiếm phía trên danh sách lịch. Lọc theo tiêu đề lịch (`booking.title`), không phân biệt chữ hoa chữ thường, lọc ngay khi gõ trên dữ liệu đã tải — không gọi lại API. Khi đang có lịch nhưng kết quả lọc rỗng, hiển thị đúng câu "Không tìm thấy lịch phù hợp." Giữ nguyên empty-state "Bạn chưa có lịch đặt phòng nào." khi chưa có lịch nào. Thêm style tối thiểu trong `app/src/styles.css`. Tự kiểm bằng cách chạy app, vào màn "Lịch của tôi", gõ từ khóa hoa/thường khác nhau và gõ từ khóa không tồn tại.

### Việc B — xem `docs/handoff.md` mục B
### Việc C — xem `docs/handoff.md` mục C
