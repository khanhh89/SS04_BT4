# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án lựa chọn

**Phương án B**

## Giải thích lý do lựa chọn

Phương án B là lựa chọn tối ưu nhất vì áp dụng đúng tư duy **Iterative Prompting** và cung cấp đầy đủ thông tin kỹ thuật cần thiết để AI cải thiện thuật toán.

Prompt này chỉ rõ:

* Vấn đề hiện tại: thuật toán đệ quy có độ phức tạp rất lớn (**O(2^N)**), gây treo chương trình khi `n = 50`.
* Nguyên nhân: các lời gọi đệ quy bị lặp lại rất nhiều lần.
* Giải pháp mong muốn: sử dụng **Dynamic Programming (Memoization hoặc Tabulation)**.
* Mục tiêu hiệu năng cụ thể: giảm độ phức tạp thời gian xuống **O(N)**.
* Ràng buộc kỹ thuật: giữ nguyên kiểu dữ liệu trả về là `long`.
* Yêu cầu về độ phức tạp bộ nhớ: **O(1)** hoặc **O(N)**.

Nhờ các thông tin này, AI không cần suy đoán mà có thể sinh ra đúng thuật toán được yêu cầu ngay trong lần phản hồi tiếp theo.

Đây là ví dụ điển hình của quy trình:

**Đánh giá kết quả → Xác định điểm chưa tối ưu → Đưa ra yêu cầu cải tiến cụ thể → Nhận phiên bản tốt hơn**

## Nhược điểm của phương án A

### Nội dung

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

Prompt này quá chung chung.

Các vấn đề:

* Không nêu rõ thuật toán hiện tại đang có độ phức tạp bao nhiêu.
* Không chỉ rõ mục tiêu tối ưu cần đạt được.
* Không yêu cầu sử dụng Dynamic Programming.
* Không có ràng buộc về kiểu dữ liệu hoặc độ phức tạp.

Hệ quả là AI có thể:

* Sinh thuật toán khác nhưng chưa tối ưu.
* Chuyển sang đệ quy có cache hoặc cách khác không đúng mong muốn.
* Trả lời theo nhiều hướng khác nhau, thiếu tính nhất quán.

## Nhược điểm của phương án C

### Nội dung

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

Prompt này tập trung sai vấn đề.

Nguyên nhân khiến chương trình chậm không phải do thiếu xử lý song song mà do thuật toán đệ quy có độ phức tạp **O(2^N)**.

Dù sử dụng Stream API hoặc Parallel Stream thì:

* Thuật toán nền vẫn không hiệu quả.
* Chi phí tạo luồng và đồng bộ hóa có thể còn làm chương trình chậm hơn.
* Không giải quyết được nguyên nhân cốt lõi là số lượng lời gọi đệ quy khổng lồ.

Trong tối ưu thuật toán, việc giảm độ phức tạp từ **O(2^N)** xuống **O(N)** quan trọng hơn nhiều so với việc cố gắng song song hóa một thuật toán kém hiệu quả.

## Kết luận

Theo kỹ thuật **Iterative Prompting**, phương án **B** là lựa chọn đúng nhất vì cung cấp:

* Vấn đề cụ thể.
* Thông số độ phức tạp hiện tại.
* Mục tiêu tối ưu mong muốn.
* Thuật toán cần áp dụng.
* Các ràng buộc kỹ thuật rõ ràng.

Nhờ đó AI có đủ ngữ cảnh để tạo ra phiên bản Fibonacci sử dụng **Dynamic Programming** với hiệu năng tốt hơn rất nhiều so với giải pháp đệ quy ban đầu.
