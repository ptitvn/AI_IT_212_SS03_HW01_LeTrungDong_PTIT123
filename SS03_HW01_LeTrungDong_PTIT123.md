# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

## 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất, áp dụng hoàn hảo cấu trúc 5 thành phần cốt lõi của một prompt chuyên nghiệp.

---

## 2. Phân tích chi tiết phương án tối ưu (Phương án B)

Phương án B đã cung cấp đầy đủ và tường minh cả 5 thành phần cốt lõi, giúp định hình tư duy của AI và đảm bảo đầu ra chính xác ngay từ lần đầu tiên:

* **Role (Vai trò):** *"Hãy đóng vai trò là một Java Developer chuyên nghiệp."*
    * **Vai trò:** Giúp AI kích hoạt vùng tri thức chuyên sâu về lập trình Java, tuân thủ các quy chuẩn viết code (Clean Code, OOP, Design Pattern) của một lập trình viên kinh nghiệm thay vì sinh code ở mức độ cơ bản hay đại trà.
* **Goal (Mục tiêu):** *"Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."*
    * **Vai trò:** Xác định rõ ràng sản phẩm đầu ra cần đạt được là gì (một class cụ thể với tên hàm rõ ràng), tránh việc AI viết lan man sang các tầng khác như Controller hay Entity.
* **Context (Bối cảnh):** *"Dự án sử dụng Spring Boot 3.x và Java 17."*
    * **Vai trò:** Cung cấp môi trường công nghệ. Điều này cực kỳ quan trọng vì cú pháp của Java 17 (như Record, Switch expression) và các thư viện trong Spring Boot 3.x (như `jakarta.persistence` thay vì `javax.persistence`) có sự khác biệt lớn so với các phiên bản cũ.
* **Constraint (Ràng buộc):** *"Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."*
    * **Vai trò:** Đặt ra các giới hạn và quy tắc nghiệp vụ bắt buộc phải tuân theo. AI sẽ không tự ý đổi tên hàm, không quên mã hóa mật khẩu và sử dụng đúng Custom Exception theo yêu cầu của hệ thống hiện tại.
* **Format (Định dạng đầu ra):** *"Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."*
    * **Vai trò:** Đảm bảo AI trả về định dạng chuẩn (markdown code block) kèm ngôn ngữ giải thích phù hợp, giúp lập trình viên dễ đọc, dễ hiểu và dễ dàng copy-paste vào dự án.

---

## 3. Phân tích các phương án chưa đạt chuẩn (Phương án A và C)

### Phương án A:
> *"Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."*

* **Thành phần bị thiếu:**
    * **Role:** Không thiết lập vai trò chuyên gia.
    * **Context:** Thiếu thông tin về phiên bản công nghệ (Java 17, Spring Boot 3.x).
    * **Constraint:** Rất mơ hồ (chỉ bảo "kiểm tra xem email đã tồn tại chưa" và "nhớ mã hóa mật khẩu", không chỉ định dùng hàm `existsByEmail` hay ném ra ngoại lệ `DuplicateEmailException`).
    * **Format:** Không yêu cầu định dạng code hay ngôn ngữ chú thích.
* **Hệ quả đối với chất lượng phản hồi:** AI có thể sinh ra đoạn code chạy trên Java 8 lỗi thời, tự tiện dùng một Exception chung chung như `RuntimeException` hoặc `IllegalArgumentException`. Code có thể thiếu chú thích tiếng Việt hoặc sinh thêm các file cấu hình không cần thiết làm loãng kết quả.

### Phương án C:
> *"Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."*

* **Thành phần bị thiếu:**
    * **Role:** Không định hình vai trò cho AI.
    * **Context:** Có bối cảnh là "dự án Spring Boot" nhưng quá chung chung, hoàn toàn thiếu phiên bản cụ thể (Java 17 / Spring Boot 3.x).
    * **Constraint:** Thiếu ràng buộc quan trọng về việc mã hóa mật khẩu bằng `PasswordEncoder` và thiếu tên hàm kiểm tra trùng (`existsByEmail`).
    * **Format:** Có yêu cầu định dạng là "code Java" nhưng không quy định rõ về phần chú thích giải thích bằng tiếng Việt.
* **Hệ quả đối với chất lượng phản hồi:** Mật khẩu người dùng có thể bị lưu dưới dạng text thô (gây bảo mật kém) do prompt quên yêu cầu mã hóa. AI cũng có thể tự viết một câu truy vấn custom bằng `@Query` thay vì tận dụng hàm có sẵn của Spring Data JPA, đồng thời code xuất ra sẽ không có giải thích gây khó khăn cho việc tiếp thu nghiệp vụ.