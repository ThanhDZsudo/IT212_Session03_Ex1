## BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

### 1. Đáp án lựa chọn:

**Phương án B**

### 2. Phân tích chi tiết tại sao Phương án B là tối ưu nhất:

Phương án B là một prompt chất lượng cao vì nó sở hữu đầy đủ cả 5 thành phần cốt lõi một cách mạch lạc, tạo tính điều
hướng (Steerability) tuyệt đối giúp AI sinh mã chuẩn xác ngay từ lần đầu tiên:

* **Vai trò (Role):** *"Hãy đóng vai trò là một Java Developer chuyên nghiệp."* $\rightarrow$ Giúp AI định hình văn
  phong, kích hoạt đúng vùng kiến thức chuyên sâu và áp dụng các tiêu chuẩn thiết kế code chuyên nghiệp.
* **Mục tiêu (Goal):** *"Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (
  registerUser)."* $\rightarrow$ Chỉ thị hành động trực diện, xác định rõ tên lớp và tên phương thức cần tạo để tránh AI
  đặt tên ngẫu nhiên.
* **Ngữ cảnh (Context):** *"Dự án sử dụng Spring Boot 3.x và Java 17."* $\rightarrow$ Cung cấp thông tin nền tảng công
  nghệ quan trọng, giúp AI sử dụng đúng cú pháp của Java hiện đại và các thư viện tương thích với Spring Boot thế hệ
  mới, tránh lỗi bất đồng bộ phiên bản.
* **Ràng buộc (Constraint):** *"Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra
  DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."* $\rightarrow$ Thiết lập các ranh giới
  nghiệp vụ nghiêm ngặt, triệt tiêu lỗi ảo giác (Hallucination) gán tĩnh, ép AI phải gọi chính xác các hàm nghiệp vụ và
  Custom Exception mong muốn.
* **Định dạng (Format):** *"Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng
  bước."* $\rightarrow$ Quy định cấu trúc đầu ra trực quan, giúp lập trình viên có thể copy-paste sử dụng được ngay mà
  không tốn thời gian format lại thủ công.

---

### 3. Phân tích nhược điểm của các phương án còn lại:

* **Tại sao Phương án A chưa đạt chuẩn:**
    * **Các thành phần bị thiếu:** Thiếu hoàn toàn các thành phần **Vai trò (Role)**, **Ngữ cảnh (Context)** và **Định
      dạng (Format)**. Thành phần mục tiêu và ràng buộc thì viết rất hời hợt, chung chung.
    * **Hệ quả đối với chất lượng phản hồi:** Rơi vào lỗi *"Garbage In, Garbage Out"*. Do thiếu ngữ cảnh phiên bản (
      Java/Spring Boot), AI có thể sinh ra code sử dụng cú pháp lỗi thời (như Java 8). Vì thiếu định dạng và ràng buộc
      rõ ràng, AI sẽ tự bịa tên hàm kiểm tra email, tự dùng các thư viện mã hóa mật khẩu không mong muốn, đồng thời
      không viết comment giải thích, khiến người học tốn rất nhiều thời gian để gỡ lỗi thủ công.

* **Tại sao Phương án C chưa đạt chuẩn:**
    * **Các thành phần bị thiếu:** Thiếu hoàn toàn thành phần **Vai trò (Role)**; phần **Ngữ cảnh (Context)** quá mơ
      hồ (chỉ nói chung chung là dự án Spring Boot mà không rõ phiên bản); phần **Ràng buộc (Constraint)** bị thiếu ý
      cực kỳ quan trọng là mã hóa mật khẩu bằng `PasswordEncoder` và cách gọi hàm `existsByEmail()`.
    * **Hệ quả đối với chất lượng phản hồi:** Mặc dù có định dạng đầu ra là code Java, nhưng do ràng buộc nghiệp vụ lỏng
      lẻo, AI sẽ bỏ qua bước mã hóa mật khẩu, hoặc tự gán cứng (hardcode) một thuật toán mã hóa lỗi thời. Mã nguồn sinh
      ra sẽ không đồng bộ được với tầng Repository hiện tại của dự án, vi phạm các quy tắc bảo mật hệ thống cốt lõi.