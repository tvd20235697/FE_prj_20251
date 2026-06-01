# Quản Lý Hộ Khẩu - Residence Management System

![React](https://img.shields.io/badge/React-19.2.0-61DAFB?logo=react)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.7-6DB33F?logo=spring)
![MySQL](https://img.shields.io/badge/MySQL-9.5-4479A1?logo=mysql)
![License](https://img.shields.io/badge/License-MIT-green)

Hệ thống Quản lý Khu Dân Cư là ứng dụng web hỗ trợ số hóa công tác quản lý dân cư, giúp ban quản lý và cư dân dễ dàng theo dõi, cập nhật và quản lý thông tin một cách hiệu quả. Hệ thống cung cấp đầy đủ các chức năng quản lý nhân khẩu, hộ khẩu, tài khoản người dùng, xác thực thông tin, thanh toán phí và theo dõi lịch sử thay đổi dữ liệu.

---

## Mục Lục

- [Tổng Quan](#tổng-quan)
- [Tính Năng](#tính-năng)
- [Cấu Trúc Thư Mục](#cấu-trúc-thư-mục)
- [Công Nghệ Sử Dụng](#công-nghệ-sử-dụng)
- [Hướng Dẫn Cài Đặt](#hướng-dẫn-cài-đặt)
- [Cách Dùng và Ví Dụ](#cách-dùng-và-ví-dụ)
- [API Endpoints](#api-endpoints)
- [Cơ Sở Dữ Liệu](#cơ-sở-dữ-liệu)
- [Hướng Dẫn Khắc Phục Lỗi Thường Gặp](#hướng-dẫn-khắc-phục-lỗi-thường-gặp)
- [Cách Đóng Góp](#cách-đóng-góp)
- [Tài Liệu Tham Khảo](#tài-liệu-tham-khảo)
- [Giấy Phép](#giấy-phép)
- [Lịch Sử Thay Đổi](#lịch-sử-thay-đổi)
- [Những Lỗi Đã Biết](#những-lỗi-đã-biết)
- [Liên Hệ Hỗ Trợ](#liên-hệ-hỗ-trợ)

---

## Tổng Quan

Dự án gồm 2 thành phần chính chạy độc lập:

| Thành phần | Công nghệ | Port mặc định |
|------------|-----------|---------------|
| **Frontend** | React + Vite | `5173` |
| **Backend** | Spring Boot 3.5.7 | `8080` |

Hệ thống hỗ trợ hai vai trò người dùng:

- **Quản trị viên (Admin):** Quản lý toàn diện thông tin cư dân, hộ gia đình, tài khoản; phê duyệt yêu cầu từ cư dân; theo dõi thống kê qua Dashboard trực quan.
- **Cư dân (User):** Xem thông tin cá nhân, hộ khẩu, gửi yêu cầu chỉnh sửa dữ liệu, xem lịch sử thay đổi, quản lý thanh toán và đổi mật khẩu.

---

## Tính Năng

### Dành cho Quản trị viên (Admin)

- **Quản lý nhân khẩu** - Thêm, sửa, xóa, tìm kiếm cư dân
- **Quản lý hộ khẩu** - Quản lý hộ gia đình theo khu vực
- **Quản lý tài khoản** - Tạo, chỉnh sửa, vô hiệu hóa tài khoản người dùng
- **Yêu cầu xác thực** - Phê duyệt/từ chối yêu cầu chỉnh sửa từ cư dân
- **Lịch sử thay đổi** - Theo dõi toàn bộ lịch sử chỉnh sửa dữ liệu
- **Dashboard** - Thống kê trực quan về dân cư, hộ khẩu và các chỉ số liên quan
- **Tạm vắng / Tạm trú** - Quản lý thông tin cư dân tạm vắng và tạm trú

### Dành cho Người dùng (User / Cư dân)

- Xem thông tin cá nhân
- Xem thông tin hộ khẩu và các thành viên trong hộ
- Gửi yêu cầu chỉnh sửa thông tin
- Xem lịch sử thay đổi cá nhân
- Xem thông tin thanh toán
- Đổi mật khẩu

---

## Cấu Trúc Thư Mục

```
QL_HKNK/
├── README.md
│
├── backend/                                    # Spring Boot project
│   ├── pom.xml                                 # Maven dependencies
│   ├── mvnw / mvnw.cmd                        # Maven wrapper scripts
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/householdmanagement/
│   │       │   ├── controller/                 # REST API controllers
│   │       │   │   ├── AuthController.java
│   │       │   │   ├── NhanKhauController.java
│   │       │   │   ├── HoKhauController.java
│   │       │   │   ├── TaiKhoanController.java
│   │       │   │   ├── YeuCauThayDoiNhanKhauController.java
│   │       │   │   └── TamVangController.java
│   │       │   ├── service/                    # Business logic services
│   │       │   │   ├── NhanKhauService.java
│   │       │   │   ├── HoKhauService.java
│   │       │   │   ├── TaiKhoanService.java
│   │       │   │   ├── YeuCauThayDoiNhanKhauService.java
│   │       │   │   └── DotThuService.java
│   │       │   ├── repository/                # Data access repositories
│   │       │   ├── entity/                    # JPA entities
│   │       │   │   ├── NhanKhau.java
│   │       │   │   ├── HoKhau.java
│   │       │   │   ├── TaiKhoan.java
│   │       │   │   ├── YeuCauThayDoiNhanKhau.java
│   │       │   │   ├── ThuPhi.java
│   │       │   │   └── TamVang.java
│   │       │   ├── dto/                        # Data Transfer Objects
│   │       │   └── config/
│   │       │       └── CorsConfig.java
│   │       └── resources/
│   │           └── application.properties     # Backend configuration
│   └── database_scripts/                      # SQL scripts
│       ├── database_scripts_mysql.sql
│       ├── create_yeucau_table_mysql.sql
│       └── update_taikhoan_and_insert_data_mysql.sql
│
└── frontend/                                  # React + Vite project
    ├── package.json                           # Node dependencies
    ├── vite.config.js                         # Vite configuration
    ├── index.html                             # Entry HTML
    ├── src/
    │   ├── main.jsx                          # React entry point
    │   ├── App.jsx                           # Main app component
    │   ├── index.css                         # Global styles
    │   ├── pages/                            # Admin page components
    │   │   ├── Login.jsx
    │   │   ├── Dashboard.jsx
    │   │   ├── QuanLyNhanKhau.jsx
    │   │   ├── HouseholdByArea.jsx
    │   │   ├── HouseholdAdd.jsx
    │   │   ├── UserAccountManagement.jsx
    │   │   ├── ChangeHistory.jsx
    │   │   ├── AccountInfo.jsx
    │   │   ├── ChangePassword.jsx
    │   │   ├── ResidentsSearch.jsx
    │   │   ├── ResidentsAdd.jsx
    │   │   ├── TemporaryAbsence.jsx
    │   │   └── quanlihokhau.jsx
    │   ├── components/                       # Shared components
    │   │   ├── Sidebar.jsx
    │   │   ├── YeuCauXacThucModal.jsx
    │   │   ├── ResidentDetailDrawer.jsx
    │   │   └── ResidentTable.jsx
    │   ├── features/residents/               # Resident feature module
    │   │   ├── api.js
    │   │   ├── AdminResidentEditModal.jsx
    │   │   └── ResidentDetailModal.jsx
    │   ├── user/                            # User/Citizen module
    │   │   ├── pages/
    │   │   │   ├── UserHome.jsx
    │   │   │   ├── UserProfile.jsx
    │   │   │   ├── UserHousehold.jsx
    │   │   │   ├── UserMembers.jsx
    │   │   │   ├── UserHistory.jsx
    │   │   │   ├── UserPayment.jsx
    │   │   │   └── UserDashboard.jsx
    │   │   ├── components/
    │   │   │   ├── UserSidebar.jsx
    │   │   │   ├── UserLayout.jsx
    │   │   │   ├── NotificationBell.jsx
    │   │   │   └── AddResidentModal.jsx
    │   │   └── services/
    │   │       ├── http.client.js
    │   │       ├── household.service.js
    │   │       └── resident.service.js
    │   ├── context/                         # React contexts
    │   │   └── AuthContext.jsx
    │   ├── styles/                          # CSS styles
    │   │   └── modal.css
    │   └── services/                        # API service layer
    └── public/                             # Static assets
```

---

## Công Nghệ Sử Dụng

### Backend

| Công nghệ | Phiên bản | Mô tả |
|-----------|-----------|--------|
| Java | 17 | Ngôn ngữ lập trình chính |
| Spring Boot | 3.5.7 | Framework ứng dụng web |
| Spring Data JPA | - | ORM và truy cập dữ liệu |
| MySQL | 9.5+ | Hệ quản trị cơ sở dữ liệu |
| Maven | - | Công cụ quản lý dependencies |
| Lombok | - | Giảm boilerplate code |
| Hibernate | - | JPA implementation |

### Frontend

| Công nghệ | Phiên bản | Mô tả |
|-----------|-----------|--------|
| React | 19.2.0 | Thư viện giao diện người dùng |
| Vite | 7.2.4 | Công cụ build và dev server |
| React Router DOM | 7.9.6 | Điều hướng ứng dụng |
| Tailwind CSS | 4.1.17 | CSS framework |
| Recharts | 2.15.4 | Thư viện biểu đồ |
| Lucide React | 0.555.0 | Thư viện icons |
| jsPDF + html2canvas | - | Tạo file PDF |
| ESLint | 9.39.1 | Kiểm tra code |

---

## Hướng Dẫn Cài Đặt

### Yêu Cầu Hệ Thống

- **Java Development Kit (JDK)** phiên bản 17 trở lên
- **Node.js** phiên bản 18 trở lên
- **MySQL** phiên bản 8.0 trở lên
- **Maven** (hoặc sử dụng Maven wrapper có sẵn)
- Trình duyệt web hiện đại (Chrome, Firefox, Edge, Safari)

### Bước 1: Cài Đặt MySQL

1. Tải và cài đặt MySQL từ [mysql.com](https://dev.mysql.com/downloads/mysql/)
2. Đảm bảo MySQL service đang chạy trên port `3306`
3. Tạo database mới:

```sql
CREATE DATABASE household_management CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

4. Chạy các file SQL script theo thứ tự trong thư mục `backend/database_scripts/`:

```sql
-- Thứ tự chạy script:
source database_scripts_mysql.sql;
source create_yeucau_table_mysql.sql;
source update_taikhoan_and_insert_data_mysql.sql;
```

### Bước 2: Cấu Hình Backend

Mở file `backend/src/main/resources/application.properties` và kiểm tra các thông số:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/household_management
spring.datasource.username=root
spring.datasource.password=your_password_here
server.port=8080
```

> **Lưu ý:** Nếu MySQL của bạn có password, hãy cập nhật `spring.datasource.password`. Nếu sử dụng XAMPP/WAMP, username thường là `root` và password để trống.

### Bước 3: Cài Đặt Backend

```bash
# Di chuyển vào thư mục backend
cd backend

# Chạy với Maven Wrapper (khuyến nghị - không cần cài Maven)
./mvnw.cmd spring-boot:run    # Windows
# ./mvnw spring-boot:run     # Linux/macOS

# Hoặc sử dụng Maven toàn cục (nếu đã cài đặt)
mvn spring-boot:run
```

Backend sẽ chạy tại `http://localhost:8080`. Kiểm tra thành công:

```bash
curl http://localhost:8080/api/auth/login -X POST -H "Content-Type: application/json" -d "{}"
```

### Bước 4: Cài Đặt Frontend

```bash
# Di chuyển vào thư mục frontend
cd frontend

# Cài đặt dependencies
npm install

# Chạy ứng dụng
npm run dev
```

Frontend sẽ chạy tại `http://localhost:5173`.

### Bước 5: Truy Cập Ứng Dụng

Mở trình duyệt và truy cập `http://localhost:5173`. Sử dụng tài khoản mặc định sau để đăng nhập:

| Vai trò | Username | Password |
|---------|----------|----------|
| Quản trị viên | `admin` | `admin` |
| Cư dân | `user` | `user` |

> **Lưu ý:** Các tài khoản mặc định được tạo bởi script `update_taikhoan_and_insert_data_mysql.sql`. Hãy đảm bảo đã chạy đầy đủ các script SQL trước khi đăng nhập.

---

## Cách Dùng và Ví Dụ

### Đăng Nhập

1. Truy cập `http://localhost:5173`
2. Nhập username và password
3. Hệ thống sẽ chuyển hướng đến Dashboard tương ứng với vai trò

### Với Quản trị viên

#### Quản lý nhân khẩu
1. Chọn mục **"Quản lý nhân khẩu"** từ sidebar
2. Xem danh sách cư dân, tìm kiếm theo tên/CMND/địa chỉ
3. Nhấn **"Thêm mới"** để thêm cư dân
4. Nhấn vào dòng cư dân để xem chi tiết hoặc chỉnh sửa

#### Phê duyệt yêu cầu
1. Chọn mục **"Yêu cầu xác thực"**
2. Xem danh sách yêu cầu chờ duyệt
3. Nhấn **"Duyệt"** hoặc **"Từ chối"** kèm ghi chú

#### Dashboard
1. Chọn mục **"Dashboard"** để xem thống kê
2. Biểu đồ thể hiện số liệu nhân khẩu, hộ khẩu theo khu vực

### Với Cư dân

#### Xem thông tin cá nhân
1. Sau khi đăng nhập, chọn **"Hồ sơ"** từ sidebar
2. Xem thông tin cá nhân và hộ khẩu

#### Gửi yêu cầu chỉnh sửa
1. Chọn mục **"Gửi yêu cầu"** hoặc **"Yêu cầu chỉnh sửa"**
2. Điền thông tin cần thay đổi
3. Nhấn **"Gửi yêu cầu"** và chờ phê duyệt từ quản trị

#### Xem lịch sử
1. Chọn mục **"Lịch sử thay đổi"**
2. Xem danh sách các thay đổi đã được phê duyệt

---

## API Endpoints

### Xác thực (Auth)

| Method | Endpoint | Mô tả |
|--------|----------|--------|
| POST | `/api/auth/login` | Đăng nhập |
| POST | `/api/auth/register` | Đăng ký tài khoản mới |
| POST | `/api/auth/change-password` | Đổi mật khẩu |

**Ví dụ đăng nhập:**

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin"}'
```

**Response:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "username": "admin",
  "role": "ADMIN"
}
```

### Nhân khẩu (Residents)

| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/nhankhau` | Lấy danh sách nhân khẩu |
| GET | `/api/nhankhau/{id}` | Lấy chi tiết nhân khẩu |
| POST | `/api/nhankhau/them-moi` | Thêm nhân khẩu mới |
| PUT | `/api/nhankhau/{id}` | Cập nhật nhân khẩu |
| DELETE | `/api/nhankhau/{id}` | Xóa nhân khẩu |
| GET | `/api/nhankhau/thong-ke` | Lấy thống kê nhân khẩu |
| GET | `/api/nhankhau/tim-kiem?q=` | Tìm kiếm nhân khẩu |

**Ví dụ tìm kiếm:**

```bash
curl "http://localhost:8080/api/nhankhau/tim-kiem?q=Nguyen"
```

### Hộ khẩu (Households)

| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/ho-khau` | Lấy danh sách hộ khẩu |
| GET | `/api/ho-khau/{id}` | Lấy chi tiết hộ khẩu |
| POST | `/api/ho-khau` | Thêm hộ khẩu mới |
| PUT | `/api/ho-khau/{id}` | Cập nhật hộ khẩu |
| DELETE | `/api/ho-khau/{id}` | Xóa hộ khẩu |
| GET | `/api/ho-khau/khu-vuc/{khuVuc}` | Lọc hộ khẩu theo khu vực |

### Tài khoản (Accounts)

| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/tai-khoan` | Lấy danh sách tài khoản |
| POST | `/api/tai-khoan` | Tạo tài khoản mới |
| PUT | `/api/tai-khoan/{id}` | Cập nhật tài khoản |
| DELETE | `/api/tai-khoan/{id}` | Xóa tài khoản |

### Yêu cầu thay đổi (Requests)

| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/yeu-cau` | Lấy danh sách yêu cầu |
| POST | `/api/yeu-cau` | Tạo yêu cầu mới |
| PUT | `/api/yeu-cau/{id}` | Cập nhật yêu cầu |
| PUT | `/api/yeu-cau/{id}/duyet` | Phê duyệt yêu cầu |
| PUT | `/api/yeu-cau/{id}/tu-choi` | Từ chối yêu cầu |
| DELETE | `/api/yeu-cau/{id}` | Xóa yêu cầu |

### Tạm vắng (Temporary Absence)

| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/tam-vang` | Lấy danh sách tạm vắng |
| POST | `/api/tam-vang` | Thêm thông tin tạm vắng |
| PUT | `/api/tam-vang/{id}` | Cập nhật thông tin tạm vắng |
| DELETE | `/api/tam-vang/{id}` | Xóa thông tin tạm vắng |

---

## Cơ Sở Dữ Liệu

### Database: `household_management`

Cơ sở dữ liệu sử dụng bảng mã `utf8mb4_unicode_ci` để hỗ trợ tiếng Việt.

### Các bảng chính

| Tên bảng | Mô tả |
|----------|-------|
| `nhan_khau` | Thông tin nhân khẩu (tên, ngày sinh, CMND, địa chỉ...) |
| `ho_khau` | Thông tin hộ khẩu (chủ hộ, địa chỉ, khu vực...) |
| `tai_khoan` | Tài khoản người dùng (username, password, vai trò...) |
| `yeu_cau_thay_doi_nhan_khau` | Yêu cầu thay đổi thông tin nhân khẩu |
| `lich_su_thay_doi_nhan_khau` | Lịch sử thay đổi nhân khẩu |
| `lich_su_thay_doi_ho_khau` | Lịch sử thay đổi hộ khẩu |
| `tam_vang` | Thông tin tạm vắng |
| `tam_tru` | Thông tin tạm trú |
| `dot_thu` | Đợt thu phí |
| `thu_phi` | Thông tin thu phí |

### Mối quan hệ giữa các bảng

```
tai_khoan ───┬─── nhan_khau (1:1 - mỗi tài khoản gắn với 1 nhân khẩu)
             │
ho_khau ─────┴─── nhan_khau (1:N - mỗi hộ khẩu có nhiều nhân khẩu)

yeu_cau_thay_doi_nhan_khau ─── nhan_khau (N:1 - yêu cầu gắn với nhân khẩu)
lich_su_thay_doi_nhan_khau ─── nhan_khau (N:1)
lich_su_thay_doi_ho_khau ─── ho_khau (N:1)
```

---

## Hướng Dẫn Khắc Phục Lỗi Thường Gặp

### Lỗi 1: Backend không kết nối được MySQL

**Triệu chứng:** Ứng dụng Spring Boot báo lỗi `Communications link failure` hoặc `Access denied`.

**Nguyên nhân:** MySQL chưa chạy, sai username/password, hoặc database chưa được tạo.

**Giải pháp:**

1. Kiểm tra MySQL service đang chạy:
   ```bash
   # Windows (XAMPP)
   netstat -an | findstr 3306

   # Hoặc kiểm tra bằng MySQL Workbench
   ```

2. Xác nhận database đã tồn tại:
   ```sql
   SHOW DATABASES;
   -- Phải thấy household_management
   ```

3. Kiểm tra lại `application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/household_management
   spring.datasource.username=root
   spring.datasource.password=your_password
   ```

---

### Lỗi 2: Frontend không gọi được API (CORS)

**Triệu chứng:** Trình duyệt báo lỗi `Access-Control-Allow-Origin` hoặc request bị chặn.

**Nguyên nhân:** Backend CORS chưa được cấu hình đúng.

**Giải pháp:**

1. Kiểm tra file `backend/src/main/java/com/example/householdmanagement/config/CorsConfig.java`:
   ```java
   @Configuration
   public class CorsConfig implements WebMvcConfigurer {
       @Override
       public void addCorsMappings(CorsRegistry registry) {
           registry.addMapping("/api/**")
                   .allowedOrigins("http://localhost:5173")
                   .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                   .allowedHeaders("*")
                   .allowCredentials(true);
       }
   }
   ```

2. Đảm bảo `http://localhost:5173` nằm trong danh sách allowed origins.

---

### Lỗi 3: Frontend báo lỗi module không tìm thấy khi chạy `npm install`

**Triệu chứng:** Lỗi `Cannot find module 'xxx'` hoặc version conflict.

**Giải pháp:**

```bash
# Xóa node_modules và package-lock.json
rmdir /s /q frontend\node_modules
del frontend\package-lock.json

# Cài đặt lại
cd frontend
npm install
```

---

### Lỗi 4: Database migration/schema chưa đầy đủ

**Triệu chứng:** Ứng dụng báo lỗi `Table 'xxx' doesn't exist`.

**Giải pháp:**

1. Kiểm tra các bảng đã được tạo:
   ```sql
   USE household_management;
   SHOW TABLES;
   ```

2. Chạy lại các script SQL theo đúng thứ tự:
   ```sql
   source database_scripts_mysql.sql;
   source create_yeucau_table_mysql.sql;
   source update_taikhoan_and_insert_data_mysql.sql;
   ```

---

### Lỗi 5: Không đăng nhập được với tài khoản mặc định

**Triệu chứng:** Đăng nhập thất bại dù dùng đúng username/password.

**Giải pháp:**

1. Kiểm tra bảng `tai_khoan` đã có dữ liệu:
   ```sql
   SELECT * FROM tai_khoan;
   ```

2. Nếu bảng trống, chạy lại script tạo dữ liệu:
   ```sql
   SOURCE backend/database_scripts/update_taikhoan_and_insert_data_mysql.sql;
   ```

---

### Lỗi 6: Port bị chiếm dụng

**Triệu chứng:** Lỗi `Port 8080/5173 is already in use`.

**Giải pháp:**

```bash
# Tìm process đang chiếm port
netstat -ano | findstr :8080    # Backend
netstat -ano | findstr :5173    # Frontend

# Kết thúc process (thay PID bằng số thực tế)
taskkill /PID <PID> /F

# Hoặc đổi port trong cấu hình
# Backend: sửa server.port trong application.properties
# Frontend: sửa defineConfig trong vite.config.js
```

---

### Lỗi 7: Font tiếng Việt không hiển thị đúng

**Giải pháp:**

1. Đảm bảo database sử dụng `utf8mb4`:
   ```sql
   CREATE DATABASE household_management CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

2. Kiểm tra JDBC URL có tham số `characterEncoding=UTF-8`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/household_management?characterEncoding=UTF-8
   ```

3. Kiểm tra file `application.properties` có cấu hình encoding:
   ```properties
   server.servlet.encoding.charset=UTF-8
   server.servlet.encoding.enabled=true
   server.servlet.encoding.force=true
   ```

---

## Cách Đóng Góp

Chúng tôi rất hoan nghênh mọi đóng góp từ cộng đồng. Để đóng góp cho dự án, vui lòng tuân theo các bước sau:

1. **Fork repository** về tài khoản cá nhân
2. **Tạo branch mới** cho tính năng hoặc sửa lỗi:
   ```bash
   git checkout -b feature/ten-tinh-nang
   # hoặc
   git checkout -b fix/ten-loi
   ```
3. **Commit thay đổi** với message mô tả rõ ràng:
   ```bash
   git commit -m "Mô tả ngắn gọn thay đổi"
   ```
4. **Push lên branch** của bạn:
   ```bash
   git push origin feature/ten-tinh-nang
   ```
5. **Tạo Pull Request** trên GitHub và mô tả chi tiết thay đổi

### Điều kiện được chấp nhận

- Code phải tuân thủ coding convention của dự án
- Có comment giải thích cho logic phức tạp
- Đã được kiểm thử (test) trước khi gửi PR
- Không chứa thông tin nhạy cảm (password, secret keys)
- Commit message rõ ràng, sử dụng tiếng Việt hoặc tiếng Anh

---

## Tài Liệu Tham Khảo

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [React Documentation](https://react.dev)
- [Vite Documentation](https://vitejs.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [Maven Repository](https://mvnrepository.com)
- [React Router DOM v7 Guide](https://reactrouter.com/start/framework/introduction)
- [Recharts Library](https://recharts.org/en-US/)
- [Lucide React Icons](https://lucide.dev/icons)

---

## Giấy Phép

Dự án này được phân phối dưới giấy phép **MIT License**.

```
MIT License

Copyright (c) 2025 Quản Lý Hộ Khẩu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Lịch Sử Thay Đổi

### [1.0.0] - 2025-06-01

**Thêm mới:**
- Hệ thống quản lý nhân khẩu và hộ khẩu hoàn chỉnh
- Module quản trị viên với Dashboard thống kê
- Module cư dân với đầy đủ chức năng xem và gửi yêu cầu
- Hệ thống xác thực và phân quyền (Admin/User)
- Quản lý tài khoản người dùng
- Quản lý tạm vắng / tạm trú
- Lịch sử thay đổi dữ liệu
- Module thu phí và thanh toán
- Xuất báo cáo PDF
- Giao diện responsive với Tailwind CSS
- CORS cấu hình đầy đủ cho development

---

## Những Lỗi Đã Biết

| # | Mô tả lỗi | Tình trạng | Ghi chú |
|---|-----------|------------|---------|
| 1 | Hiệu năng tìm kiếm chậm khi dữ liệu lớn (>10,000 bản ghi) | Đã biết | Cần tối ưu index hoặc phân trang server-side |
| 2 | Không hỗ trợ upload ảnh đại diện | Đã biết | Tính năng dự kiến ở phiên bản sau |
| 3 | Giao diện chưa tối ưu trên thiết bị di động | Đã biết | Cần cải thiện responsive layout |
| 4 | Chưa có chức năng sao lưu/phục hồi dữ liệu | Đã biết | Khuyến nghị sao lưu thủ công qua MySQL dump |

---

## Liên Hệ Hỗ Trợ

Nếu bạn gặp vấn đề hoặc có câu hỏi, vui lòng:

- Tạo **Issue** mới trên repository của dự án
- Liên hệ qua email: `support@household-management.local`

---

> Dự án **Quản Lý Hộ Khẩu** được phát triển với mục tiêu số hóa công tác quản lý dân cư, góp phần nâng cao hiệu quả quản lý khu dân cư, giảm thiểu thủ tục giấy tờ và tăng tính minh bạch trong việc cập nhật thông tin dân cư.
