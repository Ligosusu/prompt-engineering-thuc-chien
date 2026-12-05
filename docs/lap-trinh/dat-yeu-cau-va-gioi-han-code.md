# Nêu hợp đồng đầu vào/đầu ra và phạm vi sửa

## Khi nào dùng

Dùng khi cần viết tính năng mới nhưng muốn tránh sửa lan sang phần không liên quan.

## Ví dụ trước

> “Viết API quản lý người dùng.”

## Ví dụ sau

> “Thêm hàm TypeScript `normalizePhone(input: string): string | null` cho số điện thoại Việt Nam ở định dạng người dùng nhập. Phạm vi: loại bỏ dấu cách, dấu chấm, ngoặc và dấu gạch; chấp nhận tiền tố +84 hoặc 0; trả null nếu chuỗi rỗng/không hợp lệ theo quy tắc nêu trong TODO. Không gọi mạng, không lưu dữ liệu, không thêm package. Trả mã hàm, giả định và 5 ví dụ input/output. Chưa sửa file khác.”

## Vì sao prompt sau tốt hơn

Hợp đồng hàm, phạm vi và điều cấm giúp lời giải có thể kiểm thử, tránh mở rộng chức năng ngoài yêu cầu.

## Mẫu tái sử dụng

> “Tạo/sửa [đơn vị mã] bằng [ngôn ngữ/phiên bản]. Đầu vào: [..]; đầu ra: [..]; quy tắc lỗi: [..]. Không làm: [..]. Tương thích với [..]. Trả về [mã + giả định + hướng dẫn kiểm thử].”

## Kiểm tra đầu ra

Rà soát xử lý dữ liệu sai, biên và riêng tư; không chạy mã chưa hiểu trong môi trường có quyền truy cập thật.

### Checklist

- [ ] Mục tiêu và đầu ra cần thiết đã rõ.
- [ ] Bối cảnh đủ nhưng không lộ thông tin nhạy cảm.
- [ ] Ràng buộc quan trọng được nêu rõ.
- [ ] Đầu ra được kiểm chứng trước khi dùng.
