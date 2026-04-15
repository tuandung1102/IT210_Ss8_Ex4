## Phần 1 - Phân tích & Đề xuất đa giải pháp
1. Input / Output
   Input

Form đăng ký gửi lên DTO gồm 3 trường:

username
password
confirmPassword

Ví dụ:

{
"username": "trung123",
"password": "abc123",
"confirmPassword": "abc123"
}
Output
Hợp lệ
password và confirmPassword giống hệt nhau

→ Cho phép xử lý tiếp nghiệp vụ đăng ký tài khoản.

Không hợp lệ
1 trong 2 trường bị null
cả 2 trường null
2 giá trị khác nhau

→ Trả lỗi validation, không cho đăng ký.

2. Giải pháp 1: Xử lý thủ công trong Controller hoặc Service

Có thể viết kiểu:

if (registerDto.getPassword() == null || registerDto.getConfirmPassword() == null
|| !registerDto.getPassword().equals(registerDto.getConfirmPassword())) {
bindingResult.rejectValue("confirmPassword", "error.confirmPassword", "Mật khẩu xác nhận không khớp");
return "register-form";
}
Ưu điểm
Dễ hiểu
Làm nhanh
Phù hợp bài nhỏ
Nhược điểm
Code nghiệp vụ validation nằm trong Controller/Service
Dễ lặp lại ở nhiều form
Khó tái sử dụng
Vi phạm Separation of Concerns

Nếu viết bất cẩn:

password.equals(confirmPassword)

mà password == null thì gây NullPointerException

3. Giải pháp 2: Custom Validation ở cấp độ Class

Vì đây là bài toán so sánh 2 field với nhau, nên field-level validation như:

@NotBlank
@Size

là chưa đủ.

Cách đúng hơn là tạo Class-Level Annotation, ví dụ:

@PasswordMatches
public class RegisterDto { ... }

Validator sẽ nhận toàn bộ object DTO, sau đó lấy ra:

password
confirmPassword

để so sánh.

Ưu điểm
Đúng bản chất bài toán
Tách validation khỏi Controller
Tái sử dụng tốt
Code sạch hơn
Dễ maintain
Nhược điểm
Viết ban đầu dài hơn một chút
Cần hiểu Custom Validation


## Phần 2 - So sánh & Lựa chọn
Bảng so sánh
| Tiêu chí                | Giải pháp 1: if-else trong Controller/Service | Giải pháp 2: Class-Level Custom Validation |
| ----------------------- | --------------------------------------------- | ------------------------------------------ |
| Boilerplate code        | Nhiều hơn, dễ lặp ở nhiều nơi                 | Ít lặp hơn sau khi đã tạo annotation       |
| Khả năng tái sử dụng    | Thấp                                          | Cao                                        |
| Separation of Concerns  | Kém, Controller ôm cả validation              | Tốt, validation tách riêng                 |
| Độ sạch code            | Trung bình                                    | Tốt                                        |
| Khả năng mở rộng        | Kém                                           | Tốt                                        |
| Phù hợp Bean Validation | Không tối ưu                                  | Rất phù hợp                                |


Giải pháp tốt nhất là:

 Giải pháp 2: Custom Validation ở cấp độ Class

Vì:

bài toán cần so sánh 2 field với nhau
tái sử dụng tốt cho form:
đăng ký
đổi mật khẩu
đặt lại mật khẩu
đúng nguyên tắc Separation of Concerns
tránh nhét logic vào Controller