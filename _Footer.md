# Hướng dẫn sử dụng n8n.
## Cài đặt n8n. 
### Cài đặt trên VPS.
## Hướng dẫn các tham số của node:
### Node Webhook.
    Node Webhook trong n8n là một trong những node quan trọng nhất, đặc biệt là khi bạn muốn các dịch vụ bên ngoài (như Zalo OA) kích hoạt workflow của bạn theo thời gian thực. Node này đóng vai trò là "điểm vào" (entry point) cho workflow.

### Dưới đây là giải thích chi tiết các cấu hình chính của Node "Webhook":

Giải thích chi tiết cấu hình Node "Webhook" trong n8n
Khi bạn thêm một node "Webhook" vào workflow và click vào nó, bạn sẽ thấy các phần cấu hình chính trong tab "Parameters" (Tham số):

I. Basic Settings (Cài đặt cơ bản)
HTTP Method (Phương thức HTTP):

Xác định phương thức HTTP mà webhook của bạn sẽ lắng nghe.

GET: Thường được sử dụng để kiểm tra kết nối webhook hoặc cho các yêu cầu đọc dữ liệu đơn giản. Một số dịch vụ dùng GET cho "ping" hoặc "verify" webhook (như Facebook Messenger).

POST: Phương thức phổ biến nhất cho webhook. Dịch vụ gửi dữ liệu đến endpoint của bạn thông qua một yêu cầu POST. Đây là phương thức mà Zalo OA sử dụng để gửi sự kiện (ví dụ: tin nhắn mới, quan tâm OA).

PUT, DELETE, PATCH: Ít phổ biến hơn cho webhook thông thường, thường dùng trong các API RESTful đầy đủ.

Lựa chọn của bạn: Đối với Zalo OA, bạn chọn POST.

Path (Đường dẫn):

Đây là phần cuối cùng của URL webhook duy nhất của bạn. Bạn tự định nghĩa tên đường dẫn này.

Ví dụ: Nếu URL n8n của bạn là https://your-n8n.com/webhook/ và bạn đặt Path là zalo-analyzer, thì URL đầy đủ sẽ là https://your-n8n.com/webhook/zalo-analyzer.

Lưu ý: Path phải là duy nhất cho mỗi webhook trong n8n.

Authentication (Xác thực):

Cách bạn muốn dịch vụ gửi webhook xác thực khi gửi dữ liệu đến n8n của bạn.

None: Không yêu cầu xác thực. Bất kỳ ai biết URL đều có thể gửi dữ liệu. Zalo OA không yêu cầu xác thực cho webhook gửi đi, vì vậy bạn chọn None ở đây.

Basic Auth: Yêu cầu username và password trong header Authorization.

Header Auth: Yêu cầu một header cụ thể với một giá trị khóa bí mật (ví dụ: X-Hub-Signature).

Query Auth: Yêu cầu một tham số truy vấn (query parameter) cụ thể với một giá trị khóa bí mật (ví dụ: ?secret=your_key).

OAuth2: Cho phép xác thực bằng token OAuth2.

Quan trọng: Nếu dịch vụ gửi webhook (ví dụ: GitHub Webhooks) yêu cầu một "Webhook Secret" hoặc "Shared Secret", bạn sẽ cần sử dụng node "Set" hoặc "Code" sau webhook để tự xác minh chữ ký (signature) thay vì dùng chức năng Authentication của node Webhook.

II. Options (Các tùy chọn)
Phần này kiểm soát cách node Webhook phản hồi lại yêu cầu HTTP mà nó nhận được.

Response Mode (Chế độ phản hồi):

Respond Automatically: Đây là chế độ mặc định và thường được sử dụng. Node Webhook sẽ tự động gửi phản hồi HTTP (thường là 200 OK với body rỗng) ngay lập tức sau khi nhận yêu cầu và trước khi workflow của bạn hoàn thành xử lý.

Lý do sử dụng: Nhiều dịch vụ (bao gồm Zalo) yêu cầu phản hồi nhanh chóng (trong vài giây) để xác nhận đã nhận được webhook. Nếu không phản hồi kịp, dịch vụ đó có thể nghĩ rằng webhook không thành công và thử gửi lại nhiều lần.

Respond to Webhook: Workflow sẽ chờ đến khi một node "Respond to Webhook" được thực thi trong workflow để gửi phản hồi HTTP.

Lý do sử dụng: Khi bạn muốn phản hồi webhook bằng một dữ liệu hoặc status code tùy chỉnh được tạo ra sau khi một phần (hoặc toàn bộ) workflow đã được xử lý.

Last Node: Workflow sẽ đợi cho đến khi node cuối cùng của nhánh workflow được kết nối với node Webhook này thực thi xong. Output của node cuối cùng đó sẽ được sử dụng làm phản hồi HTTP.

Lý do sử dụng: Thường dùng cho các API endpoint đơn giản, nơi toàn bộ logic nằm trong workflow và kết quả của node cuối cùng chính là phản hồi mong muốn.

Response Code (Mã phản hồi):

Mã trạng thái HTTP mà node Webhook sẽ trả về (ví dụ: 200 OK, 204 No Content, 400 Bad Request).

Chỉ khả dụng khi Response Mode là Respond Automatically.

Lựa chọn của bạn: Mặc định là 200 OK, đây là phản hồi chuẩn để xác nhận thành công.

Response Headers (Các tiêu đề phản hồi):

Cho phép bạn thêm các HTTP Header tùy chỉnh vào phản hồi của webhook.

Chỉ khả dụng khi Response Mode là Respond Automatically.

Response Body (Nội dung Body phản hồi):

Nội dung của body trong phản hồi HTTP.

Chỉ khả dụng khi Response Mode là Respond Automatically.

Mặc định là rỗng hoặc một chuỗi đơn giản. Bạn có thể đặt là JSON nếu muốn.

Binary Data (Dữ liệu nhị phân):

Accept Binary Data: Nếu bạn mong đợi webhook nhận dữ liệu nhị phân trực tiếp (ví dụ: file upload).

Return Binary Data: Nếu phản hồi webhook của bạn là một file nhị phân.

Batching (Xử lý theo lô):

Mode: Xác định cách n8n xử lý nhiều yêu cầu webhook đến cùng lúc.

Disabled: Mỗi webhook là một lần thực thi riêng lẻ.

Number of Items: Xử lý một số lượng yêu cầu nhất định trong một lần thực thi.

Interval: Xử lý các yêu cầu đến trong một khoảng thời gian nhất định.

Max Number of Items / Interval: Các tham số chi tiết cho chế độ Batching.

Raw Body (Body thô):

Nếu bật, n8n sẽ giữ lại toàn bộ body của yêu cầu webhook dưới dạng chuỗi thô, hữu ích cho việc xác minh chữ ký hoặc xử lý các định dạng không phải JSON/Form Data.

III. Webhook URL (URL của Webhook)
Phần này không phải là cấu hình, mà là URL thực tế mà n8n tạo ra cho webhook của bạn.

Bạn copy URL này và dán vào cài đặt webhook trên dịch vụ gửi (ví dụ: Zalo OA Manager, GitHub Webhooks, v.v.).

URL này sẽ thay đổi khi bạn thay đổi "Path" hoặc "Authentication" của node Webhook.

Node Webhook là một điểm khởi đầu mạnh mẽ cho rất nhiều workflow tự động hóa trong n8n. Việc hiểu cách cấu hình nó (đặc biệt là HTTP Method, Path và Response Mode) là chìa khóa để nhận và phản hồi webhook một cách hiệu quả.