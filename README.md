# AutoMotion Studio

Trình dựng video tự động định dạng dọc 9:16, chạy trực tiếp trên trình duyệt.

## Tính năng
- Nhập audio và nhận dạng lời nói cục bộ bằng Whisper Tiny qua Transformers.js.
- Chỉnh sửa transcript có mốc thời gian.
- Tự chia cảnh và tạo storyboard theo luật/nhận diện từ khóa.
- Xem trước chuyển động Canvas, thêm ảnh/video cho từng cảnh.
- Duyệt từng cảnh hoặc duyệt toàn bộ, xem trước và xuất video WebM có âm thanh.

## Chạy
Triển khai qua GitHub Pages. Lần đầu, trình duyệt cần tải model Whisper; nên dùng Chrome/Edge mới và có kết nối mạng.

## Triển khai
Workflow tại `.github/workflows/pages.yml`. Nếu chưa tự chạy, vào Settings → Pages → Build and deployment, chọn GitHub Actions.

## Giới hạn hiện tại
Storyboard hiện tạo bằng luật và từ khóa, chưa phải AI tạo kịch bản ngữ nghĩa qua backend. Xuất video hiện là WebM, chưa có MP4. Cần kiểm thử thực tế trên thiết bị và trình duyệt đích trước khi coi là bản phát hành ổn định.

