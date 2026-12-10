# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Mai Duy Anh
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi sửa tệp và khi chạy lệnh terminal)
- Ngày làm: 2026-12-10

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: kiểm khung | `node ../../bai2/kiem_khung.js YEU_CAU.md 4 6` | Mọi mục `ĐẠT` (`Hình thức khung ổn.`) |
| Trước khi giao: bộ kiểm tra gốc | `node kiem_tra.js` | `5/8 tình huống đạt.` (hỏng tình huống 2, 3, 4 vì chưa có `undone`) |
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: chạy thật | `node todo.js undone 1` rồi `node todo.js list` | `Đã mở lại #1: Đặt phòng họp`; `#1 [ ] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: trường hợp lỗi | `node todo.js undone 99` và `node todo.js undone 2` | `Không có việc #99.` (mã thoát `1`); `Việc #2 chưa được đánh dấu xong.` (mã thoát `1`) |
| Sau khi agent xong: bản sau | `node todo.js done 1` rồi `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` / `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát `0` — giống hệt bản lưu) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 16 ++++++++++++++--` (`1 file changed, 14 insertions(+), 2 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay khi agent báo xong | Đạt `8/8 tình huống đạt.` (gồm lệnh cũ `add`/`list`/`done`, mở lại `#1`, `list` hiện `[ ]`, không đụng việc khác, và đủ 4 trường hợp lỗi: `99`, `abc`, thiếu số, `#2` chưa xong). |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ duy nhất `todo.js` bị sửa (`+14/-2`), không thêm tệp lạ, không sửa `HOP_DONG.md` hay `kiem_tra.js`, không cài gói ngoài. |
| Tự chạy app | Chạy `node todo.js undone 1`, `list`, `undone 99`, `undone 2`, sau đó `done 1` và so `../ban_luu.txt` với `../ban_sau.txt` | `undone 1` in đúng `Đã mở lại #1: Đặt phòng họp`; `undone 99` và `undone 2` in 1 dòng lý do và thoát mã `1`, không làm đổi dữ liệu; `git diff --no-index` trả về rỗng (giống hệt bản lưu). |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Thêm hàm `undone(args)` trong `todo.js` kiểm tra số hợp lệ, kiểm tra tồn tại và kiểm tra `!task.done` | Giữ | Đạt `8/8` tình huống của `kiem_tra.js`, giữ nguyên cấu trúc `todos.json`, không cài gói ngoài và xử lý đủ cả 4 trường hợp lỗi với mã thoát `1`. |
| Cập nhật đối tượng `commands` và dòng `Cách dùng` thêm `undone <số>` trong `todo.js` | Giữ | Không ảnh hưởng ba lệnh cũ (`git diff --no-index ../ban_luu.txt ../ban_sau.txt` không khác biệt) và giúp thông báo hướng dẫn phản ánh đúng lệnh mới. |
| Không thấy tệp thừa hay dòng debug nào trong `git status --short` và `git diff` | Giữ | Thay đổi nằm gọn trong `todo.js` (`+14/-2`), đúng phạm vi ràng buộc của `YEU_CAU.md`. |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa duy nhất `todo.js`)
