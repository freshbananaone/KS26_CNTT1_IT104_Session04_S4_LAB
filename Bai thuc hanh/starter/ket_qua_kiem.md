# Phiếu kết quả kiểm tra - Ba Lô Mây Trắng

Họ tên: ....................................
Lớp: .......................................

## Kết quả kiểm tự động

- Lệnh đã chạy: `python kiem_tra.py`
- Kết quả: **65/65 mục đạt**.

## Các bước cần xác nhận trực tiếp trước khi nộp

| Việc kiểm | Kết quả |
|---|---|
| W3C Nu Html Checker | Chưa chạy trực tiếp; cần tải `index.html` lên https://validator.w3.org/nu/ và xác nhận 0 lỗi, 0 cảnh báo. |
| Gửi form lần 1 (để trống) | Dự kiến bị chặn ở Họ tên do `required`. Cần tự thử trên trình duyệt. |
| Gửi form lần 2 (mật khẩu 7 ký tự) | Dự kiến bị chặn ở Mật khẩu do `minlength="8"`. Cần tự thử. |
| Gửi form lần 3 (đủ dữ liệu) | Dự kiến gửi tới `/dat-mua` bằng POST; mở tệp trực tiếp sẽ không có máy chủ nhận. Cần tự thử. |
| Gửi form lần 4 (đổi tạm method thành get) | Dự kiến dữ liệu xuất hiện trên địa chỉ; nhớ đổi lại `post` sau khi thử. |
| Accessibility | Theo cấu trúc có 5 vùng: banner, navigation, main, complementary, contentinfo. Cần xác nhận trên Chromium. |
| Thiết bị 390 px và 1280 px | Chưa đo trực tiếp; mở chế độ thiết bị và kiểm tra không cuộn ngang. |
