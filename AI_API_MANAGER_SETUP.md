# AI API Manager — Free-First Smart Rotation

## Mục tiêu

Một bộ định tuyến dùng chung cho AutoMotion Studio. Mỗi tác vụ được lọc theo capability, sau đó ưu tiên:

1. `unlimited_free` — chỉ đánh dấu khi đã xác minh gói thực sự không giới hạn.
2. `free_daily` — quota miễn phí theo ngày.
3. `trial_credit` — credit dùng thử có hạn.
4. `paid` — bị loại khỏi luồng tự động theo mặc định.

Trong cùng nhóm, hệ thống xét priority và mức sử dụng nội bộ. HTTP 429 đưa key vào cooldown; HTTP 401/403 đánh dấu lỗi xác thực; lỗi sẽ làm router thử key/provider tương thích kế tiếp. Paid fallback mặc định tắt.

## Các phần đã triển khai

- Supabase tables: `ai_manager_providers`, `ai_manager_models`, `ai_manager_api_keys`, `ai_manager_usage_daily`, `ai_manager_request_logs`, `ai_manager_settings`.
- RLS bật trên tất cả bảng; không cấp quyền đọc/ghi cho anon hoặc authenticated. Edge Function dùng service role ở backend.
- Edge Function `ai-manager`: quản lý provider/key, mã hóa API key bằng AES-GCM, thống kê request và điều phối provider.
- Edge Function `automotion-storyboard` v5: gửi prompt storyboard tới `ai-manager` thay vì nhận Gemini API Key từ trình duyệt.
- Trang quản trị `ai-manager.html`, liên kết từ phần cài đặt trong Studio.
- Paid fallback tắt mặc định; giới hạn public mặc định 60 request thành công/ngày cho toàn bộ website.

## Provider adapters hiện có

| Nhóm | Nhà cung cấp | Capability / ghi chú |
|---|---|---|
| Văn bản | Gemini | Chat, viết, tóm tắt, dịch, phân tích, code |
| Văn bản | Groq | OpenAI-compatible chat |
| Văn bản | OpenRouter | OpenAI-compatible chat |
| Văn bản | SambaNova | OpenAI-compatible chat |
| Văn bản | NVIDIA NIM | OpenAI-compatible chat |
| Văn bản | Mistral | OpenAI-compatible chat |
| Văn bản | Cerebras | OpenAI-compatible chat |
| Văn bản | Z.AI | OpenAI-compatible chat |
| Văn bản | Cohere | Chat |
| Tìm kiếm | Tavily, Serper, Exa, Brave Search | Search / research |
| Hình ảnh | Cloudflare Workers AI | Cần Account ID + model ID |
| Hình ảnh | fal.ai, Replicate | Tạo tác vụ ảnh; một số model trả job ID |
| Video | fal.ai, Replicate | Tạo tác vụ video; kết quả có thể là job bất đồng bộ |
| Xử lý video | FFmpeg trong workflow dựng | Không tiêu thụ AI API |

Provider video khác đang hiển thị trong danh mục nhưng chưa có adapter sẽ không được coi là lựa chọn hoạt động. Danh mục model và quota thay đổi theo tài khoản; phải nhập đúng model ID và giới hạn được nhà cung cấp công bố. Hệ thống không tự suy đoán quota chính xác.

## Cấu hình bắt buộc trước khi dùng

Mở Supabase → Edge Functions → Secrets:

https://supabase.com/dashboard/project/tcdvwbqvtjfyskehhllm/functions/secrets

Tạo hai secrets:

- `AI_MANAGER_ADMIN_TOKEN`: chuỗi ngẫu nhiên tối thiểu 24 ký tự. Dùng để mở trang quản trị.
- `AI_MANAGER_MASTER_KEY`: chuỗi ngẫu nhiên tối thiểu 32 ký tự. Dùng làm khóa gốc mã hóa AES-GCM ở backend.

Không dùng chung hai chuỗi nếu có thể. Không đưa hai secret vào GitHub, HTML hoặc trình duyệt. Nếu thay `AI_MANAGER_MASTER_KEY`, các key đã mã hóa bằng master key cũ sẽ không giải mã được; phải giải mã/mã hóa lại trước khi đổi.

Sau khi thêm secrets, mở trang `ai-manager.html`, nhập `AI_MANAGER_ADMIN_TOKEN`, kết nối và thêm API Key. API Key được gửi tới Edge Function qua HTTPS và mã hóa trước khi lưu vào Supabase. Không có API Key thô trong response quản trị.

## Thêm key

- Có thể nhập hàng loạt Gemini theo định dạng `email|API_KEY`; nhà cung cấp khác dùng định dạng `provider|label|account|project|model|tier|dailyLimit|priority|API_KEY|capabilities`.
- Có thể nhập các Gemini key cũ đang nằm trong localStorage bằng nút chuyển dữ liệu trong trang quản trị. Việc nhập không tự xóa bản cũ trong trình duyệt.
- Khi provider trả quota headers, router lưu số request/token còn lại và thời điểm reset; nếu provider không công bố, hệ thống ước tính từ giới hạn ngày do quản trị viên khai báo.

- Mỗi Gemini key nên gắn đúng tài khoản Google và project độc lập.
- Nhập model ID chính xác theo nhà cung cấp.
- Chọn capability tương ứng.
- Nhập daily request limit khi nhà cung cấp công bố hạn mức; nhập quota reset và ngày hết hạn nếu biết.
- Chỉ chọn `unlimited_free` khi đã xác minh. Nếu không, chọn `free_daily`.
- Đặt priority nhỏ hơn cho key muốn ưu tiên trong cùng nhóm.

## Lưu ý vận hành

- Quota nội bộ là ước tính dựa trên request được router ghi nhận. Một số provider không cung cấp endpoint quota chính xác.
- 429 được đưa vào cooldown tạm thời; reset chính xác chỉ có khi provider cung cấp header/metadata hoặc quản trị viên nhập thời điểm reset.
- Các tác vụ ảnh/video có thể trả job ID; trang quản trị hiện quản lý key/điều phối, chưa phải giao diện theo dõi và tải mọi job bất đồng bộ.
- Không bật paid fallback nếu chưa chấp nhận chi phí phát sinh.
- Endpoint gateway có giới hạn request công khai toàn website; cần đăng nhập/ủy quyền người dùng trước khi mở rộng ra website nhiều khách hàng.
- Sau khi đổi master key, phải bảo toàn khả năng giải mã các key hiện có.
