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
Storyboard AI được điều phối qua AI API Manager ở backend. Xuất video hiện là WebM, chưa có MP4. Cần kiểm thử thực tế trên thiết bị và trình duyệt đích trước khi coi là bản phát hành ổn định.


## Cấu hình AI

Storyboard không còn nhận API Key trực tiếp từ trình duyệt. Thêm provider/API Key trong `ai-manager.html`; khóa được mã hóa và lưu ở backend Supabase. Trước khi thêm key, tạo `AI_MANAGER_ADMIN_TOKEN` và `AI_MANAGER_MASTER_KEY` trong Supabase Edge Function Secrets. Xem [AI_API_MANAGER_SETUP.md](./AI_API_MANAGER_SETUP.md) để làm theo từng bước.

## AI API Manager — Free-First Smart Rotation

Mở `ai-manager.html` từ website để quản lý nhiều nhà cung cấp và API Key. Xem [AI_API_MANAGER_SETUP.md](./AI_API_MANAGER_SETUP.md) để cấu hình hai Supabase secrets bắt buộc, provider adapters, quota và chính sách không tự gọi API trả phí.
