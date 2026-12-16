# Nhật ký giữ - sửa - loại bỏ: trang đặt móc khóa Len Sợi Nhỏ

Họ tên: ....................................
Lớp: .......................................

Em soát trang theo đề và sửa các chỗ thấy chưa khớp. Phần bằng chứng trình duyệt/W3C cần kiểm trực tiếp trên máy trước khi nộp.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<form action="/dat-moc-khoa" method="post">` | Giữ | Form có họ tên và số điện thoại nên dùng post để dữ liệu không hiện trên thanh địa chỉ. | Đọc thuộc tính form thấy `method="post"`; script kiểm cấu trúc báo các phần tử form đạt. |
| `<table>` cùng `thead`, `tbody` và các `th` | Giữ | Bảng đang trình bày mẫu, màu và giá nên dùng bảng là hợp lý. | Script báo “Bảng nào cũng có số cột nhất quán, ô trong đầu bảng là th” đạt. |
| `<div class="menu">` | Sửa thành `<nav>` | Thanh liên kết cần có vùng điều hướng để trình đọc màn hình nhận ra. | Script kiểm không có div và yêu cầu các vùng ngữ nghĩa; sau sửa script đạt mục “Không dùng div có tên vùng thay cho thẻ ngữ nghĩa”. |
| `<label for="email">` và ô có `id="thu-dien-tu"` | Sửa id ô thành `email` | for và id khác nhau nên nhãn không gắn đúng với ô email. | Sau sửa, script báo “Ô nào cũng có nhãn, for của nhãn trùng id của ô” đạt. |
| `pattern="0[0-9]{10}"` ở ô số điện thoại | Sửa thành `pattern="0[0-9]{9}"` | Mẫu cũ yêu cầu 11 chữ số tổng cộng, trong khi số điện thoại ví dụ có 10 chữ số gồm số 0 đầu. | Đếm mẫu: một số 0 và 9 chữ số phía sau; số gợi ý `0912345678` có 10 chữ số. |
| `id="dat-hang"` và liên kết `href="#dat-hang"` | Giữ | Liên kết nhảy tới đúng mục đặt hàng. | Script báo “Liên kết trong trang (#...) trỏ tới id có thật” đạt. |

## Công cụ nào thấy vấn đề nào

| Vấn đề | Script | Trình kiểm W3C | Gửi thử biểu mẫu | Ngăn Accessibility |
|---|---|---|---|---|
| `div` thay cho `nav` | Có thể phát hiện qua quy tắc vùng | Không nhất thiết báo lỗi HTML | Không | Thấy thiếu vùng navigation |
| Nhãn email trỏ sai id | Có | Có thể không báo lỗi | Bấm nhãn sẽ không focus đúng ô | Tên ô có thể không lấy đúng từ nhãn |
| Mẫu số điện thoại thừa một chữ số | Không chắc phát hiện nếu chỉ kiểm sự tồn tại pattern | Không | Có, nhập số mẫu hợp lệ sẽ bị chặn | Không |

## Việc dùng AI

- Tôi đã hỏi: xem giúp các chỗ sai trong trang HTML theo yêu cầu của bài.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: giữ form dùng post và bảng sản phẩm; đối chiếu với nội dung trang và kết quả script.
- Đề xuất tôi loại, và vì sao: không viết lại toàn bộ trang vì nhiều phần đã đúng; chỉ sửa nav, id email và pattern số điện thoại.

## Kết quả kiểm tra còn cần làm trực tiếp

- Script: 27/27 mục đạt sau khi sửa.
- W3C Nu Html Checker: chưa chạy trực tiếp trong môi trường này; cần tải `trang-ai.html` lên https://validator.w3.org/nu/ trước khi nộp.
- Gửi thử và Accessibility: cần mở trang trên trình duyệt, điền thử form, bấm từng nhãn và kiểm tra 5 vùng.
