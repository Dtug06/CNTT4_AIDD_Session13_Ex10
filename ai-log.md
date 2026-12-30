# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Ở màn `Phòng họp`, cho tôi lọc phòng theo số người dự họp. Nhập 8 thì chỉ hiện phòng chứa được từ 8 người. Để trống thì hiện tất cả. Nhập số âm hoặc chữ thì báo lại cho người dùng, đừng để màn hình trắng. | Bộ lọc phía giao diện | Xem diff 89c0e10 |
| A | Tại E:\Code\ai driven\ss13\resources\ex10\app, review commit 89c0e10 theo feature-request.md. Thử cả đầu vào sai bằng Node, ghi lỗi và thời gian, không sửa file. | Chấp nhận dạng mũ, hệ 16 | Chạy Node trong phiên triển khai |
| B | Tại E:\Code\ai driven\ss13\resources\ex10\app, review commit 89c0e10 theo feature-request.md. Thử cả đầu vào sai bằng Node, ghi lỗi và thời gian, không sửa file. | Thêm ví dụ hệ 2 | Phiên độc lập và Chrome sau sửa |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì — Chấp nhận chữ trong cách viết số.
- Phát hiện bằng cách nào — Number("8e0") trả 8.
- Đã xử lý và kiểm lại ra sao — Kiểm chuỗi chữ số, chạy Chrome, npm test và npm run build.

Codex thực hiện kiểm chứng tự động.
