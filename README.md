# CỐ VẤN TỰ HỌC 360

Nền tảng hỗ trợ học sinh THPT (lớp 10–12) xây dựng thói quen tự học, lập kế hoạch, luyện tập và theo dõi tiến độ.

## Chạy thử
- Mở trực tiếp file \`index.html\` bằng trình duyệt.
- Hoặc chạy local server: \`python -m http.server 8000\`, sau đó truy cập \`http://localhost:8000\`.

## Triển khai GitHub Pages
1. Vào **Settings → Pages** của repository.
2. Trong **Build and deployment**, chọn **Deploy from a branch**.
3. Chọn branch **main**, thư mục **/(root)** rồi nhấn **Save**.
4. Đợi GitHub Pages hoàn tất triển khai. Địa chỉ thường có dạng \`https://<username>.github.io/co-van-tu-hoc-360/\`.

## Chức năng trong bản prototype
- Dashboard tổng quan học tập.
- Tạo, đánh dấu hoàn thành và xóa nhiệm vụ.
- Kho môn học và phương pháp tự học.
- Trắc nghiệm mẫu có chấm điểm.
- Cố vấn học tập theo kịch bản mẫu.
- Nhật ký học tập.
- Thống kê thời gian và tiến độ.
- Lưu dữ liệu cục bộ bằng localStorage khi chưa đăng nhập.
- Đăng ký/đăng nhập bằng email và mật khẩu qua Supabase Auth.
- Đồng bộ nhiệm vụ, nhật ký, thời gian học và số lượt luyện tập lên Supabase theo tài khoản; dữ liệu được giới hạn theo từng người dùng bằng Row Level Security.

## Giới hạn hiện tại
Đây là prototype frontend tĩnh. Chức năng tài khoản và đồng bộ dữ liệu cá nhân đã được nối với Supabase; nội dung học liệu đầy đủ, đồng bộ câu hỏi từ website quản trị và kết nối mô hình AI/API vẫn đang được phát triển. Chỉ sử dụng email cá nhân phù hợp và không dùng mật khẩu trùng với tài khoản quan trọng khác.

## Công nghệ
HTML, CSS và JavaScript thuần; không yêu cầu cài đặt package hay build tool.
