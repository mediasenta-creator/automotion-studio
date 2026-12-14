# AutoMotion Studio

Trình dựng video tự động định dạng dọc 9:16, chạy trực tiếp trên trình duyệt.

## Tính năng
- Nhập audio và nhận dạng lời nói cục bộ bằng Whisper Tiny qua Transformers.js.
- Chỉnh sửa transcript có mốc thời gian.
- Tạo storyboard ngữ nghĩa bằng Gemini AI; đổi phương án riêng từng cảnh và duyệt từng cảnh.
- Xem trước chuyển động Canvas, thêm ảnh/video cho từng cảnh.
- Duyệt từng cảnh, chỉ ghép cảnh đã duyệt, xem trước và xuất video WebM có âm thanh.

## Chạy
Triển khai qua GitHub Pages. Lần đầu, trình duyệt cần tải model Whisper; nên dùng Chrome/Edge mới và có kết nối mạng.

## Triển khai
Workflow tại `.github/workflows/pages.yml`. Nếu chưa tự chạy, vào Settings → Pages → Build and deployment, chọn GitHub Actions.

## Giới hạn hiện tại
Xuất video hiện là WebM, chưa có MP4. Cần kiểm thử thực tế trên thiết bị và trình duyệt đích trước khi coi là bản phát hành ổn định.


## Kết nối Gemini AI (bắt buộc để tạo storyboard AI)

1. Tạo API key trong từng tài khoản Google/Gemini độc lập tại https://aistudio.google.com/app/apikey. Nên tạo dự án riêng cho từng tài khoản.
2. Mở GitHub Pages → mục **Quản lý nhiều tài khoản Gemini**.
3. Dán nhiều dòng theo định dạng `email@gmail.com|API_KEY`, mỗi tài khoản một dòng, rồi bấm **Thêm API hàng loạt**. Có thể sửa, bật/tắt, xóa và đổi thứ tự ưu tiên từng tài khoản.
4. Bấm **Kiểm tra API ưu tiên**. Website dùng tài khoản theo thứ tự danh sách; khi Gemini trả lỗi quota/rate limit, tài khoản đó bị tạm hoãn và website tự thử tài khoản kế tiếp.
5. Khi thời gian thử lại đến, tài khoản được đưa lại vào vòng chọn ở yêu cầu tiếp theo. Không cần bật Anonymous sign-ins.

Edge Function `automotion-storyboard` dùng model `gemini-3.8-flash`, chỉ cho phép CORS từ GitHub Pages, nhận API key từ giao diện website qua HTTPS (có thể dự phòng bằng Supabase Secret `GEMINI_API_KEY`). Các key được lưu trong localStorage của trình duyệt, không được lưu trong Supabase hay GitHub. Vì localStorage có thể bị đọc nếu thiết bị/trình duyệt bị xâm nhập, không nhập key trên thiết bị công cộng. Hệ thống chỉ nhận diện quota khi Google trả lỗi quota/rate limit; thời gian thử lại 60 phút là khoảng chờ kiểm tra lại, không phải cam kết thời điểm Google reset. Google không cung cấp số quota còn lại chính xác cho mọi project qua API công khai, nên giao diện không giả lập số dư. Nhiều key cùng một project vẫn dùng chung quota; hãy nhập key từ các tài khoản và project độc lập.

Whisper hiện dùng WebGPU + fp16 khi trình duyệt hỗ trợ; nếu khởi tạo WebGPU thất bại sẽ chuyển sang WASM + q8. Âm thanh được chia thành các đoạn 24 giây và cập nhật transcript từng phần. Hiệu năng thực tế phụ thuộc GPU, trình duyệt và dung lượng file.

**Lưu ý:** quyền dùng Gemini API Free Tier phụ thuộc trạng thái dự án/tài khoản Google và hạn mức hiện hành; tạo API key không đồng nghĩa chắc chắn có quota miễn phí.
