# Quản Lý Hộ Khẩu - Residence Management System

Hệ thống Quản lý Khu Dân Cư là một ứng dụng web hỗ trợ số hóa công tác quản lý dân cư, giúp ban quản lý và cư dân dễ dàng theo dõi, cập nhật và quản lý thông tin một cách hiệu quả. Hệ thống cung cấp các chức năng quản lý nhân khẩu, hộ khẩu, tài khoản người dùng, xác thực thông tin và theo dõi lịch sử thay đổi dữ liệu.

Đối với quản trị viên, hệ thống hỗ trợ quản lý toàn diện thông tin cư dân và hộ gia đình, phê duyệt các yêu cầu từ cư dân, quản lý tài khoản người dùng cũng như theo dõi thống kê thông qua Dashboard trực quan. Đối với cư dân, hệ thống cho phép xem thông tin cá nhân, thông tin hộ khẩu, gửi yêu cầu chỉnh sửa dữ liệu, theo dõi lịch sử thay đổi và quản lý các thông tin thanh toán.

Với giao diện thân thiện và quy trình quản lý tập trung, hệ thống góp phần nâng cao hiệu quả quản lý khu dân cư, giảm thiểu thủ tục giấy tờ và tăng tính minh bạch trong việc cập nhật thông tin dân cư.

## Tổng Quan

Dự án gồm 2 thành phần chính:
- **Frontend**: React + Vite (chạy port 5173)
- **Backend**: Spring Boot 3.5.7 (chạy port 8080)


## Cấu Trúc Thư Mục

KTPM-Merge-v2/
├── README.md
├── backend/                               # Spring Boot project
│   ├── pom.xml                            # Maven dependencies
│   ├── mvnw / mvnw.cmd                   # Maven wrapper
│   ├── src/                              # Source code
│   │   └── main/
│   │       ├── java/com/example/...       # Java source
│   │       └── resources/                # Resources (application.properties)
│   └── database_scripts/                 # SQL scripts
│
└── frontend/                              # React + Vite project
    ├── package.json                      # Node dependencies
    ├── vite.config.js                    # Vite config
    ├── src/                              # React source
    │   ├── pages/                        # Admin pages
    │   ├── components/                   # Shared components
    │   ├── features/                     # Feature modules
    │   ├── user/                        # User pages
    │   ├── context/                     # React contexts
    │   └── services/                   # API services
    └── public/                          # Static assets


## Công Nghệ Sử Dụng

### Backend
| Công nghệ | Phiên bản |
|-----------|----------|
| Java | 17 |
| Spring Boot | 3.5.7 |
| Spring Data JPA | - |
| MySQL | 9.5 |
| Maven | - |
| Lombok | - |

### Frontend
| Công nghệ | Phiên bản |
|-----------|----------|
| React | 19.2.0 |
| Vite | 7.2.4 |
| React Router DOM | 7.9.6 |
| Tailwind CSS | 4.1.17 |
| Recharts | 2.15.4 |
| Lucide React | 0.555.0 |

## Tính Năng

### Dành cho Quản trị viên (Admin)
- **Quản lý nhân khẩu**: Thêm, sửa, xóa, tìm kiếm cư dân
- **Quản lý hộ khẩu**: Quản lý hộ gia đình theo khu vực
- **Quản lý tài khoản**: Tạo và quản lý tài khoản người dùng
- **Yêu cầu xác thực**: Phê duyệt yêu cầu từ cư dân
- **Lịch sử thay đổi**: Theo dõi lịch sử chỉnh sửa
- **Dashboard**: Thống kê dữ liệu

### Dành cho Người dùng (User/Cư dân)
- Xem thông tin cá nhân
- Xem thông tin hộ khẩu
- Gửi yêu cầu chỉnh sửa thông tin
- Xem lịch sử thay đổi
- Xem thông tin thanh toán
- Đổi mật khẩu

## API Endpoints

### Xác thực (Auth)
| Method | Endpoint | Mô tả |
|--------|----------|--------|
| POST | `/api/auth/login` | Đăng nhập |
| POST | `/api/auth/register` | Đăng ký |
| POST | `/api/auth/change-password` | Đổi mật khẩu |

### Nhân khẩu (Residents)
| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/nhankhau` | Danh sách nhân khẩu |
| GET | `/api/nhankhau/{id}` | Chi tiết nhân khẩu |
| POST | `/api/nhankhau/them-moi` | Thêm nhân khẩu |
| PUT | `/api/nhankhau/{id}` | Cập nhật nhân khẩu |
| DELETE | `/api/nhankhau/{id}` | Xóa nhân khẩu |
| GET | `/api/nhankhau/thong-ke` | Thống kê |
| GET | `/api/nhankhau/tim-kiem` | Tìm kiếm |

### Hộ khẩu (Households)
| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/ho-khau` | Danh sách hộ khẩu |
| GET | `/api/ho-khau/{id}` | Chi tiết hộ khẩu |
| POST | `/api/ho-khau` | Thêm hộ khẩu |
| PUT | `/api/ho-khau/{id}` | Cập nhật hộ khẩu |
| DELETE | `/api/ho-khau/{id}` | Xóa hộ khẩu |
| GET | `/api/ho-khau/khu-vuc/{khuVuc}` | Lọc theo khu vực |

### Tài khoản (Accounts)
| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/tai-khoan` | Danh sách tài khoản |
| POST | `/api/tai-khoan` | Tạo tài khoản |
| PUT | `/api/tai-khoan/{id}` | Cập nhật tài khoản |
| DELETE | `/api/tai-khoan/{id}` | Xóa tài khoản |

### Yêu cầu (Requests)
| Method | Endpoint | Mô tả |
|--------|----------|--------|
| GET | `/api/yeu-cau` | Danh sách yêu cầu |
| POST | `/api/yeu-cau` | Tạo yêu cầu |
| PUT | `/api/yeu-cau/{id}` | Cập nhật yêu cầu |
| PUT | `/api/yeu-cau/{id}/duyet` | Phê duyệt yêu cầu |
| DELETE | `/api/yeu-cau/{id}` | Xóa yêu cầu |

## Cơ Sở Dữ Liệu

### Database: `household_management`

**Tables chính:**
- `nhan_khau` - Thông tin nhân khẩu
- `ho_khau` - Thông tin hộ khẩu
- `tai_khoan` - Tài khoản người dùng
- `yeu_cau` - Yêu cầu chỉnh sửa
- `lich_su_thay_doi` - Lịch sử thay đổi
- `tam_vang` - Tạm vắng
- `tam_tru` - Tạm trú
