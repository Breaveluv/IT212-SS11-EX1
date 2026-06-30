# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

## 2. Giải thích lý do lựa chọn (Dựa trên 5 thành phần của Prompt)
Phương án B tuân thủ chặt chẽ cấu trúc của một Prompt chuyên nghiệp, giúp AI hiểu rõ yêu cầu và hạn chế sai sót:

*   **Vai trò (Role):** "Senior Java Developer" - Thiết lập tiêu chuẩn cao cho mã nguồn về tính sạch sẽ (clean code), hiệu suất và cấu trúc.
*   **Nhiệm vụ (Task):** "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng" - Xác định rõ ràng mục tiêu cần thực hiện.
*   **Ngữ cảnh (Context):** "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán" - Cung cấp môi trường thực tế để AI hiểu tầm quan trọng của việc kiểm tra dữ liệu đầu vào.
*   **Ràng buộc (Constraints):** "Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái" - Đây là phần quan trọng nhất, đảm bảo mã nguồn tương thích với dự án và có khả năng xử lý lỗi chặt chẽ.
*   **Định dạng (Format):** "Chỉ trả về mã nguồn Java trong một code block, không giải thích" - Giúp lập trình viên lấy được kết quả nhanh chóng, dễ dàng tích hợp vào dự án mà không cần lọc bỏ văn bản thừa.

## 3. Phân tích lỗ hổng và rủi ro của các phương án còn lại

### Phương án A:
*   **Lỗ hổng:** Prompt quá ngắn gọn và thiếu thông tin.
*   **Rủi ro:** 
    *   AI có thể sử dụng các phiên bản Java cũ hoặc không tối ưu.
    *   Không có xử lý ngoại lệ (Exception Handling), dẫn đến lỗi runtime nếu dữ liệu đầu vào không hợp lệ (ví dụ: null hoặc chứa ký tự đặc biệt).
    *   Mã nguồn có thể quá đơn giản, không đủ độ tin cậy để sử dụng trong một hệ thống thanh toán thực tế.

### Phương án C:
*   **Lỗ hổng:** Yêu cầu quá nhiều mục tiêu không liên quan trong một Prompt đơn lẻ (Multi-tasking).
*   **Rủi ro ảo tưởng (Hallucination):** 
    *   Khi AI phải xử lý quá nhiều yêu cầu cùng lúc (viết logic Java, tạo Schema SQL, hướng dẫn JDBC), nó có thể bị "phân tâm" và dẫn đến sai sót trong logic thuật toán Luhn.
    *   Mã nguồn trả về thường mang tính chất "ví dụ chung chung", không đi sâu vào chi tiết kỹ thuật hoặc bảo mật cần thiết cho Payment Validator.
    *   **Sai lệch ngữ cảnh:** Việc trộn lẫn giữa logic nghiệp vụ (Validator) và hạ tầng (Database/JDBC) làm mất đi tính module hóa của mã nguồn.