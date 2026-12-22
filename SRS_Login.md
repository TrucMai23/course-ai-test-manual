# SRS – Module Login (CRM Anh Tester Demo)

| Thuộc tính | Giá trị |
|---|---|
| Phiên bản | 0.4 (bản nháp) |
| Ngày khảo sát | 22/12/2026 |
| URL | https://crm.anhtester.com/admin/authentication |
| Phạm vi | Đăng nhập Admin/Staff, Quên mật khẩu |

## 1. Giới thiệu

### 1.1 Mục đích
Đặc tả yêu cầu của module Login, làm cơ sở cho thiết kế test case và kiểm thử.

### 1.2 Mức độ xác minh
Mỗi yêu cầu được gắn một nhãn:

| Nhãn | Ý nghĩa |
|---|---|
| ✅ Đã xác minh | Quan sát trực tiếp trên hệ thống |
| 🔶 Giả định | Suy ra từ giao diện hoặc hành vi thông thường, **chưa kiểm chứng**, cần PO/BA xác nhận |

Đăng nhập thành công được người dùng thực hiện thủ công, sau đó kiểm tra phiên và Logout. Một lần đăng nhập sai cũng do người dùng thực hiện thủ công để ghi nhận thông báo lỗi. Các luồng tài khoản bị khóa và Remember me **chưa được thực thi**.

### 1.3 Thuật ngữ
- **Admin/Staff**: người dùng nội bộ truy cập trang quản trị `/admin`.
- **CSRF token**: mã chống giả mạo yêu cầu, gửi kèm form.

## 2. Tổng quan

### 2.1 Tác nhân
| Tác nhân | Mô tả |
|---|---|
| Khách chưa đăng nhập | Chỉ truy cập được màn hình Login và Forgot Password |
| Admin/Staff | Đăng nhập để vào Dashboard |

### 2.2 Use case
| ID | Tên | Tác nhân |
|---|---|---|
| UC-01 | Đăng nhập | Admin/Staff |
| UC-02 | Quên mật khẩu | Admin/Staff |
| UC-03 | Đăng xuất | Admin/Staff |

## 3. Đặc tả giao diện

### 3.1 Màn hình Login (`/admin/authentication`)
Tiêu đề tab: `CRM - Anh Tester Demo - Login`. Ngôn ngữ: tiếng Anh.

| # | Thành phần | Loại | Thuộc tính | Ghi chú |
|---|---|---|---|---|
| 1 | Logo Anh Tester | Link ảnh | Trỏ về `https://crm.anhtester.com/` | |
| 2 | "Login" | Heading | | |
| 3 | "Welcome, please sign in to your dashboard" | Text | | |
| 4 | Email Address | `input type="email"`, `name="email"` | Tự focus (`autofocus`); không có `required`, `maxlength` | |
| 5 | Password | `input type="password"`, `name="password"` | Không có `required`, `maxlength` | Ký tự được che |
| 6 | Forgot Password? | Link | `/admin/authentication/forgot_password` | Nằm bên phải nhãn Password |
| 7 | Remember me | Checkbox, `name="remember"` | Mặc định không chọn | |
| 8 | Login | Button `submit` | Rộng toàn khung | |
| 9 | `csrf_token_name` | Hidden | Gửi kèm form | |

Form gửi bằng `POST` tới `/admin/authentication`. Không thấy CAPTCHA trên giao diện.

### 3.2 Màn hình Forgot Password (`/admin/authentication/forgot_password`)

| # | Thành phần | Loại | Ghi chú |
|---|---|---|---|
| 1 | Logo Anh Tester | Link ảnh | Về trang chủ |
| 2 | "Forgot Password" | Heading | |
| 3 | Email Address | `input type="email"`, `name="email"` | |
| 4 | Confirm | Button `submit` | |
| 5 | Go back to login | Link | Về `/admin/authentication` |

## 4. Yêu cầu chức năng

### 4.1 UC-01: Đăng nhập

**Tiền điều kiện:** tài khoản tồn tại, đang hoạt động; người dùng chưa đăng nhập.

**Luồng chính** ✅ (không chọn Remember me)
1. Người dùng mở màn hình Login.
2. Nhập Email Address và Password.
3. (Tùy chọn) Chọn Remember me.
4. Nhấn Login.
5. Hệ thống xác thực, tạo phiên và chuyển tới Dashboard `/admin`.

**Hậu điều kiện:** người dùng ở trạng thái đã đăng nhập.

| ID | Yêu cầu | Trạng thái |
|---|---|---|
| FR-01 | Bỏ trống cả hai trường rồi nhấn Login: hiển thị đồng thời "The Password field is required." và "The Email Address field is required." | ✅ |
| FR-02 | Chỉ bỏ trống một trường: hiển thị thông báo required của đúng trường đó; ô Email không giữ lại giá trị đã nhập | ✅ trống Password / 🔶 trống Email |
| FR-03 | Email sai định dạng (`abc`, `abc@`, `@x.com`, `a b@x.com`): trình duyệt đánh dấu không hợp lệ và chặn submit bằng thông báo HTML5 (nội dung tùy trình duyệt) | ✅ (kiểm tra qua `checkValidity()`) |
| FR-04 | Email không có TLD (`admin@example`) được phía client chấp nhận; server phải quyết định hợp lệ hay không | ✅ phía client / 🔶 phía server |
| FR-05 | Khoảng trắng đầu/cuối email được trình duyệt tự loại bỏ | ✅ |
| FR-06 | Sai email hoặc mật khẩu: ở lại màn hình Login, hiển thị thông báo lỗi chung "Invalid email or password", không tiết lộ trường nào sai; hai trường Email và Password để trống sau khi báo lỗi | ✅ |
| FR-07 | Tài khoản bị vô hiệu hóa không được đăng nhập | 🔶 |
| FR-08 | Đăng nhập đúng: chuyển tới Dashboard (`/admin`, tiêu đề tab "Dashboard") | ✅ |
| FR-09 | Chọn Remember me: duy trì đăng nhập sau khi đóng trình duyệt | 🔶 |
| FR-10 | Truy cập `/admin` khi chưa đăng nhập: chuyển hướng về `/admin/authentication` | ✅ |
| FR-19 | Đã đăng nhập mà mở `/admin/authentication`: chuyển hướng về `/admin/` | ✅ |

### 4.2 UC-02: Quên mật khẩu

**Luồng chính:** mở Forgot Password → nhập email → nhấn Confirm → hệ thống gửi email hướng dẫn đặt lại mật khẩu 🔶.

| ID | Yêu cầu | Trạng thái |
|---|---|---|
| FR-11 | Link "Forgot Password?" mở màn hình Forgot Password | ✅ (xác minh `href` và trang đích) |
| FR-12 | Nhấn Confirm khi bỏ trống email: hệ thống hiện đang hiển thị "Email not found" (xem OI-01) | ✅ |
| FR-13 | Email không tồn tại: hiển thị "Email not found" (xem OI-02) | ✅ |
| FR-14 | Email tồn tại: gửi link đặt lại mật khẩu và hiển thị thông báo thành công | 🔶 |
| FR-15 | Link đặt lại mật khẩu có thời hạn và chỉ dùng một lần | 🔶 |
| FR-16 | "Go back to login" đưa về màn hình Login | ✅ (xác minh `href`) |

### 4.3 UC-03: Đăng xuất

| ID | Yêu cầu | Trạng thái |
|---|---|---|
| FR-17 | Logout (`/admin/authentication/logout`) hủy phiên và đưa về màn hình Login; mở lại `/admin` vẫn bị chuyển về Login | ✅ |
| FR-18 | Sau Logout, nhấn Back của trình duyệt kết thúc ở màn hình Login | ✅ |

## 5. Yêu cầu phi chức năng 🔶

Các mục dưới đây là yêu cầu đề xuất, chưa được đo hoặc kiểm thử, trừ phần có ghi chú ✅.

| ID | Loại | Yêu cầu |
|---|---|---|
| NFR-01 | Bảo mật | Toàn bộ trang dùng HTTPS (❌ **chưa đạt**: mở bằng `http://` không bị chuyển sang HTTPS, xem OI-05) |
| NFR-02 | Bảo mật | Request POST không có hoặc sai CSRF token bị từ chối |
| NFR-03 | Bảo mật | Giới hạn số lần đăng nhập sai (rate limit / khóa tạm) |
| NFR-04 | Bảo mật | Chống SQL Injection và XSS ở các trường nhập |
| NFR-05 | Bảo mật | Mật khẩu được lưu dạng băm; cookie phiên có `HttpOnly`, `Secure` (✅ một phần: khi đã đăng nhập, JavaScript không đọc được cookie nào; `Secure` và cách lưu mật khẩu chưa kiểm tra) |
| NFR-06 | Hiệu năng | Trang Login tải và phản hồi đăng nhập trong ≤ 3 giây |
| NFR-07 | Khả dụng | Hiển thị tốt trên desktop và mobile |
| NFR-08 | Khả dụng | Điều hướng được bằng bàn phím (✅ phím Tab: Email → Forgot Password? → Password → Remember me → Login, xem OI-06; Enter chưa kiểm tra) |
| NFR-09 | Tương thích | Chrome, Edge, Firefox, Safari bản mới nhất |

Ghi nhận thêm: ở bề rộng khoảng 348px, màn hình Login và Forgot Password hiển thị gọn trong khung, không vỡ bố cục ✅.

## 6. Vấn đề mở

| ID | Nội dung | Đề xuất |
|---|---|---|
| OI-01 | Bỏ trống email ở Forgot Password trả về "Email not found" thay vì thông báo bắt buộc nhập, không nhất quán với màn hình Login | Ghi nhận defect; hiển thị "The Email Address field is required." |
| OI-02 | Thông báo "Email not found" cho phép dò xem email nào đã đăng ký (user enumeration) | Dùng thông báo trung tính cho mọi trường hợp |
| OI-03 | Chính sách mật khẩu (độ dài, độ phức tạp) và độ dài tối đa của email/password chưa được định nghĩa | PO/BA bổ sung |
| OI-04 | Ngưỡng khóa tài khoản, thời gian hết phiên, thời hạn Remember me chưa rõ | PO/BA bổ sung |
| OI-05 | Trang Login truy cập được qua `http://`, không tự chuyển sang HTTPS: thông tin đăng nhập có thể bị gửi không mã hóa | Ghi nhận defect; redirect 301 sang HTTPS và bật HSTS |
| OI-06 | Thứ tự Tab đi từ Email sang "Forgot Password?" rồi mới tới Password | Đổi để Tab từ Email sang thẳng Password |

### 6.1 Hạng mục còn chờ xác minh

| Hạng mục | Yêu cầu liên quan | Cần làm |
|---|---|---|
| Bỏ trống riêng Email | FR-02 | Nhập Password, để trống Email |
| Email không có TLD, phía server | FR-04 | Đăng nhập thử với `admin@example` |
| Tài khoản bị vô hiệu hóa | FR-07 | Cần một tài khoản test ở trạng thái inactive |
| Remember me | FR-09 | Đăng nhập có chọn, đóng rồi mở lại trình duyệt |
| Quên mật khẩu với email tồn tại | FR-14 | Gửi form, kiểm tra thông báo và hộp thư |
| Link đặt lại mật khẩu | FR-15 | Mở link hết hạn và link đã dùng |
| Yêu cầu phi chức năng còn lại | NFR-02 → NFR-07, NFR-09, phím Enter | Kiểm thử bảo mật, hiệu năng, tương thích |

## 7. Tiêu chí chấp nhận

```gherkin
Scenario: Bỏ trống form đăng nhập                    # đã xác minh
  Given người dùng ở màn hình Login
  When nhấn "Login" mà không nhập gì
  Then hiển thị "The Email Address field is required."
  And hiển thị "The Password field is required."

Scenario: Đăng nhập thành công                       # đã xác minh
  Given người dùng ở màn hình Login
  When nhập email và mật khẩu hợp lệ rồi nhấn "Login"
  Then hệ thống hiển thị Dashboard

Scenario: Sai thông tin đăng nhập                    # đã xác minh
  Given người dùng ở màn hình Login
  When nhập thông tin đăng nhập sai rồi nhấn "Login"
  Then người dùng vẫn ở màn hình Login
  And hiển thị "Invalid email or password"

Scenario: Truy cập trang quản trị khi chưa đăng nhập # đã xác minh
  Given người dùng chưa đăng nhập
  When mở "/admin"
  Then được chuyển tới "/admin/authentication"

Scenario: Đăng xuất                                  # đã xác minh
  Given người dùng đã đăng nhập
  When đăng xuất rồi nhấn Back
  Then người dùng ở màn hình Login
```
