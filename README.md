### Phan 1 - Phan tich logic

Vai tro cua cac annotation trong RESTful API Spring Boot:

**@RestController**: Ket hop cua @Controller + @ResponseBody. Tra ve JSON thay vi view HTML. Moi phuong thuc trong class tu dong serialize ket qua thanh JSON.

**@RequestBody**: Anh xa body cua HTTP request (JSON) thanh doi tuong Java. Spring tu dong deserialize JSON thanh DTO.

**ResponseEntity**: Bieu dien toan bo HTTP response: status code, headers, body. Cho phep tra ve cac HTTP status code tuy chinh nhu 201 Created, 401 Unauthorized, 409 Conflict.

### Phan 2 - Thuc thi

Da trien khai AuthController:
- POST /api/auth/register: Nhan username + password (JSON), ma hoa password bang BCrypt, luu vao database. Tra 201 neu thanh cong, 409 neu username da ton tai.
- POST /api/auth/login: Nhan username + password (JSON), tim user trong database, kiem tra password bang BCryptPasswordEncoder.matches(). Tra 200 neu dung, 401 neu sai.

Cac DTO:
- RegisterRequest, LoginRequest: username, password
- AuthResponse: message

Su dung JPA de luu tru user trong MySQL. Password duoc ma hoa bang BCryptPasswordEncoder.