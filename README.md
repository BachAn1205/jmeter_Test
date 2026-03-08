# Báo cáo Kiểm thử Hiệu năng với JMeter

## 1. Mục tiêu
- Sử dụng JMeter để đánh giá hiệu năng của website `[Điền tên website, VD wikipedia.org]`
- Kiểm tra các chỉ số về thời gian phản hồi (Response Time), thông lượng (Throughput) và tỷ lệ lỗi (Error Rate) dưới các mức tải khác nhau.

## 2. Thiết kế kịch bản (Test Cases)
Website được kiểm thử `[Điền URL website]`

### Kịch bản 1 Kịch bản cơ bản
- Số lượng user (Threads) 10
- Loop Count 5
- Hành vi Gửi HTTP GET đến Trang chủ.

### Kịch bản 2 Kịch bản tải nặng
- Số lượng user (Threads) 50
- Ramp-up Period 30 giây
- Hành vi Gửi HTTP GET đến Trang con (VD `wikiSoftware_testing`).

### Kịch bản 3 Kịch bản tùy chỉnh
- Số lượng user (Threads) 20
- Thời gian chạy (Duration) 60 giây
- Hành vi Gửi HTTP GET đến 2 trang con khác nhau.

## 3. Kết quả kiểm thử (Summary Report)

 <img width="1532" height="859" alt="image" src="https://github.com/user-attachments/assets/90e4f9e8-8fee-4b3f-94d3-2fdb7505a08a" />
(Hoặc đính kèm link file CSV)

### Bảng phân tích các chỉ số chính
 Kịch bản  Request  Average Response Time (ms)  Error Rate (%)  Throughput (reqsec) 
----------------------------------------------------------------------------------------
| TG1 - Cơ bản      |	Trang chủ  		   |	156  |	100.00%    |	3.39   |
| TG2 - Tải nặng    |	Trang Software Testing     |	55   |	100.00%    |	1.73   |
| TG3 - Tùy chỉnh   |	Trang JMeter  		   |	55   |	100.00%    |	178.00 |
| TG3 - Tùy chỉnh   |	Trang Performance Testing  |	55   |	100.00%    |	179.95 |
----------------------------------------------------------------------------------------

(Lưu ý Số liệu trên được trích xuất từ tổng cộng 21.486 mẫu requests) [1].

## 4. Phân tích và Kết luận
- Response Time (Thời gian phản hồi) Nhìn chung, hệ thống có thời gian phản hồi trung bình cao nhất ở Trang chủ với mức 156 ms, trong khi các trang con (Software Testing, JMeter, Performance Testing) đều có thời gian phản hồi trung bình rất thấp ở mức 55 ms [1].
- Error Rate (Tỷ lệ lỗi) Tỷ lệ lỗi là 100.00% trên tổng số 21.486 requests của tất cả các kịch bản [1]. Điều này cho thấy server không xử lý thành công bất kỳ request nào, có thể do bị chặn bởi rate limit (lỗi 429), sai URLtham số (lỗi 404), hoặc lỗi máy chủ (500).
- Throughput (Thông lượng) Hệ thống đạt mức thông lượng cao nhất là khoảng 179.95 requestsec ở Trang Performance Testing và 178.00 requestsec ở trang JMeter trong kịch bản 3 [1]. Tổng thông lượng của toàn bộ bài test đạt 358.34 requestsec [1].
- Kết luận Do tỷ lệ lỗi lên tới 100%, hệ thống chưa thể hiện được khả năng chịu tải thực tế với các request hợp lệ [1]. Việc thời gian phản hồi thấp (chỉ khoảng 55ms) nhiều khả năng là do request bị từ chối hoặc chặn lại ngay lập tức trước khi server kịp xử lý nội dung [1]. Cần xem xét lại cấu hình kịch bản (URL, Header, Auth Token) hoặc nới lỏng giới hạn API (rate limit) của máy chủ trước khi chạy lại bài kiểm thử.
