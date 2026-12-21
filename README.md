# Website bán hàng – Java Spring Boot

Ứng dụng web bán hàng làm theo nhóm 5 thành viên, gồm trang mua hàng và trang quản trị.

## Nguồn gốc mã nguồn

Một phần mã nguồn mang header bản quyền 2021 của PHOENIX TEAM và ghi tên tác giả trong từng file. Các thông tin này được giữ nguyên.

## Công nghệ

- Java 11, Spring Boot 2.5, Spring MVC, Spring Security, Spring Data JPA/Hibernate
- Microsoft SQL Server, Maven
- Thymeleaf, Bootstrap, AngularJS (trang quản trị)

## Chức năng

- **Khách hàng:** đăng ký, đăng nhập, giỏ hàng, mã giảm giá, đặt hàng, sản phẩm yêu thích, bình luận
- **Quản trị:** sản phẩm, danh mục, đơn hàng theo trạng thái, nhân viên, mã giảm giá, thống kê

## Phân quyền REST API

| Nhóm | Quyền |
|---|---|
| Đọc tỉnh/huyện/xã, bình luận sản phẩm | Không cần đăng nhập |
| Tài khoản cá nhân, địa chỉ, yêu thích, gửi bình luận, áp mã giảm giá | Đã đăng nhập |
| Các endpoint `/rest/**` còn lại | `ROLE_ADMIN`, `ROLE_DIRECTOR` |

## Chạy dự án

1. Cài JDK 11 và SQL Server, chuẩn bị cơ sở dữ liệu `EShop`.
2. Đặt các biến môi trường theo `.env.example`. Spring Boot không tự đọc file `.env`, nên đặt biến trong cấu hình chạy của IDE hoặc terminal.
3. Chạy `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`) rồi mở http://localhost:8080.

## Hạn chế đã biết

- Mật khẩu người dùng còn lưu dạng chữ thường trong cơ sở dữ liệu; cần chuyển sang BCrypt.
- CSRF đang tắt; chưa có kiểm thử tự động cho nghiệp vụ.
