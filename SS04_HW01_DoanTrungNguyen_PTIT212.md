# **Đáp án: B**

Phương án **B** là lựa chọn tối ưu nhất vì đáp ứng đầy đủ **5 thành phần cốt lõi của Prompt Engineering** và mô tả chính xác mục tiêu refactor mà đề bài yêu cầu.

## **Phân tích phương án B theo 5 thành phần Prompt**

### **Vai trò (Role)**

* "Hãy đóng vai trò là một Java Senior Developer."

Vai trò này giúp AI suy nghĩ như một lập trình viên Java giàu kinh nghiệm.

Lợi ích:

* Áp dụng các nguyên tắc Clean Code phù hợp.  
* Hiểu mục đích của Guard Clauses.  
* Hạn chế các thay đổi làm ảnh hưởng nghiệp vụ.

### **Mục tiêu (Goal)**

* "Tái cấu trúc logic rẽ nhánh lồng nhau phức tạp của class DiscountService thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."

Mục tiêu rất cụ thể:

* Không phải tối ưu hiệu năng.  
* Không phải viết lại hoàn toàn.  
* Không phải dùng công nghệ khác.

AI biết chính xác cần chuyển:

if (...) {

    if (...) {

        if (...) {

            ...

        }

    }

}

thành cấu trúc:

if (...) return ...;

if (...) return ...;

return ...;

### **Ngữ cảnh (Context)**

* Có đề cập rõ class cần xử lý là `DiscountService`.  
* Có mô tả vấn đề là logic rẽ nhánh lồng nhau phức tạp.  
* Có định hướng sử dụng Guard Clauses.

Điều này giúp AI hiểu đúng bối cảnh refactor.

### **Ràng buộc (Constraint)**

Đây là phần quan trọng nhất.

Prompt B quy định:

* Giữ nguyên logic nghiệp vụ.  
* Không thay đổi kiểu dữ liệu đầu vào.  
* Không thay đổi kiểu dữ liệu đầu ra.  
* Sử dụng Java 11\.

Nhờ vậy AI sẽ không:

* Thay đổi công thức chiết khấu.  
* Đổi kiểu trả về.  
* Chuyển sang thiết kế khác làm sai nghiệp vụ.

### **Định dạng (Format)**

* Yêu cầu trả lời dưới dạng mã nguồn Java hoàn chỉnh.  
* Kèm giải thích ngắn bằng tiếng Việt.

Kết quả dễ đọc, dễ kiểm tra và dễ nộp.

# **Vì sao phương án A không tốt?**

### **Prompt A**

"Tái cấu trúc code Java trên để nó đẹp hơn."

### **Thiếu Role**

* Không xác định AI là ai.  
* Chất lượng refactor phụ thuộc vào suy đoán của AI.

### **Thiếu Goal cụ thể**

"Đẹp hơn" là khái niệm rất mơ hồ.

AI có thể:

* Đổi tên biến.  
* Tách hàm.  
* Thêm comment.  
* Dùng switch-case.

Mà không hề sử dụng Guard Clauses.

### **Thiếu Constraint**

Không yêu cầu:

* Giữ nguyên nghiệp vụ.  
* Giữ nguyên kiểu dữ liệu.

Nguy cơ:

* AI vô tình làm thay đổi logic tính chiết khấu.

### **Thiếu Format**

Không quy định định dạng đầu ra.

\=\> Kết quả thiếu nhất quán.

# **Vì sao phương án C không tốt?**

### **Prompt C**

"Bỏ bớt if-else lồng nhau và sử dụng Java Stream API để viết ngắn gọn nhất có thể."

### **Sai mục tiêu**

Đề bài yêu cầu:

sử dụng Guard Clauses.

Trong khi Prompt C yêu cầu:

Java Stream API.

Đây là hai hướng hoàn toàn khác nhau.

### **Stream API không phù hợp**

Logic hiện tại là:

if

else

if

else

Đây là logic điều kiện nghiệp vụ.

Stream API phù hợp với:

* List  
* Collection  
* Filter  
* Map  
* Reduce

Không phù hợp để thay thế các nhánh điều kiện đơn giản như bài toán này.

### **Nguy cơ giảm tính dễ đọc**

Để ép logic này sang Stream API, AI có thể tạo:

Optional

Stream

Lambda

phức tạp hơn cả code gốc.

Điều đó đi ngược lại mục tiêu Clean Code.

### **Thiếu ràng buộc bảo toàn nghiệp vụ**

Prompt C không yêu cầu:

* Giữ nguyên business logic.  
* Giữ nguyên đầu vào/đầu ra.

Nguy cơ:

* AI tối ưu quá mức.  
* Làm thay đổi kết quả tính chiết khấu.

# **Kết luận**

* **Đáp án đúng: B**

Vì đây là phương án duy nhất:

* Có **Role** rõ ràng (Java Senior Developer).  
* Có **Goal** cụ thể (Refactor sang Guard Clauses).  
* Có **Context** đúng bài toán.  
* Có **Constraint** bảo toàn nghiệp vụ và kiểu dữ liệu.  
* Có **Format** đầu ra rõ ràng.

Do đó, phương án B cho khả năng sinh mã nguồn chính xác, an toàn và sát yêu cầu nhất ngay từ lần phản hồi đầu tiên.

