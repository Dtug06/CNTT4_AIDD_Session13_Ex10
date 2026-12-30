# Lọc phòng theo số người

[Đề tính năng](feature-request.md) · [Nhật ký](ai-log.md) · [Kết quả Chrome](evidence/browser.txt)

Hai lượt chỉ đọc commit 89c0e10. A là tự review trong phiên triển khai, B là phiên Codex độc lập không nhận lịch sử. Dùng cùng yêu cầu dưới đây. A tự áp dụng câu hỏi trong phiên hiện tại, B nhận tin riêng.

> Tại E:\Code\ai driven\ss13\resources\ex10\app, review commit 89c0e10 theo feature-request.md. Thử cả đầu vào sai bằng Node, ghi lỗi và thời gian, không sửa file.

| Phát hiện | A | B | Kiểm lại trên logic cũ | Kết luận |
|---|---|---|---|---|
| Đầu vào có chữ vẫn được Number hiểu là số | Có | Có | 8e0 và 0xA thành 8 và 10. B còn thử 0b1000 thành 8 | Đúng, cùng một nguyên nhân |
| Số âm hoặc chữ thông thường làm mất danh sách | Không báo | Không báo | -1 và abc bật cảnh báo, vẫn giữ phòng | Không tái hiện, không tính là báo sai |

| Lượt | Đúng | Sai | Đường sai đã thử | Thời gian |
|---|---:|---:|---|---|
| A | 1 | 0 | -1, abc, 8e0, 0xA, 8.5 | 100,76 ms cho lệnh Node, không đo toàn phiên |
| B | 1 | 0 | -1, abc, 8a, 1.5, 0x8, 0b1000, 1e1 | 13 giây cả lượt, 14:37:33–14:37:46 |

Hai phép đo khác phạm vi nên chưa kết luận lượt nào nhanh hơn. A phù hợp để kiểm nhanh sau thay đổi nhỏ. B hữu ích khi cần người thử thêm cách nhập ngoài ví dụ, như số nhị phân. Trong lần này B mở rộng ví dụ nhưng không tìm thêm nguyên nhân.

Đã kiểm chữ số trước khi chuyển kiểu. Quy ước số người nguyên không âm, bỏ khoảng trắng hai đầu. [Nhập 8](evidence/8.png) còn Trúc và Mai, 10 vẫn giữ Trúc, 21 báo hết phòng đủ chỗ. [Nhập chữ](evidence/abc.png) báo lỗi và vẫn hiện ba thẻ. Sửa lại thành 8 rồi đặt phòng đầu tiên chọn đúng ID 2. Bộ test cũ qua 27/27 và build thành công.
