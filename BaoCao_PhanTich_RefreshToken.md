# Báo Cáo Phân Tích Rủi Ro và Chiến Lược Bảo Vệ Refresh Token

**Dự án:** Ứng dụng Tài chính Ngân hàng Rikkei Academy
**Vai trò:** Chuyên gia Bảo mật

---

## 1. Tóm tắt Bối cảnh và Vấn đề
Hệ thống xác thực của ứng dụng hiện tại sử dụng mô hình **Access Token** và **Refresh Token**. Trong khi Access Token có thời gian sống ngắn để bảo vệ các tài nguyên nhạy cảm, Refresh Token có "tuổi thọ dài" giúp người dùng duy trì phiên đăng nhập mà không cần nhập lại mật khẩu nhiều lần, đảm bảo trải nghiệm xuyên suốt.
Tuy nhiên, đặc tính tồn tại lâu dài này biến Refresh Token thành mục tiêu béo bở của hacker. Nếu Refresh Token bị đánh cắp, kẻ tấn công có thể liên tục cấp mới Access Token, từ đó thao túng tài khoản người dùng một cách âm thầm trong thời gian dài. Đối với một ứng dụng tài chính ngân hàng, rủi ro này là không thể chấp nhận được.

## 2. Phân tích Logic & Kịch bản Tấn công

### 2.1. Các Kịch bản Tấn công Điển hình (Attack Scenarios)
Refresh Token có thể bị đánh cắp hoặc lạm dụng qua các con đường sau:

1.  **Tấn công Cross-Site Scripting (XSS):**
    *   **Mô tả:** Kẻ tấn công chèn các đoạn mã JavaScript độc hại vào trang web hoặc ứng dụng.
    *   **Khai thác:** Nếu Refresh Token được lưu trữ tại `LocalStorage` hoặc `SessionStorage`, mã JS độc hại hoàn toàn có thể đọc được các giá trị này và bí mật gửi về máy chủ của kẻ tấn công.
2.  **Lưu trữ không an toàn trên thiết bị (Insecure Client Storage):**
    *   **Mô tả:** Thiết bị của người dùng (máy tính, điện thoại) bị nhiễm mã độc (Malware, Trojan, Spyware).
    *   **Khai thác:** Các mã độc này quét hệ thống file hoặc bộ nhớ trình duyệt để tìm kiếm và đánh cắp các token xác thực đang được lưu trữ dưới dạng bản rõ (plaintext).
3.  **Tấn công Man-in-the-Middle (MITM) & Thiếu bảo mật đường truyền:**
    *   **Mô tả:** Kẻ tấn công can thiệp vào đường truyền mạng giữa người dùng và máy chủ (ví dụ: qua Wi-Fi công cộng không an toàn).
    *   **Khai thác:** Nếu hệ thống không áp dụng HTTPS triệt để hoặc dễ bị tấn công hạ cấp (SSL Stripping), Refresh Token có thể bị đánh cắp ngay trong quá trình gửi yêu cầu lên máy chủ để cấp mới Access Token.

### 2.2. Hậu quả khi Refresh Token bị lộ (Consequences)
Khi nắm trong tay Refresh Token của một người dùng hợp pháp, kẻ tấn công có thể:
*   **Duy trì quyền truy cập dai dẳng:** Liên tục đổi lấy các Access Token mới mà không cần biết Username/Password, lách qua các lớp xác thực ban đầu.
*   **Đánh cắp tài sản & Dữ liệu:** Đối với ứng dụng ngân hàng, kẻ tấn công có thể thực hiện chuyển tiền, xem lịch sử giao dịch, đánh cắp thông tin định danh cá nhân (PII).
*   **Leo thang đặc quyền:** Lợi dụng tài khoản nạn nhân để lừa đảo các người dùng khác hoặc cố gắng tấn công sâu hơn vào hệ thống nội bộ.
*   **Gây tổn hại nghiêm trọng đến uy tín:** Sự cố lộ lọt dữ liệu tài chính sẽ làm mất niềm tin của khách hàng và đối mặt với các hình phạt pháp lý khắc nghiệt.

### 2.3. Đánh giá Cơ chế Revoke Token hiện tại
Cơ chế **Revoke Token** (thu hồi token khi người dùng chủ động đăng xuất hoặc đổi mật khẩu) là lớp bảo vệ cơ bản, nhưng **không đủ mạnh** trước các cuộc tấn công phức tạp.
*   **Hạn chế cốt lõi:** Revoke chỉ hoạt động khi có sự chủ động từ người dùng hoặc hệ thống nhận diện được rủi ro. Tuy nhiên, nếu kẻ tấn công lấy được Refresh Token, chúng thường hoạt động hoàn toàn "tàng hình".
*   **Điểm yếu "Cửa sổ thời gian":** Kẻ tấn công có thể đã kịp thời dùng Refresh Token bị lộ để đổi lấy cả Access Token mới và Refresh Token mới (nếu hệ thống cấp lại Refresh Token), trước khi người dùng thực sự nhận ra sự bất thường để bấm "Đăng xuất/Thu hồi". Hơn nữa, kẻ tấn công có thể chủ động đổi mật khẩu hoặc thông tin xác thực để tự tay khóa ngược người dùng hợp pháp ra ngoài.

## 3. Đề xuất Chiến lược Bảo vệ Nâng cao

Để giải quyết triệt để vấn đề và tuân thủ nguyên tắc "Trải nghiệm người dùng không bị ảnh hưởng tiêu cực tối đa", hệ thống cần triển khai đồng bộ các chiến lược sau:

### 3.1. Lưu trữ an toàn trên Client với `HTTP-Only, Secure, SameSite` Cookies
*   **Tuyệt đối không lưu** Refresh Token trong `LocalStorage` hay `SessionStorage` vì chúng quá dễ bị tấn công XSS.
*   **Giải pháp:** Yêu cầu Backend set Refresh Token vào một cookie với các cờ (flags) bắt buộc:
    *   `HttpOnly`: Ngăn chặn mọi mã JavaScript phía client truy cập vào cookie này, loại bỏ hoàn toàn rủi ro từ XSS.
    *   `Secure`: Cookie chỉ được gửi qua kết nối HTTPS an toàn.
    *   `SameSite=Strict` (hoặc Lax): Ngăn chặn rủi ro tấn công CSRF (Cross-Site Request Forgery).

### 3.2. Cơ chế Luân chuyển Refresh Token (Rotating Refresh Token) & Phát hiện Tái sử dụng
Đây là chiến lược phòng thủ chủ động và mạnh mẽ nhất khi Refresh Token bị lộ.
*   **Luân chuyển (Rotation):** Mỗi lần ứng dụng sử dụng Refresh Token (A) để lấy Access Token mới, máy chủ sẽ cấp trả một cặp token mới: Access Token mới và một **Refresh Token mới (B)**. Đồng thời, Refresh Token cũ (A) lập tức bị vô hiệu hóa.
*   **Phát hiện Tái sử dụng (Reuse Detection):** Giả sử kẻ tấn công lấy được Token (A) và đổi thành công ra Token (B). Lúc này, khi người dùng hợp pháp mở app và sử dụng lại Token (A) cũ (do thiết bị chưa kịp cập nhật), máy chủ sẽ nhận ra Token (A) đang bị *tái sử dụng*.
*   **Xử lý:** Khi phát hiện hành vi tái sử dụng, hệ thống lập tức **đánh dấu đây là một vụ rò rỉ bảo mật** và **thu hồi toàn bộ chuỗi token (Token Chain)** bao gồm tất cả các Refresh/Access Token đã được sinh ra từ phiên đăng nhập ban đầu. Cả kẻ tấn công và người dùng đều bị văng ra ngoài, buộc người dùng hợp pháp phải đăng nhập lại bằng mật khẩu (và MFA nếu có).

### 3.3. Bảo vệ Truyền tải và Ràng buộc Môi trường (Transport Security & Context Binding)
*   **Transport Security:** Áp dụng HSTS (HTTP Strict Transport Security) để buộc trình duyệt luôn giao tiếp qua HTTPS, chống MITM và SSL Stripping hiệu quả.
*   **IP / Device Fingerprinting (Khóa thiết bị/IP):** Lưu trữ địa chỉ IP hoặc định danh thiết bị (Device Fingerprint) đi kèm với Refresh Token tại Backend. Nếu một yêu cầu cấp mới Access Token đến từ một quốc gia, IP hoặc thiết bị hoàn toàn xa lạ so với lần xác thực gốc, hệ thống sẽ từ chối Refresh Token đó hoặc yêu cầu xác thực đa yếu tố (OTP/SMS/Biometrics) trước khi cấp quyền.

## 4. Kết luận
Bảo mật Refresh Token không chỉ dừng lại ở việc tạo ra nó phức tạp hay có khả năng Revoke thủ công. Đối với một ứng dụng tài chính, việc kết hợp giữa **Cookie HTTP-Only**, cơ chế **Luân chuyển Token (Rotation) đi kèm phát hiện tái sử dụng**, và **Kiểm soát dấu vân tay thiết bị/IP** sẽ tạo ra một lớp giáp nhiều tầng. Các chiến lược này đảm bảo rằng ngay cả khi kẻ tấn công có được Refresh Token, chúng cũng không thể duy trì kết nối mà không bị hệ thống tự động phát hiện và tiêu diệt phiên làm việc ngay lập tức.
