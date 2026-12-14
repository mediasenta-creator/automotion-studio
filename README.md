# AutoMotion Studio

Trình dựng video tự động định dạng dọc 9:16, chạy trực tiếp trên trình duyệt.

## Tính năng
- Nhận dạng âm thanh qua Groq Whisper Large v3 Turbo trên máy chủ, không tải model về điện thoại; chia đoạn 60 giây và xử lý song song tối đa 3 đoạn.
- Chỉnh sửa transcript có mốc thời gian.
- Tạo storyboard ngữ nghĩa qua AI API Manager; đổi phương án riêng từng cảnh và duyệt từng cảnh.
- Xem trước chuyển động Canvas, thêm ảnh/video cho từng cảnh.
- Duyệt từng cảnh, chỉ ghép cảnh đã duyệt, xem trước và xuất video WebM có âm thanh.

## Chạy
Triển khai qua GitHub Pages. Lần đầu, trình duyệt cần tải model Whisper; nên dùng Chrome/Edge mới và có kết nối mạng.

## Triển khai
Workflow tại `.github/workflows/pages.yml`. Nếu chưa tự chạy, vào Settings → Pages → Build and deployment, chọn GitHub Actions.

## Giới hạn hiện tại
Xuất video hiện là WebM, chưa có MP4. API ảnh/video có thể trả job bất đồng bộ; giao diện theo dõi và tải job chưa hoàn thiện. Cần kiểm thử thực tế trên thiết bị và trình duyệt đích.


## Cấu hình AI

Storyboard không còn nhận API Key trực tiếp từ trình duyệt. Thêm provider/API Key trong `ai-manager.html`; khóa được mã hóa và lưu ở backend Supabase. Trước khi thêm key, tạo `AI_MANAGER_ADMIN_TOKEN` và `AI_MANAGER_MASTER_KEY` trong Supabase Edge Function Secrets. Xem [AI_API_MANAGER_SETUP.md](./AI_API_MANAGER_SETUP.md) để làm theo từng bước.

## AI API Manager — Free-First Smart Rotation

Mở `ai-manager.html` từ website để quản lý nhiều nhà cung cấp và API Key. Paid fallback tắt mặc định; quota được ghi nhận nội bộ và có thể khai báo quota/reset khi nhà cung cấp không công bố số dư chính xác.

Whisper hiện dùng WebGPU + fp16 khi trình duyệt hỗ trợ; nếu khởi tạo WebGPU thất bại sẽ chuyển sang WASM + q8. Âm thanh được chia thành các đoạn 24 giây và cập nhật transcript từng phần. Hiệu năng thực tế phụ thuộc GPU, trình duyệt và dung lượng file.

**Lưu ý:** quyền dùng Gemini API Free Tier phụ thuộc trạng thái dự án/tài khoản Google và hạn mức hiện hành; tạo API key không đồng nghĩa chắc chắn có quota miễn phí.


## Nhận dạng âm thanh tốc độ cao

Whisper Tiny chạy cục bộ trên trình duyệt đã được thay bằng Groq Audio Transcriptions với model `whisper-large-v3-turbo`. Trình duyệt chuẩn hóa audio thành WAV mono 16 kHz, chia đoạn 60 giây và gửi tối đa 3 đoạn song song qua Edge Function `ai-manager`. Kết quả giữ timestamp từng đoạn để dùng cho storyboard. Cần thêm ít nhất một Groq API key trong AI Manager; hiện tại cơ sở dữ liệu AI Manager chưa có key Groq nào được bật. Không thể xác nhận tốc độ thực tế hoặc chạy thử end-to-end cho đến khi có key. Audio được gửi tới Groq để nhận dạng, thay vì xử lý hoàn toàn trên thiết bị.


AI API Manager hỗ trợ nhập key hàng loạt và theo dõi quota còn lại khi provider trả quota headers. Xem [AI_API_MANAGER_SETUP.md](./AI_API_MANAGER_SETUP.md) để biết định dạng import.
