Phần 1 - Phân tích logic
1. Phân tích ưu và nhược điểm

| Đặc điểm   | SOAP (Simple Object Access Protocol)                             | REST (Representational State Transfer)                           |
|------------|------------------------------------------------------------------|------------------------------------------------------------------|
| Định dạng  | Chỉ sử dụng XML. Chặt chẽ,có Schema (WSDL) rõ ràng.              | Đa dạng: JSON, XML, Plain Text. JSON cực kỳ nhẹ.                 |
| Giao thức  | Chạy trên HTTP, SMTP, TCP, v.v.                                  | Chủ yếu chạy trên HTTP/HTTPS.                                    |
| Bảo mật    | WS-Security: Bảo mật cấp độ thông điệp, hỗ trợ ACID giao dịch.   | SSL/TLS và Token-based (JWT). Bảo mật mức độ đường truyền.       |
| Trạng thái | Stateful: Hỗ trợ lưu trạng thái giao dịch phức tạp.              | Stateless: Mỗi request là độc lập, dễ mở rộng.                   |
| Hiệu suất  | Chậm hơn do overhead của XML lớn và cần nhiều tài nguyên xử lý.  | Nhanh, nhẹ, phù hợp với các thiết bị di động có băng thông yếu.  |


2. Đề xuất kiến trúc

Hệ thống Legacy (Core Banking): Sử dụng SOAP.
Hệ thống Microservices (Web/Mobile): Sử dụng REST.
Lý do: Core Banking cần sự an toàn tuyệt đối và tính toàn vẹn (ACID), 
điều mà các tiêu chuẩn WS-Security của SOAP đáp ứng rất tốt. 
Ngược lại, Web/Mobile App cần tốc độ phản hồi nhanh và khả năng scale 
theo số lượng người dùng tăng đột biến, điều mà kiến trúc Stateless của REST làm tốt nhất.


Phần 2 - Thực thi: Báo cáo phân tích kiến trúc
I. Đề xuất cho Hệ thống Legacy Core Banking: Lựa chọn SOAP
Lý do cụ thể:
Tính toàn vẹn giao dịch (ACID): SOAP hỗ trợ giao dịch phân tán (WS-AtomicTransaction),
đảm bảo rằng nếu một bước trong quy trình chuyển tiền lỗi, 
toàn bộ giao dịch sẽ rollback, tránh mất mát dữ liệu tài chính.
Bảo mật chuẩn doanh nghiệp: Với các tiêu chuẩn như WS-Security, 
SOAP cho phép ký số và mã hóa trực tiếp vào nội dung thông điệp XML, 
đảm bảo an toàn ngay cả khi dữ liệu đi qua các trạm trung gian.
Tính chặt chẽ: File WSDL (Web Services Description Language) hoạt động như một "hợp đồng"
không thể phá vỡ giữa các hệ thống cũ, giúp giảm thiểu lỗi do sai lệch cấu trúc dữ liệu.

II. Đề xuất cho Hệ thống Microservices: Lựa chọn REST
Lý do cụ thể:
Hiệu suất và Tốc độ: Sử dụng JSON giúp giảm kích thước gói tin đáng kể so với XML của SOAP,
giúp ứng dụng di động tải dữ liệu nhanh hơn, tiết kiệm pin và băng thông cho người dùng.
Khả năng mở rộng (Scalability): Vì REST là Stateless (không lưu trạng thái trên server),
chúng ta có thể dễ dàng thêm hàng trăm server mới để gánh tải mà không lo lắng về việc đồng bộ hóa session.
Phát triển nhanh (Agility): REST rất dễ học, dễ debug và có cộng đồng thư viện hỗ trợ cực lớn,
giúp startup/công ty tung ra tính năng mới chỉ trong vài ngày.

III. Tổng hợp khái niệm cốt lõi (Glossary)
SOAP (Simple Object Access Protocol): Giao thức dựa trên XML để trao đổi thông tin giữa các máy tính, tập trung vào các quy chuẩn chặt chẽ và tính an toàn.
REST (Representational State Transfer): Một kiểu kiến trúc (không phải giao thức) tận dụng các phương thức HTTP (GET, POST, PUT, DELETE) để quản lý tài nguyên.
WSDL (Web Services Description Language): File XML mô tả chi tiết các hàm, tham số và cách thức gọi đến một SOAP Web Service.
JSON (JavaScript Object Notation): Định dạng dữ liệu nhẹ, dạng cặp "khóa-giá trị", là tiêu chuẩn vàng cho các API hiện đại.
Idempotent: Tính chất mà một thao tác khi thực hiện nhiều lần vẫn trả về cùng một kết quả (Đặc biệt quan trọng trong PUT và DELETE của REST).
Statelessness: Nguyên tắc server không lưu giữ bất kỳ thông tin nào về ngữ cảnh của client giữa các lần gọi API.