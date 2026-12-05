# Bắt buộc kiểm tra tính hợp lý và độ bất định

## Khi nào dùng

Dùng khi phân tích ảnh hưởng đến quyết định cần minh bạch giới hạn.

## Ví dụ trước

> “Đưa ra kết luận từ bảng này.”

## Ví dụ sau

> “Phân tích bảng đã cung cấp. Trước kết luận, kiểm tra số hàng, khoảng ngày, giá trị thiếu, trùng khóa, tổng đối chiếu và điểm ngoại lệ. Mỗi kết luận ghi: số liệu hỗ trợ, giới hạn, mức tin cậy định tính (cao/vừa/thấp) và giả định. Không suy ra quan hệ nhân quả từ tương quan. Kết thúc bằng 3 câu hỏi cần xác minh trước khi ra quyết định.”

## Vì sao prompt sau tốt hơn

Prompt yêu cầu kiểm tra chất lượng dữ liệu và phân tách bằng chứng khỏi mức diễn giải.

## Mẫu tái sử dụng

> “Kiểm tra chất lượng [dữ liệu]. Với mỗi kết luận: bằng chứng → phép tính/nhóm dữ liệu → giới hạn → giả định → bước xác minh. Không dùng dữ liệu ngoài đầu vào nếu chưa được cho phép.”

## Kiểm tra đầu ra

Tự lặp lại các phép tính chính; kiểm tra mẫu nhỏ và định nghĩa nguồn.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
