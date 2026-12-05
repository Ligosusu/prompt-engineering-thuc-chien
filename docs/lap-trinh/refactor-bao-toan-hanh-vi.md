# Refactor có ràng buộc bảo toàn hành vi

## Khi nào dùng

Dùng khi muốn làm code dễ đọc mà không thay đổi kết quả hoặc API.

## Ví dụ trước

> “Làm code này sạch hơn.”

## Ví dụ sau

> “Đề xuất refactor cho hàm JavaScript dưới đây để cải thiện khả năng đọc, nhưng giữ nguyên API, thứ tự tác dụng phụ và mọi kết quả đầu ra hiện tại. Trước tiên liệt kê hành vi cần giữ và rủi ro. Sau đó cung cấp patch tối thiểu và test hồi quy. Không đổi tên hàm công khai, không thêm thư viện. Nếu phát hiện hành vi hiện tại có vẻ là bug, ghi riêng, không tự sửa trong refactor.”

## Vì sao prompt sau tốt hơn

Yêu cầu phân biệt làm sạch với sửa bug bảo vệ hành vi tương thích và giảm phạm vi thay đổi.

## Mẫu tái sử dụng

> “Mục tiêu: [..]. Bất biến phải giữ: [API, đầu ra, thứ tự, hiệu năng]. Không thay: [..]. Trả: hành vi hiện tại → patch nhỏ → test hồi quy → rủi ro/giả định.”

## Kiểm tra đầu ra

Kiểm tra diff, chạy toàn bộ test và đánh giá tác dụng phụ trước khi merge.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
