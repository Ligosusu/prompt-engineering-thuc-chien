# Biến yêu cầu thành kiểm thử chấp nhận

## Khi nào dùng

Dùng để kiểm tra logic và tránh chỉ xác nhận trường hợp “đẹp”.

## Ví dụ trước

> “Viết test cho hàm tính giảm giá.”

## Ví dụ sau

> “Viết unit test cho `discountedPrice(price, rate)` dựa trên quy tắc: giá không âm; rate từ 0 đến 1; kết quả làm tròn đến đơn vị tiền nhỏ nhất theo hàm hiện tại. Bao gồm ca thường, rate=0, rate=1, giá=0, giá âm, rate ngoài phạm vi và input không hợp lệ. Không thay đổi triển khai. Dùng framework test đã có trong repo; nếu chưa biết framework, hỏi tôi.”

## Vì sao prompt sau tốt hơn

Các tiêu chí và ca biên chỉ rõ phạm vi; cấm sửa code giúp tập trung vào kiểm chứng.

## Mẫu tái sử dụng

> “Từ quy tắc [..], đề xuất bảng test gồm đầu vào, kết quả mong đợi, loại ca (thường/biên/lỗi). Sau khi tôi duyệt, viết test bằng [framework]. Không tự đổi yêu cầu.”

## Kiểm tra đầu ra

Chạy test trên triển khai hiện tại; kiểm tra test có thể thất bại khi logic sai hay không.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
