# Cung cấp lược đồ và định nghĩa cột

## Khi nào dùng

Dùng khi nhờ viết truy vấn hoặc phân tích bảng mà tên cột không đủ nói ý nghĩa.

## Ví dụ trước

> “Phân tích file đơn hàng.”

## Ví dụ sau

> “Dữ liệu có các cột: `order_id` (mã đơn, có thể lặp theo dòng sản phẩm), `created_at` (UTC), `paid_at` (UTC, rỗng nếu chưa thanh toán), `sku`, `qty`, `unit_price` (VND, trước giảm giá), `status`. Mỗi dòng là một SKU trong đơn. Hãy mô tả số đơn đã thanh toán theo tuần dựa trên `paid_at`, đếm `order_id` duy nhất. Trước khi viết truy vấn, chỉ ra cột/giả định cần xác nhận.”

## Vì sao prompt sau tốt hơn

Lược đồ, đơn vị, múi giờ và hạt dữ liệu ngăn nhầm tổng dòng với tổng đơn hoặc nhầm ngày tạo với ngày thanh toán.

## Mẫu tái sử dụng

> “Lược đồ: [cột + định nghĩa + kiểu/đơn vị]. Một dòng tương ứng [..]. Mục tiêu: [..]. Đếm/tổng theo [định nghĩa]. Múi giờ và lọc: [..]. Hỏi khi thiếu.”

## Kiểm tra đầu ra

Kiểm tra số dòng, khóa duy nhất, giá trị null và đơn vị trước khi tin kết quả.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
