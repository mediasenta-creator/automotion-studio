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


## Kết nối Gemini AI (bắt buộc để tạo storyboard AI)

1. Tạo API key tại Google AI Studio: https://aistudio.google.com/app/apikey
2. Mở Supabase project `tcdvwbqvtjfyskehhllm` → Edge Functions → Secrets: https://supabase.com/dashboard/project/tcdvwbqvtjfyskehhllm/functions/secrets
3. Thêm secret có tên `GEMINI_API_KEY`, giá trị là API key vừa tạo. Không đưa key vào GitHub hoặc mã frontend.
4. Trong Supabase → Authentication → Sign In / Providers, bật **Anonymous sign-ins** để website có thể nhận JWT và gọi Edge Function.
5. Mở lại GitHub Pages, tải lại trang rồi tạo storyboard.

Edge Function `automotion-storyboard` dùng model `gemini-3.8-flash`, xác thực JWT (verify_jwt=true), giới hạn nguồn gọi từ GitHub Pages và đọc API key từ Supabase Secrets.

Whisper hiện dùng WebGPU + fp16 khi trình duyệt hỗ trợ; nếu khởi tạo WebGPU thất bại sẽ chuyển sang WASM + q8. Âm thanh được chia thành các đoạn 24 giây và cập nhật transcript từng phần. Hiệu năng thực tế phụ thuộc GPU, trình duyệt và dung lượng file.

**Lưu ý:** quyền dùng Gemini API Free Tier phụ thuộc trạng thái dự án/tài khoản Google và hạn mức hiện hành; tạo API key không đồng nghĩa chắc chắn có quota miễn phí.
