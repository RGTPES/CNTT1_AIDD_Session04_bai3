# Yêu cầu cho lệnh `undone`

Họ tên: Mai Duy Anh
Lớp: CNTT1

## Khung yêu cầu

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo dòng lệnh để mở lại một việc đã đánh dấu xong (`done: true`) trở lại trạng thái chưa xong (`done: false`).
Bối cảnh: App nằm trong tệp `todo.js` ở thư mục gốc dự án, chạy bằng Node 22 (CommonJS, chỉ dùng mô-đun có sẵn của Node), hiện có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`, lưu dữ liệu tại `todos.json` nằm cùng thư mục với `todo.js`.
Ràng buộc: Chỉ sửa tệp `todo.js`, không tạo thêm hay sửa tệp nào khác (giữ nguyên `HOP_DONG.md`, `kiem_tra.js`, `NHAT_KY.md`). Không cài gói npm ngoài, không đổi định dạng lưu của `todos.json`, giữ nguyên hành vi và mẫu in của ba lệnh cũ `add`, `list`, `done`. Khi lỗi chỉ in đúng một dòng lý do ra stderr, thoát mã 1 và giữ nguyên dữ liệu.
Tiêu chí hoàn thành:
- `node todo.js undone 1` (khi việc #1 đang `[x]`): thoát mã 0, in đúng `Đã mở lại #1: Đặt phòng họp`, và `node todo.js list` hiện `#1 [ ] Đặt phòng họp` trong khi các việc khác giữ nguyên.
- `node todo.js undone 99` (số không tồn tại): in đúng một dòng lý do ra stderr, stdout rỗng, thoát mã 1, `todos.json` giữ nguyên.
- `node todo.js undone abc` và `node todo.js undone` (số không hợp lệ hoặc thiếu số): in đúng một dòng lý do ra stderr, stdout rỗng, thoát mã 1, `todos.json` giữ nguyên.
- `node todo.js undone 2` (khi việc #2 chưa xong `[ ]`): in đúng một dòng lý do ra stderr, stdout rỗng, thoát mã 1, `todos.json` giữ nguyên.
- `node todo.js done 1` rồi `node todo.js list`: in `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`, giống hệt bản lưu `../ban_luu.txt` khi so bằng `git diff --no-index ../ban_luu.txt ../ban_sau.txt`.
```
