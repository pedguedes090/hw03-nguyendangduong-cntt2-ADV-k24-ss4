# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: NguyễnDăngDương
- Lớp: CNTT2
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: bật — duyệt từng lệnh terminal và từng thay đổi tệp, không dùng Auto hay Turbo
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Điểm xuất phát | `git init`; `git add .`; `git commit -m "Điểm xuất phát"` | 1 commit `e72ebb0`; `node kiem_tra.js` lúc này 5/8 (ba tình huống undone chưa có) |
| Trước khi giao: commit khung | `git add YEU_CAU.md`; `git commit -m "Yêu cầu: lệnh undone"` | commit `befe38a`, khung nằm trong lịch sử trước khi agent làm |
| Trước khi giao: bản lưu | thêm 2 việc, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | 8/8 tình huống đạt |
| Xem agent đã sửa gì | `git status --short`; `git diff --stat` | chỉ `M todo.js`; 1 tệp đổi, +14 −2 |
| Chạy thật | `node todo.js undone 1`; `node todo.js list` | in `Đã mở lại #1: Đặt phòng họp`; list hiện `#1 [ ] Đặt phòng họp` |
| Chạy thật, ca lỗi | `node todo.js undone 2` | in một dòng `Việc #2 chưa xong, không cần mở lại.`, thoát mã 1 |
| Sau khi agent xong: bản sau | `node todo.js done 1`; `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | không in gì (thoát 0): hai bản giống nhau |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | chạy `node kiem_tra.js` ngay khi agent báo xong | 8/8 đạt, không còn dòng HỎNG |
| Diff (tệp nào bị đổi) | `git status --short`; `git diff --stat` | chỉ `M todo.js` (+14 −2); không tệp mới, không tệp thừa |
| Tự chạy app | `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2` | lần đầu in đúng `Đã mở lại #1: Đặt phòng họp`, list hiện `[ ]`; ca lỗi in một dòng, thoát 1; dữ liệu giữ nguyên (bản lưu so lại vẫn khớp) |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Agent chỉ sửa `todo.js`: thêm hàm `undone` và một dòng đăng ký lệnh, không tệp mới | Giữ | Diff chỉ 1 tệp đúng phạm vi khung; không có dòng debug, không hàm thừa |
| Thông báo lỗi đều là một dòng ra stderr, thoát mã 1, dữ liệu giữ nguyên | Giữ | Khớp hợp đồng; `git diff --no-index` hai bản lưu không in gì |
| Không thấy chỗ hỏng | Giữ | `node kiem_tra.js` 8/8; diff 1 tệp; chạy tay ba lệnh đều đúng mẫu |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không
