# Chỉ định cấu trúc đầu ra

## Khi nào dùng

Dùng khi cần câu trả lời có thể chuyển vào tài liệu, biểu mẫu hoặc quy trình.

## Ví dụ trước

> “Tóm tắt buổi họp này.”

## Ví dụ sau

> “Từ ghi chú cuộc họp bên dưới, chỉ dùng thông tin có trong ghi chú. Trả về Markdown với 4 mục: Quyết định (gạch đầu dòng), Việc cần làm (bảng gồm Việc | Người phụ trách | Hạn), Vấn đề còn mở, Thông tin chưa có. Nếu không biết người phụ trách hoặc hạn, ghi ‘Chưa nêu’, không tự suy đoán. Ghi chú: [dán nội dung đã ẩn thông tin nhạy cảm].”

## Vì sao prompt sau tốt hơn

Định dạng và quy tắc thiếu dữ liệu giúp đầu ra dễ kiểm tra, giảm việc mô hình tự lấp chỗ trống.

## Mẫu tái sử dụng

> “Đầu vào: [..]. Chỉ sử dụng [nguồn/phạm vi]. Trả về theo cấu trúc [mục/bảng/JSON]. Với trường thiếu, ghi [quy ước]; không bịa. Giới hạn độ dài: [..].”

## Kiểm tra đầu ra

Soát từng mục với tài liệu nguồn; không coi cấu trúc đúng là bằng chứng nội dung đúng.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
