# Yêu cầu giải thích theo trình độ và kiểm tra hiểu

## Khi nào dùng

Dùng khi khái niệm mới quá trừu tượng hoặc lời giải hiện tại quá khó.

## Ví dụ trước

> “Giải thích API là gì.”

## Ví dụ sau

> “Giải thích API cho người mới biết dùng bảng tính nhưng chưa lập trình. Dùng ví dụ quán ăn gọi món để minh họa yêu cầu và phản hồi, sau đó liên hệ từng phần với API web. Không dùng quá 5 thuật ngữ mới nếu chưa định nghĩa. Cuối câu trả lời đặt 3 câu hỏi kiểm tra hiểu, từ dễ đến khó, nhưng chưa hiện đáp án.”

## Vì sao prompt sau tốt hơn

Mô tả kiến thức nền, phép tương tự và mức thuật ngữ giúp điều chỉnh độ khó; câu hỏi kiểm tra chủ động xác nhận hiểu.

## Mẫu tái sử dụng

> “Người học đã biết: [..], chưa biết: [..]. Giải thích [khái niệm] qua [ví dụ/ẩn dụ], nêu giới hạn của phép tương tự, định nghĩa thuật ngữ. Kết thúc bằng [N] câu hỏi không kèm đáp án.”

## Kiểm tra đầu ra

Ẩn dụ giúp khởi đầu nhưng không thay định nghĩa kỹ thuật; kiểm tra nguồn nếu khái niệm chuyên môn quan trọng.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
