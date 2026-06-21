# SESSION 3 - BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

## Đáp án lựa chọn: Phương án B

---

# Phân tích lý do lựa chọn

Phương án B là phương án tối ưu nhất vì áp dụng đầy đủ 5 thành phần cốt lõi của một Prompt hiệu quả:

- Role (Vai trò)
- Goal (Mục tiêu)
- Context (Bối cảnh)
- Constraint (Ràng buộc)
- Format (Định dạng đầu ra)

Việc mô tả đầy đủ các thành phần giúp AI hiểu chính xác nhiệm vụ, môi trường phát triển, yêu cầu nghiệp vụ và cách trình bày kết quả.

Nhờ đó AI có thể sinh ra mã nguồn đúng ngay từ đầu, giảm việc phải chỉnh sửa thủ công.

---

# Phân tích 5 thành phần trong phương án B

## 1. Role (Vai trò)

Nội dung:

```
Hãy đóng vai trò là một Java Developer chuyên nghiệp.
```

Thành phần này giúp định hướng AI hoạt động như một lập trình viên Java có kinh nghiệm.

Vai trò này giúp AI:

- Sử dụng kiến thức Spring Boot.
- Viết code theo chuẩn OOP.
- Áp dụng cách tổ chức code thực tế.
- Đưa ra giải pháp phù hợp với môi trường doanh nghiệp.

Nếu không có Role, AI có thể đưa ra câu trả lời chung chung hoặc không đúng chuyên môn.

---

## 2. Goal (Mục tiêu)

Nội dung:

```
Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser).
```

Thành phần này xác định rõ AI cần làm gì.

Mục tiêu cụ thể:

- Tạo lớp UserService.
- Xử lý nghiệp vụ đăng ký tài khoản.
- Sinh phương thức registerUser.

Nhờ có mục tiêu rõ ràng, AI không bị lan man sang các phần không cần thiết như Controller hoặc Database.

---

## 3. Context (Bối cảnh)

Nội dung:

```
Dự án sử dụng Spring Boot 3.x và Java 17.
```

Bối cảnh cung cấp thông tin về môi trường phát triển.

Điều này giúp AI lựa chọn:

- Cú pháp Java phù hợp.
- API tương thích.
- Cấu trúc code phù hợp Spring Boot 3.x.

Nếu thiếu Context, AI có thể sinh code dùng phiên bản cũ hoặc không tương thích.

---

## 4. Constraint (Ràng buộc)

Nội dung:

```
Phải kiểm tra trùng email qua userRepository.existsByEmail(),
nếu trùng ném ra DuplicateEmailException;
mật khẩu phải được mã hóa bằng PasswordEncoder.
```

Đây là phần quan trọng nhất để đảm bảo đúng nghiệp vụ.

Các ràng buộc gồm:

- Kiểm tra email tồn tại.
- Không cho phép email bị trùng.
- Sinh Custom Exception.
- Mã hóa mật khẩu trước khi lưu.

Nhờ Constraint, AI biết chính xác các bước logic cần có trong code.

---

## 5. Format (Định dạng đầu ra)

Nội dung:

```
Trình bày kết quả dưới dạng khối mã nguồn Java
kèm chú thích tiếng Việt rõ ràng ở từng bước.
```

Thành phần này quy định cách AI trả lời.

Kết quả:

- Code dễ copy.
- Có comment giải thích.
- Người học dễ hiểu từng bước xử lý.

---

# Vì sao phương án B tối ưu nhất?

Phương án B mô tả đầy đủ yêu cầu từ vai trò, mục tiêu, môi trường, quy tắc nghiệp vụ đến cách xuất kết quả.

AI nhận được đầy đủ thông tin nên có thể:

- Hiểu đúng bài toán.
- Sinh code phù hợp Spring Boot.
- Hạn chế lỗi logic.
- Giảm số lần chỉnh sửa sau khi sinh code.

Đây là cách xây dựng Prompt tốt vì không chỉ yêu cầu "viết code" mà còn cung cấp toàn bộ ngữ cảnh cần thiết.

---

# Phân tích phương án A

Nội dung:

```
Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng,
nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa.
```

## Các thành phần thiếu:

### Thiếu Role

Không xác định AI là ai.

AI có thể không áp dụng đúng tư duy của một Java Developer chuyên nghiệp.

---

### Thiếu Context

Không có thông tin:

- Java phiên bản nào.
- Spring Boot phiên bản nào.
- Kiến trúc dự án.

Hệ quả:

AI có thể tạo code không tương thích.

---

### Thiếu Format

Không yêu cầu cách trình bày.

AI có thể trả về:

- Code thiếu chú thích.
- Giải thích dài.
- Không đúng cấu trúc mong muốn.

---

### Thiếu Constraint chi tiết

Chỉ nói kiểm tra email nhưng không nói rõ:

- Dùng existsByEmail().
- Exception cụ thể.
- Cách mã hóa password.

Kết quả có thể không đúng nghiệp vụ.

---

# Phân tích phương án C

Nội dung:

```
Tôi có một dự án Spring Boot.
Hãy tạo hàm đăng ký tài khoản.
Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException.
Định dạng là code Java.
```

Phương án C tốt hơn A nhưng vẫn chưa đầy đủ.

---

## Thành phần đạt được:

### Goal

Có yêu cầu tạo hàm đăng ký tài khoản.

### Constraint

Có yêu cầu:

- Check email.
- Ném DuplicateEmailException.

### Format

Có yêu cầu trả về code Java.

---

## Thành phần còn thiếu:

### Thiếu Role

Không định hướng AI đóng vai trò chuyên gia Java.

---

### Thiếu Context đầy đủ

Chưa có:

- Java 17.
- Spring Boot 3.x.
- PasswordEncoder.
- userRepository.existsByEmail().

AI có thể sinh code không đúng môi trường.

---

### Constraint chưa đủ chi tiết

Không yêu cầu:

- Mã hóa mật khẩu.
- Cách lưu dữ liệu.
- Chuẩn OOP.

---

# Kết luận

Phương án B là lựa chọn chính xác nhất vì áp dụng đầy đủ 5 thành phần của Prompt:

| Thành phần | Nội dung trong Prompt B |
|---|---|
| Role | Java Developer chuyên nghiệp |
| Goal | Viết UserService xử lý registerUser |
| Context | Java 17, Spring Boot 3.x |
| Constraint | Check email, Exception, mã hóa password |
| Format | Code Java có chú thích tiếng Việt |

Một Prompt tốt giúp AI hiểu rõ nhiệm vụ, giảm lỗi sinh code và nâng cao chất lượng đầu ra.