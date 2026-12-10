# Yêu cầu: lệnh `undone`

Họ tên: NguyễnDăngDương
Lớp: CNTT2

Khung bốn phần viết ở Bài 2, dán nguyên văn vào đây và commit trước khi giao cho agent.

```text
Mục tiêu: Thêm lệnh `undone <số>` mở lại một việc đã đánh dấu xong, để nó trở lại chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal; tệp chính `todo.js` đã có `add`, `list`, `done`; dữ liệu trong `todos.json` gồm `nextId` và `tasks` dạng `{ id, title, done }`; mỗi việc khi in có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`; lỗi hiện in một dòng ra stderr và thoát mã 1.

Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm; không đổi cách lưu `todos.json`; chỉ đổi đúng việc được chỉ định; ba lệnh cũ `add`, `list`, `done` giữ nguyên câu chữ và mã thoát; mọi trường hợp lỗi: một dòng lý do, mã thoát 1, dữ liệu giữ nguyên.

Tiêu chí hoàn thành:
- Việc #1 đang xong, chạy `node todo.js undone 1` in `Đã mở lại #1: <tên việc>`, rồi `node todo.js list` hiện lại `#1 [ ] <tên việc>`.
- Việc #2 chưa xong, chạy `node todo.js undone 2` in một dòng lý do và thoát mã 1, dữ liệu giữ nguyên.
- Chạy `node todo.js undone abc` in một dòng lý do và thoát mã 1, dữ liệu giữ nguyên.
- Chạy `node todo.js undone 99` in một dòng lý do và thoát mã 1, dữ liệu giữ nguyên.
- Chạy `node todo.js undone` khi thiếu số in một dòng lý do và thoát mã 1, dữ liệu giữ nguyên.
- Ba lệnh cũ `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` vẫn in đúng như trước khi thêm `undone`.
```
