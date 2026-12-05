# Mô tả lỗi bằng bước tái hiện

## Khi nào dùng

Dùng khi cần hỗ trợ gỡ lỗi mà tránh phỏng đoán chung chung.

## Ví dụ trước

> “Code của tôi không chạy, sửa giúp.”

## Ví dụ sau

> “Phân tích lỗi trong hàm Python bên dưới. Môi trường: Python 3.12, Linux. Kết quả mong muốn: với đầu vào [2, 4], trả [4, 8]. Kết quả thực tế: [4, 4]. Bước tái hiện: gọi `scale([2,4], 2)`. Hãy chỉ ra nguyên nhân cụ thể, đề xuất thay đổi nhỏ nhất và giải thích bằng ví dụ. Nếu chưa đủ thông tin, hỏi trước khi sửa. Mã: [..].”

## Vì sao prompt sau tốt hơn

Đầu vào, kết quả mong muốn/thực tế, môi trường và bước tái hiện thu hẹp không gian nguyên nhân.

## Mẫu tái sử dụng

> “Môi trường: [..]. Bước tái hiện: [..]. Mong đợi: [..]. Thực tế/lỗi nguyên văn: [..]. Mã tối thiểu: [..]. Hãy phân biệt nguyên nhân chắc chắn với giả thuyết; đề xuất bản sửa nhỏ nhất.”

## Kiểm tra đầu ra

Chạy lại trường hợp tái hiện và thêm một trường hợp biên trước khi áp dụng vào mã chính.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
