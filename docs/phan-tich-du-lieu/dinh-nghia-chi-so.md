# Định nghĩa rõ chỉ số, mẫu số và bộ lọc

## Khi nào dùng

Dùng khi các nhóm có thể hiểu cùng một KPI theo cách khác nhau.

## Ví dụ trước

> “Tính tỷ lệ chuyển đổi.”

## Ví dụ sau

> “Tính tỷ lệ chuyển đổi theo tuần: tử số là số `visitor_id` duy nhất có ít nhất một đơn thanh toán thành công trong tuần; mẫu số là số `visitor_id` duy nhất có phiên truy cập trong tuần; dùng cùng múi giờ Asia/Ho_Chi_Minh; chỉ tính khách đến từ kênh tự nhiên; loại tài khoản thử nghiệm. Trả bảng tử số, mẫu số, tỷ lệ và ghi rõ tuần thiếu dữ liệu.”

## Vì sao prompt sau tốt hơn

Chỉ số được định nghĩa bằng tử số, mẫu số, thời gian, phân khúc và điều kiện loại trừ; kết quả có thể tái lập.

## Mẫu tái sử dụng

> “Chỉ số = [tử số] / [mẫu số]. Đơn vị phân tích: [..]. Thời gian/múi giờ: [..]. Bộ lọc: [..]. Loại trừ: [..]. Xuất cả tử số và mẫu số để kiểm tra.”

## Kiểm tra đầu ra

Đối chiếu với định nghĩa KPI của tổ chức; tỷ lệ mẫu số nhỏ cần được cảnh báo.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
