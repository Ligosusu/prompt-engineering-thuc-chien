# Prompt Engineering thực chiến

Bộ kỹ thuật tự biên soạn giúp viết prompt rõ mục tiêu, đầu vào, ràng buộc và định dạng đầu ra cho các tác vụ viết lách, lập trình, phân tích dữ liệu, marketing và học tập. Mỗi bài có prompt trước/sau, lý do cải thiện, mẫu tái sử dụng và bước kiểm chứng.

> Prompt tốt không bảo đảm câu trả lời đúng. Hãy kiểm tra dữ liệu, mã, số liệu, nguồn và tuyên bố trước khi sử dụng; không đưa mật khẩu, khóa API hay dữ liệu cá nhân nhạy cảm vào công cụ chưa được phê duyệt.

## Mục lục
- [Viết lách](docs/viet-lach/)
  - [Nêu rõ mục tiêu và độc giả](docs/viet-lach/muc-tieu-va-doc-gia.md)
  - [Chỉ định cấu trúc đầu ra](docs/viet-lach/chi-tiet-dau-ra.md)
  - [Điều khiển giọng điệu bằng đặc điểm quan sát được](docs/viet-lach/kiem-soat-giong-dieu.md)
  - [Yêu cầu lập dàn ý trước khi viết dài](docs/viet-lach/lap-dan-y-truoc-khi-viet.md)
- [Lập trình](docs/lap-trinh/)
  - [Mô tả lỗi bằng bước tái hiện](docs/lap-trinh/bao-cao-loi-co-the-tai-hien.md)
  - [Nêu hợp đồng đầu vào/đầu ra và phạm vi sửa](docs/lap-trinh/dat-yeu-cau-va-gioi-han-code.md)
  - [Biến yêu cầu thành kiểm thử chấp nhận](docs/lap-trinh/yeu-cau-test-bang-tieu-chi.md)
  - [Refactor có ràng buộc bảo toàn hành vi](docs/lap-trinh/refactor-bao-toan-hanh-vi.md)
- [Phân tích dữ liệu](docs/phan-tich-du-lieu/)
  - [Cung cấp lược đồ và định nghĩa cột](docs/phan-tich-du-lieu/mo-ta-luoc-do-du-lieu.md)
  - [Định nghĩa rõ chỉ số, mẫu số và bộ lọc](docs/phan-tich-du-lieu/dinh-nghia-chi-so.md)
  - [So sánh nhóm có cùng điều kiện](docs/phan-tich-du-lieu/phan-khuc-va-so-sanh-cong-bang.md)
  - [Bắt buộc kiểm tra tính hợp lý và độ bất định](docs/phan-tich-du-lieu/yeu-cau-kiem-tra-tinh-hop-ly.md)
- [Marketing](docs/marketing/)
  - [Mô tả phân khúc theo nhu cầu, tránh persona hư cấu](docs/marketing/chan-dung-va-nhu-cau-khach.md)
  - [Viết đề xuất giá trị với tuyên bố có căn cứ](docs/marketing/de-xuat-gia-tri-co-bang-chung.md)
  - [Tạo biến thể nội dung có giả thuyết thử nghiệm](docs/marketing/tao-bien-the-noi-dung.md)
  - [Điều chỉnh nội dung theo kênh](docs/marketing/viet-noi-dung-theo-kenh.md)
- [Học tập](docs/hoc-tap/)
  - [Dùng AI như gia sư gợi mở thay vì đưa đáp án](docs/hoc-tap/gia-su-goi-mo.md)
  - [Yêu cầu giải thích theo trình độ và kiểm tra hiểu](docs/hoc-tap/giai-thich-theo-trinh-do.md)
  - [Tạo câu hỏi truy hồi thay vì chỉ tóm tắt](docs/hoc-tap/kiem-tra-truy-hoi.md)
  - [Tạo lộ trình luyện tập tăng dần](docs/hoc-tap/hoc-theo-tang-do-kho.md)

## Cấu trúc thư mục

```text
.
├── README.md
└── docs
    ├── viet-lach/          # Viết bài, định dạng, giọng điệu, dàn ý
    ├── lap-trinh/           # Gỡ lỗi, đặc tả, test, refactor
    ├── phan-tich-du-lieu/   # Lược đồ, KPI, so sánh, kiểm chứng
    ├── marketing/           # Nhu cầu, tuyên bố, thử nghiệm, kênh
    └── hoc-tap/             # Gia sư, giải thích, ôn tập, luyện tập
```

## Khung prompt tổng quát

```text
Mục tiêu: [việc cần hoàn thành]
Bối cảnh/độc giả: [ai dùng, kiến thức nền]
Đầu vào/nguồn được phép: [dữ liệu hoặc tài liệu]
Ràng buộc: [phạm vi, điều không được làm, quyền riêng tư]
Định dạng đầu ra: [cấu trúc, độ dài, ngôn ngữ]
Khi thiếu dữ liệu: [hỏi lại / ghi rõ giả định / đánh dấu chưa biết]
Kiểm chứng: [tiêu chí, test, đối chiếu nguồn]
```

## Cách cải thiện prompt

1. Thử prompt ngắn để xác định mục tiêu, rồi bổ sung bối cảnh cần thiết.
2. Chỉ đưa dữ liệu tối thiểu được phép; ẩn thông tin nhận dạng khi có thể.
3. Nêu điều kiện thành công và cách trình bày kết quả.
4. Yêu cầu mô hình ghi giả định, điểm chưa biết và điều cần xác minh.
5. Đánh giá đầu ra theo tiêu chí, không chỉ theo văn phong trôi chảy.

## Lưu ý an toàn

Rà soát mã trước khi chạy, xác minh các kết luận phân tích với dữ liệu gốc, duyệt tuyên bố marketing trước khi xuất bản và không gửi bí mật kinh doanh hoặc dữ liệu cá nhân vào hệ thống chưa được tổ chức phê duyệt.
