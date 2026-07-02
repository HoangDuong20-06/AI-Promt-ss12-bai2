---

# TÀI LIỆU ĐẶC TẢ PHẦN MỀM (SRS)
## HỆ THỐNG MỞ TÀI KHOẢN TRỰC TUYẾN QUA eKYC
## NGÂN HÀNG THƯƠNG MẠI CỔ PHẦN ABC

| Mục | Thông tin |
|:---|:---|
| **Tên dự án** | Hệ thống eKYC - Mở tài khoản trực tuyến |
| **Phiên bản tài liệu** | 1.0 |
| **Ngày tạo** | 03/07/2026 |
| **Đơn vị thực hiện** | Phòng Phân tích Nghiệp vụ - ABC Bank |
| **Chuẩn áp dụng** | IEEE Std 830-1998 |

---

## LỊCH SỬ THAY ĐỔI

| Phiên bản | Ngày | Người thực hiện | Mô tả thay đổi |
|:---|:---|:---|:---|
| 1.0 | 03/07/2026 | Nhóm BA | Phiên bản đầu tiên - Handover cho Dev & QA |

---

## PHẦN 1: INTRODUCTION (GIỚI THIỆU CHUNG)

### 1.1 Purpose (Mục đích tài liệu)

Tài liệu Đặc tả Yêu cầu Phần mềm (Software Requirements Specification - SRS) này mô tả chi tiết các yêu cầu chức năng và phi chức năng cho **Hệ thống Mở tài khoản trực tuyến qua công nghệ eKYC** của Ngân hàng ABC.

Tài liệu này được xây dựng nhằm các mục đích sau:
- **Làm cơ sở thống nhất** giữa các bên liên quan (Ban Giám đốc, Khối Vận hành, Khối Công nghệ) về phạm vi và chức năng của hệ thống.
- **Bàn giao (Handover)** cho đội ngũ **Development** (Phát triển) để thiết kế kiến trúc và lập trình.
- **Bàn giao cho đội ngũ QA** (Quality Assurance) để xây dựng kế hoạch kiểm thử (Test Plan) và các ca kiểm thử (Test Cases).
- **Làm tài liệu tham chiếu** cho các giai đoạn bảo trì và nâng cấp hệ thống sau này.

### 1.2 Scope (Phạm vi hệ thống eKYC)

#### 1.2.1 Trong phạm vi (In Scope)

Hệ thống eKYC bao gồm các module chức năng sau:

| Module | Mô tả |
|:---|:---|
| **Đăng ký tài khoản** | Thu thập thông tin liên hệ, xác thực số điện thoại qua OTP |
| **Upload & Đọc CCCD (OCR)** | Chụp ảnh CCCD, AI OCR trích xuất thông tin tự động |
| **Xác thực khuôn mặt** | Quét khuôn mặt, Liveness Detection, Face Matching |
| **Kích hoạt tài khoản** | Kiểm tra AML, đối soát CIF, tạo tài khoản trên Core Banking, gửi thông báo |

#### 1.2.2 Ngoài phạm vi (Out of Scope)

- Hệ thống Core Banking (đã có sẵn, eKYC chỉ tích hợp API).
- Hệ thống AML/PEP (đã có sẵn, eKYC chỉ gọi tra cứu).
- Hệ thống quản lý quan hệ khách hàng (CRM).
- Ứng dụng Internet Banking (eKYC chỉ hỗ trợ đăng ký, không quản lý giao dịch sau đăng ký).
- Hệ thống phát hành thẻ (Card Management System).

### 1.3 Definitions, Acronyms, Abbreviations (Định nghĩa và thuật ngữ)

| Thuật ngữ | Giải thích |
|:---|:---|
| **eKYC** | Electronic Know Your Customer - Xác thực khách hàng điện tử |
| **OCR** | Optical Character Recognition - Nhận dạng ký tự quang học |
| **Liveness Detection** | Kiểm tra thực thể sống, chống giả mạo sinh trắc học |
| **Face Matching** | So khớp đặc trưng khuôn mặt giữa hai ảnh |
| **CIF** | Customer Information File - Hồ sơ thông tin khách hàng |
| **AML** | Anti-Money Laundering - Chống rửa tiền |
| **PEP** | Politically Exposed Person - Người có ảnh hưởng chính trị |
| **OTP** | One-Time Password - Mật khẩu dùng một lần |
| **JWT** | JSON Web Token - Token xác thực |
| **MFA** | Multi-Factor Authentication - Xác thực đa nhân tố |
| **TLS** | Transport Layer Security - Giao thức bảo mật tầng giao vận |
| **AES** | Advanced Encryption Standard - Chuẩn mã hóa tiên tiến |
| **SLA** | Service Level Agreement - Thỏa thuận mức dịch vụ |
| **RTO** | Recovery Time Objective - Mục tiêu thời gian phục hồi |
| **RPO** | Recovery Point Objective - Mục tiêu điểm phục hồi |
| **TPS** | Transactions Per Second - Giao dịch trên giây |
| **API** | Application Programming Interface - Giao diện lập trình ứng dụng |
| **CCCD** | Căn cước công dân (chip embedded) |

### 1.4 References (Tài liệu tham khảo)

| Tài liệu | Mô tả |
|:---|:---|
| Tài liệu Phân tích nghiệp vụ Bài 01 | Phân tích Actor, Business Flow, Functional, Non-functional |
| Thông tư 16/2020/TT-NHNN | Quy định về mở tài khoản thanh toán bằng phương thức điện tử |
| Nghị định 13/2023/NĐ-CP | Bảo vệ dữ liệu cá nhân |
| ISO/IEC 27001:2022 | Tiêu chuẩn hệ thống quản lý an toàn thông tin |
| IEEE Std 830-1998 | Chuẩn đặc tả yêu cầu phần mềm |

### 1.5 Document Overview (Tổng quan tài liệu)

Tài liệu gồm 5 phần:
- **Phần 1**: Giới thiệu chung về mục đích, phạm vi, thuật ngữ.
- **Phần 2**: Mô tả tổng quan sản phẩm, người dùng, ràng buộc.
- **Phần 3**: Yêu cầu chức năng chi tiết của 4 module.
- **Phần 4**: Yêu cầu phi chức năng về bảo mật, hiệu năng, độ sẵn sàng.
- **Phần 5**: Sơ đồ trực quan (Use Case Diagram, Activity Flow).

---

## PHẦN 2: OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)

### 2.1 Product Perspective (Góc nhìn sản phẩm)

Hệ thống eKYC là một module trong hệ thống **Digital Banking Platform** của ABC Bank. Module này hoạt động như một tầng trung gian (Middleware) kết nối giữa ứng dụng Mobile Banking với các hệ thống nội bộ của ngân hàng.

```
+-------------------+       +-------------------+       +--------------------+
|                   |       |                   |       |                    |
|  Mobile Banking   | <-->  |   eKYC System     | <-->  |   Core Banking     |
|  App (iOS/Android)|       |   (Middleware)     |       |   (CIF, Account)   |
|                   |       |                   |       |                    |
+-------------------+       +-------------------+       +--------------------+
                                    |
                                    | (tích hợp các dịch vụ AI & kiểm tra)
                                    v
                         +--------------------+     +--------------------+
                         |   AI OCR Engine     |     |   AI Biometric     |
                         |   (Nhận dạng CCCD)  |     |   (Liveness/Face)  |
                         +--------------------+     +--------------------+
                         +--------------------+     +--------------------+
                         |   AML/PEP System    |     |   SMS Gateway /    |
                         |   (Tra soát rủi ro) |     |   Email Service    |
                         +--------------------+     +--------------------+
```

**Các interface kết nối chính:**

| Interface | Đối tác | Giao thức | Mô tả |
|:---|:---|:---|:---|
| OCR API | AI OCR Engine | REST/HTTPS | Gửi ảnh CCCD, nhận dữ liệu text |
| Biometric API | AI Biometric Engine | REST/HTTPS, WebSocket | Gửi video khuôn mặt, nhận kết quả Liveness & Face Match |
| Core Banking API | Core Banking (CIF) | REST/SOAP | Tạo CIF, mở tài khoản |
| AML API | AML/PEP System | REST/HTTPS | Tra cứu Blacklist |
| SMS API | SMS Gateway | REST/HTTPS | Gửi OTP, thông báo |
| Email API | Email Service | SMTP/REST | Gửi hợp đồng, thông báo |

### 2.2 User Classes and Characteristics (Đặc điểm người dùng)

#### 2.2.1 Khách hàng (Customer)

| Đặc điểm | Mô tả |
|:---|:---|
| **Mô tả** | Cá nhân có nhu cầu mở tài khoản thanh toán tại ABC Bank |
| **Trình độ CNTT** | Cơ bản - có thể sử dụng điện thoại thông minh |
| **Tần suất sử dụng** | Một lần duy nhất trong quy trình đăng ký |
| **Yêu cầu đặc biệt** | Giao diện đơn giản, hướng dẫn trực quan, hỗ trợ tiếng Việt |
| **Số lượng dự kiến** | Lên đến 1 triệu người dùng |

#### 2.2.2 Giao dịch viên (Teller / Re-verifier)

| Đặc điểm | Mô tả |
|:---|:---|
| **Mô tả** | Nhân viên ngân hàng xử lý các hồ sơ eKYC ngoại lệ |
| **Trình độ CNTT** | Thành thạo - sử dụng hệ thống Backoffice hàng ngày |
| **Tần suất sử dụng** | Hàng ngày, xử lý khoảng 50-100 hồ sơ/ca |
| **Yêu cầu đặc biệt** | Hiển thị song song ảnh CCCD và ảnh chân dung để so sánh, thao tác phê duyệt/từ chối nhanh |

#### 2.2.3 Quản trị viên hệ thống (System Administrator)

| Đặc điểm | Mô tả |
|:---|:---|
| **Mô tả** | Nhân viên kỹ thuật quản trị và giám sát hệ thống eKYC |
| **Trình độ CNTT** | Chuyên sâu |
| **Tần suất sử dụng** | Hàng ngày |
| **Yêu cầu đặc biệt** | Dashboard giám sát, log kiểm toán, cấu hình ngưỡng AI |

### 2.3 Operating Environment (Môi trường vận hành)

| Yếu tố | Mô tả |
|:---|:---|
| **Phía khách hàng** | Ứng dụng Mobile trên iOS (15+) và Android (12+), có camera, kết nối Internet |
| **Phía máy chủ** | Cloud/Hybrid trên nền tảng container (Docker/Kubernetes) |
| **Cơ sở dữ liệu** | PostgreSQL/MySQL cho dữ liệu eKYC, tích hợp với Core Banking DB |
| **Bên thứ ba** | AI OCR, AI Biometric, AML/PEP, SMS Gateway - các dịch vụ độc lập |

### 2.4 Design and Implementation Constraints (Ràng buộc thiết kế và triển khai)

#### 2.4.1 Ràng buộc pháp lý

| ID | Ràng buộc | Mô tả |
|:---|:---|:---|
| **C-LEGAL-001** | Thông tư 16/2020/TT-NHNN | Quy định về mở tài khoản thanh toán bằng phương thức điện tử eKYC |
| **C-LEGAL-002** | Nghị định 13/2023/NĐ-CP | Bảo vệ dữ liệu cá nhân - phải có cơ chế thu thập, lưu trữ, xóa dữ liệu |
| **C-LEGAL-003** | Luật Phòng chống rửa tiền | Bắt buộc kiểm tra AML/PEP trước khi mở tài khoản |

#### 2.4.2 Ràng buộc công nghệ

| ID | Ràng buộc | Mô tả |
|:---|:---|:---|
| **C-TECH-001** | Tương thích thiết bị | Phải hoạt động trên iOS 15+ và Android 12+ |
| **C-TECH-002** | Camera | Phải sử dụng camera native, độ phân giải tối thiểu 8MP |
| **C-TECH-003** | Kết nối | Hoạt động trên 3G/4G/5G/Wifi, băng thông tối thiểu 2 Mbps |
| **C-TECH-004** | Bảo mật | TLS 1.3 bắt buộc, mã hóa AES-256 cho dữ liệu nhạy cảm |
| **C-TECH-005** | Kiến trúc | Microservices, container hóa, triển khai trên nền tảng Cloud |

### 2.5 Assumptions and Dependencies (Giả định và phụ thuộc)

| ID | Giả định/Phụ thuộc | Mô tả |
|:---|:---|:---|
| **A-001** | Thiết bị khách hàng | Khách hàng sở hữu điện thoại thông minh có camera hoạt động tốt |
| **A-002** | Giấy tờ tùy thân | Khách hàng sử dụng CCCD gắn chip bản gốc, còn hiệu lực |
| **A-003** | Môi trường chụp | Khách hàng thực hiện eKYC ở nơi đủ ánh sáng |
| **A-004** | SLA bên thứ ba | AI OCR, AI Biometric, AML/PEP đảm bảo SLA tối thiểu 99.9% |
| **A-005** | Core Banking | Hệ thống Core Banking có sẵn API tạo CIF và mở tài khoản |

---

## PHẦN 3: SPECIFIC FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG CHI TIẾT)

### 3.1 Module 1: Đăng ký tài khoản (Account Registration)

---

#### FR-SRS-01: Xác thực số điện thoại qua OTP

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-01 |
| **Tên yêu cầu** | Xác thực số điện thoại di động qua mã OTP |
| **Mô tả** | Hệ thống cho phép khách hàng nhập số điện thoại, sau đó gửi mã OTP 6 chữ số qua SMS để xác thực quyền sở hữu số điện thoại |
| **Priority** | High |
| **Actor** | Khách hàng, Hệ thống SMS Gateway |

**Pre-conditions:**
- Khách hàng đã tải ứng dụng ABC Bank Mobile
- Thiết bị có kết nối Internet

**Main Flow:**
1. Hệ thống hiển thị màn hình nhập số điện thoại di động
2. Khách hàng nhập số điện thoại (10 số, đầu số hợp lệ VN)
3. Hệ thống kiểm tra định dạng số điện thoại hợp lệ
4. Hệ thống tạo mã OTP ngẫu nhiên 6 chữ số (hiệu lực 180 giây)
5. Hệ thống gửi mã OTP đến số điện thoại qua SMS Gateway
6. Hệ thống hiển thị màn hình nhập OTP kèm bộ đếm ngược
7. Khách hàng nhập mã OTP
8. Hệ thống xác thực mã OTP khớp và còn hiệu lực
9. Hệ thống đánh dấu số điện thoại đã xác minh
10. Hệ thống chuyển hướng sang bước tiếp theo (Chụp CCCD)

**Alternate Flow:**
- **AF-01 (Gửi lại OTP)**: Nếu OTP hết hạn, khách hàng nhấn "Gửi lại", hệ thống tạo mã OTP mới
- **AF-02 (Nhập sai OTP)**: Hiển thị lỗi "Mã OTP không đúng", cho phép nhập lại

**Exception Flow:**
- **EF-01 (Sai OTP 3 lần)**: Khóa gửi OTP cho số điện thoại này trong 15 phút
- **EF-02 (SĐT không hợp lệ)**: Báo lỗi định dạng số điện thoại

**Post-conditions:**
- Số điện thoại được xác minh thành công
- Phiên đăng ký được tạo và liên kết với số điện thoại

---

#### FR-SRS-02: Thu thập thông tin cá nhân cơ bản

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-02 |
| **Tên yêu cầu** | Thu thập thông tin cá nhân cơ bản |
| **Mô tả** | Hệ thống cho phép khách hàng nhập các thông tin cá nhân bổ sung (email, nghề nghiệp) trước khi bắt đầu quy trình eKYC |
| **Priority** | Medium |
| **Actor** | Khách hàng |

**Pre-conditions:** Số điện thoại đã được xác thực (FR-SRS-01)

**Main Flow:**
1. Hệ thống hiển thị form nhập thông tin: Họ tên, Email, Nghề nghiệp, Nguồn thu nhập
2. Khách hàng nhập thông tin
3. Hệ thống kiểm tra định dạng Email hợp lệ (nếu có)
4. Hệ thống lưu thông tin tạm thời
5. Chuyển sang màn hình Chụp CCCD

**Post-conditions:** Thông tin cá nhân cơ bản được lưu trữ tạm thời trong phiên

---

### 3.2 Module 2: Upload & Đọc CCCD (OCR)

---

#### FR-SRS-03: Chụp ảnh CCCD mặt trước & mặt sau

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-03 |
| **Tên yêu cầu** | Chụp và tải lên hình ảnh CCCD |
| **Mô tả** | Ứng dụng cung cấp giao diện camera thông minh để khách hàng chụp ảnh mặt trước và mặt sau của CCCD gắn chip |
| **Priority** | High |
| **Actor** | Khách hàng |

**Pre-conditions:**
- Số điện thoại đã xác thực (FR-SRS-01)
- Ứng dụng đã được cấp quyền truy cập Camera

**Main Flow:**
1. Ứng dụng hiển thị khung căn chỉnh hình chữ nhật và hướng dẫn chụp mặt trước CCCD
2. Hệ thống tự động phát hiện khung giấy tờ và chụp khi chất lượng đạt yêu cầu
3. Ứng dụng kiểm tra chất lượng ảnh thô (độ sáng, độ nét, góc chụp)
4. Nếu ảnh mặt trước đạt, hiển thị hướng dẫn chụp mặt sau CCCD
5. Khách hàng lật CCCD và chụp mặt sau
6. Ứng dụng kiểm tra chất lượng ảnh mặt sau
7. Khách hàng nhấn "Tiếp tục" để tải 2 ảnh lên máy chủ

**Alternate Flow:**
- **AF-01 (Không phát hiện giấy tờ)**: Hiển thị cảnh báo "Không tìm thấy giấy tờ. Vui lòng đặt CCCD vào khung hình"
- **AF-02 (Ảnh mờ/lóa)**: Yêu cầu chụp lại, hướng dẫn cụ thể "Tránh bóng đổ và lóa sáng"

**Exception Flow:**
- **EF-01 (Chụp lại quá 3 lần)**: Chuyển hồ sơ sang luồng xác minh thủ công

**Post-conditions:**
- 2 ảnh CCCD mặt trước và mặt sau được lưu trữ tạm thời trên server
- Sẵn sàng chuyển cho AI OCR xử lý

---

#### FR-SRS-04: AI OCR trích xuất thông tin tự động

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-04 |
| **Tên yêu cầu** | AI OCR trích xuất thông tin từ CCCD |
| **Mô tả** | Hệ thống AI OCR tự động nhận diện và trích xuất toàn bộ thông tin cá nhân từ ảnh chụp CCCD |
| **Priority** | High |
| **Actor** | AI OCR Engine |

**Pre-conditions:** Ảnh CCCD mặt trước và mặt sau đã được tải lên (FR-SRS-03)

**Main Flow:**
1. Hệ thống gửi ảnh CCCD sang AI OCR Engine
2. AI OCR xác định loại giấy tờ (CCCD gắn chip)
3. AI OCR trích xuất các trường thông tin: Số CCCD, Họ tên, Ngày sinh, Giới tính, Quốc tịch, Quê quán, Nơi thường trú, Ngày cấp, Ngày hết hạn
4. AI OCR trả về dữ liệu dạng text kèm Confidence Score cho từng trường
5. Hệ thống kiểm tra Confidence Score của các trường quan trọng
6. Hệ thống hiển thị thông tin trích xuất lên form để khách hàng rà soát

**Alternate Flow:**
- **AF-01 (Confidence Score >= 90%)**: Tự động phê duyệt thông tin
- **AF-02 (Confidence Score 70-89%)**: Đánh cờ nghi vấn, chuyển duyệt thủ công

**Exception Flow:**
- **EF-01 (Score < 70%)**: Yêu cầu chụp lại CCCD

**Post-conditions:**
- Thông tin CCCD được trích xuất dưới dạng text
- Dữ liệu sẵn sàng cho bước xác thực sinh trắc

---

#### FR-SRS-05: Rà soát và chỉnh sửa thông tin OCR

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-05 |
| **Tên yêu cầu** | Cho phép khách hàng rà soát và chỉnh sửa thông tin OCR |
| **Mô tả** | Khách hàng có thể xem lại thông tin do OCR trích xuất và chỉnh sửa nếu phát hiện sai sót |
| **Priority** | Medium |
| **Actor** | Khách hàng |

**Pre-conditions:** AI OCR đã trích xuất thông tin (FR-SRS-04)

**Main Flow:**
1. Hệ thống hiển thị form thông tin đã được OCR điền sẵn
2. Khách hàng kiểm tra từng trường thông tin
3. Nếu có sai sót, khách hàng nhấp vào trường và chỉnh sửa
4. Hệ thống đánh dấu các trường đã chỉnh sửa bằng flag
5. Khách hàng nhấn "Xác nhận thông tin"

**Post-conditions:** Thông tin đã được xác nhận, lưu cả bản gốc OCR và bản chỉnh sửa

---

### 3.3 Module 3: Xác thực khuôn mặt (Face Verification)

---

#### FR-SRS-06: Quét khuôn mặt & Liveness Detection

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-06 |
| **Tên yêu cầu** | Quét khuôn mặt động và kiểm tra thực thể sống |
| **Mô tả** | Hệ thống yêu cầu khách hàng thực hiện các cử động khuôn mặt trước camera để xác nhận người dùng thật |
| **Priority** | High |
| **Actor** | Khách hàng, AI Biometric Engine |

**Pre-conditions:** Đã hoàn thành bước OCR (FR-SRS-04) và xác nhận thông tin (FR-SRS-05)

**Main Flow:**
1. Ứng dụng kích hoạt camera trước, hiển thị khung hình bầu dục
2. Hệ thống yêu cầu khách hàng thực hiện các động tác ngẫu nhiên: nhìn thẳng, quay trái, quay phải, mỉm cười
3. AI Biometric Engine phân tích luồng video thời gian thực
4. Xác nhận Liveness Detection: Pass
5. Hệ thống ghi nhận kết quả và trích xuất ảnh chân dung tốt nhất từ video

**Alternate Flow:**
- **AF-01 (Hướng dẫn lại)**: Nếu khách hàng làm sai động tác, hướng dẫn lại bằng giọng nói và hình ảnh

**Exception Flow:**
- **EF-01 (Phát hiện giả mạo)**: Từ chối ngay lập tức, ghi log rủi ro
- **EF-02 (Quét lại 3 lần không đạt)**: Khóa đăng ký eKYC 24h

**Post-conditions:**
- Xác nhận khách hàng là thực thể sống
- Ảnh chân dung chất lượng cao sẵn sàng cho bước so khớp

---

#### FR-SRS-07: So khớp khuôn mặt (Face Matching)

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-07 |
| **Tên yêu cầu** | So khớp sinh trắc học khuôn mặt |
| **Mô tả** | Hệ thống AI so khớp khuôn mặt thực tế với ảnh trên CCCD để xác nhận cùng một người |
| **Priority** | High |
| **Actor** | AI Biometric Engine |

**Pre-conditions:**
- Đã có ảnh chân dung từ Liveness Detection (FR-SRS-06)
- Đã có ảnh chân dung từ CCCD (FR-SRS-04)

**Main Flow:**
1. AI Biometric trích xuất vector đặc trưng khuôn mặt từ 2 ảnh
2. Tính toán độ tương đồng (Similarity Score)
3. So sánh với ngưỡng cấu hình (>= 85%)
4. Trả về kết quả: Pass/Fail/Pending Review

**Exception Flow:**
- **EF-01 (Score >= 85%)**: Pass - tự động duyệt
- **EF-02 (Score 70-84%)**: Đánh cờ - chuyển duyệt thủ công
- **EF-03 (Score < 70%)**: Fail - từ chối

**Post-conditions:** Kết quả so khớp được ghi nhận vào hồ sơ eKYC

---

### 3.4 Module 4: Kích hoạt tài khoản (Account Activation)

---

#### FR-SRS-08: Kiểm tra AML/PEP và trùng lặp CIF

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-08 |
| **Tên yêu cầu** | Kiểm tra danh sách đen AML/PEP và đối soát CIF |
| **Mô tả** | Hệ thống tự động tra cứu thông tin khách hàng với AML/PEP và kiểm tra trùng lặp CIF |
| **Priority** | High |
| **Actor** | AML/PEP Engine, Core Banking |

**Pre-conditions:** Đã hoàn tất xác thực sinh trắc (FR-SRS-06, FR-SRS-07)

**Main Flow:**
1. Gửi Họ tên, Ngày sinh, Số CCCD sang AML/PEP Engine
2. AML/PEP trả về kết quả: Clean/Hit
3. Gửi Số CCCD sang Core Banking kiểm tra CIF trùng
4. Core Banking trả về: Chưa có CIF / Đã có CIF

**Exception Flow:**
- **EF-01 (AML Hit)**: Từ chối mở tài khoản, ghi log đặc biệt
- **EF-02 (Đã có CIF)**: Hướng dẫn đăng nhập/khôi phục mật khẩu

**Post-conditions:** Khách hàng được xác nhận sạch AML/PEP và chưa có CIF

---

#### FR-SRS-09: Tạo CIF & Mở tài khoản tự động

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-09 |
| **Tên yêu cầu** | Tạo CIF và mở tài khoản tự động trên Core Banking |
| **Mô tả** | Hệ thống tự động tạo mã CIF và mở tài khoản thanh toán trên Core Banking (Zero Manual Operation) |
| **Priority** | High |
| **Actor** | Core Banking (CIF Engine) |

**Pre-conditions:** Hồ sơ đã Pass: OCR >= 90%, Face >= 85%, AML Clean, Không trùng CIF

**Main Flow:**
1. Hệ thống đóng gói thông tin eKYC
2. Gọi API tạo CIF trên Core Banking
3. Core Banking trả về mã CIF
4. Gọi API mở tài khoản thanh toán
5. Core Banking trả về số tài khoản
6. Hệ thống lưu CIF và số tài khoản

**Alternate Flow:**
- **AF-01 (Manual Review)**: Nếu hồ sơ đang ở trạng thái Pending Review, chờ Giao dịch viên phê duyệt rồi mới gọi Core Banking

**Exception Flow:**
- **EF-01 (Core Banking lỗi)**: Ghi nhận hàng đợi retry, tối đa 3 lần

**Post-conditions:** Khách hàng có CIF và tài khoản hoạt động

---

#### FR-SRS-10: Gửi thông báo kết quả qua SMS/Email

| Mục | Mô tả |
|:---|:---|
| **ID** | FR-SRS-10 |
| **Tên yêu cầu** | Gửi thông báo kết quả mở tài khoản |
| **Mô tả** | Hệ thống tự động gửi SMS và Email thông báo kết quả mở tài khoản cho khách hàng |
| **Priority** | High |
| **Actor** | SMS Gateway, Email Service |

**Pre-conditions:** CIF và tài khoản đã được tạo thành công (FR-SRS-09) hoặc hồ sơ bị từ chối

**Main Flow:**
1. Hệ thống nhận thông tin tài khoản, CIF, SĐT, Email
2. Gửi SMS chúc mừng kèm số tài khoản và hướng dẫn đăng nhập
3. Gửi Email kèm Hợp đồng mở tài khoản điện tử (PDF)
4. Ghi nhận trạng thái gửi thành công

**Alternate Flow:**
- **AF-01 (Từ chối hồ sơ)**: Gửi SMS/Email thông báo từ chối kèm lý do và hướng dẫn ra quầy giao dịch

**Post-conditions:** Khách hàng nhận được thông tin tài khoản đầy đủ

---

## PHẦN 4: NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

### 4.1 Security Requirements (Yêu cầu bảo mật)

| ID | Tên yêu cầu | Mô tả chi tiết | Tiêu chuẩn đo lường |
|:---|:---|:---|:---|
| **NFR-SEC-01** | Mã hóa đường truyền | Toàn bộ kết nối API giữa Mobile App và Backend phải sử dụng giao thức bảo mật | TLS 1.3 |
| **NFR-SEC-02** | Mã hóa lưu trữ | Dữ liệu nhạy cảm (Số CCCD, ảnh sinh trắc, thông tin cá nhân) phải được mã hóa khi lưu trữ trong database | AES-256 |
| **NFR-SEC-03** | Xác thực phiên làm việc | Sử dụng JWT token có thời gian hết hạn ngắn cho các phiên API của khách hàng | JWT, hết hạn <= 15 phút |
| **NFR-SEC-04** | Xác thực đa nhân tố | Hệ thống Backoffice của Giao dịch viên bắt buộc xác thực MFA | OTP + Mật khẩu |
| **NFR-SEC-05** | Nhật ký kiểm toán | Mọi thao tác truy cập dữ liệu cá nhân, phê duyệt/từ chối phải được ghi trong Audit Log không thể chỉnh sửa | Audit Log: IP, Time, UserID, Action |
| **NFR-SEC-06** | Chống Brute-force OTP | Giới hạn số lần nhập OTP sai (tối đa 3 lần) trước khi khóa 15 phút | Lock 15 phút sau 3 lần sai |
| **NFR-SEC-07** | Chống tấn công Replay | Sử dụng nonce/timestamp trong mỗi request API để chống tấn công phát lại | Nonce + Timestamp |

### 4.2 Performance Requirements (Yêu cầu hiệu năng)

| ID | Tên yêu cầu | Mô tả chi tiết | Tiêu chuẩn đo lường |
|:---|:---|:---|:---|
| **NFR-PER-01** | Thời gian xử lý OCR | Thời gian từ lúc gửi ảnh đến lúc nhận kết quả OCR | <= 5 giây (P95) |
| **NFR-PER-02** | Thời gian Face Verification | Thời gian phân tích Liveness Detection + Face Matching | <= 3 giây (P95) |
| **NFR-PER-03** | Thời gian phản hồi API | Thời gian phản hồi trung bình các API endpoint eKYC | <= 2 giây (P95) |
| **NFR-PER-04** | Thời gian gửi OTP | Thời gian từ lúc yêu cầu đến lúc khách hàng nhận được SMS OTP | <= 5 giây |
| **NFR-PER-05** | Thời gian tạo tài khoản | Thời gian từ lúc gọi API Core Banking đến khi tài khoản được tạo | <= 3 giây |

### 4.3 Availability Requirements (Yêu cầu về tính sẵn sàng)

| ID | Tên yêu cầu | Mô tả chi tiết | Tiêu chuẩn đo lường |
|:---|:---|:---|:---|
| **NFR-AVL-01** | Tỷ lệ hoạt động | Hệ thống eKYC phải đảm bảo độ sẵn sàng hoạt động | 99.99% (Downtime <= 52.56 phút/năm) |
| **NFR-AVL-02** | RTO | Mục tiêu thời gian phục hồi sau thảm họa | RTO <= 15 phút |
| **NFR-AVL-03** | RPO | Mục tiêu điểm phục hồi dữ liệu | RPO <= 1 phút |
| **NFR-AVL-04** | Xử lý đồng thời | Hỗ trợ số lượng giao dịch đồng thời tối đa | >= 500 TPS |

### 4.4 Scalability Requirements (Yêu cầu về khả năng mở rộng)

| ID | Tên yêu cầu | Mô tả chi tiết | Tiêu chuẩn đo lường |
|:---|:---|:---|:---|
| **NFR-SCL-01** | Dung lượng người dùng | Hệ thống phải chịu tải tối thiểu số người dùng hoạt động | 1,000,000 users |
| **NFR-SCL-02** | Mở rộng ngang | Hệ thống cho phép thêm instance mới mà không gián đoạn dịch vụ | Horizontal scaling |
| **NFR-SCL-03** | Auto-scaling | Tự động mở rộng tài nguyên khi tải tăng cao | Dựa trên CPU/Memory threshold |

### 4.5 Reliability Requirements (Yêu cầu về độ tin cậy)

| ID | Tên yêu cầu | Mô tả chi tiết | Tiêu chuẩn đo lường |
|:---|:---|:---|:---|
| **NFR-RLB-01** | Circuit Breaker | Áp dụng Circuit Breaker khi gọi các dịch vụ AI và Core Banking | Ngăn lỗi dây chuyền |
| **NFR-RLB-02** | Cơ chế Retry | Tự động retry tối đa 3 lần cho các lỗi mạng tạm thời | Retry 3 lần, exponential backoff |
| **NFR-RLB-03** | Timeout | Thiết lập timeout cho mỗi API call | <= 10 giây |

### 4.6 Compliance Requirements (Yêu cầu tuân thủ)

| ID | Tên yêu cầu | Mô tả chi tiết | Tiêu chuẩn đo lường |
|:---|:---|:---|:---|
| **NFR-CMP-01** | Thông tư NHNN | Tuân thủ quy định eKYC của Ngân hàng Nhà nước Việt Nam | Thông tư 16/2020/TT-NHNN |
| **NFR-CMP-02** | Bảo vệ dữ liệu cá nhân | Tuân thủ quy định bảo vệ dữ liệu cá nhân | Nghị định 13/2023/NĐ-CP |
| **NFR-CMP-03** | ISO 27001 | Hệ thống đạt chứng nhận quản lý an toàn thông tin | ISO/IEC 27001:2022 |

---

## PHẦN 5: VISUAL DIAGRAM (SƠ ĐỒ TRỰC QUAN)

### 5.1 Use Case Diagram (Sơ đồ ca sử dụng)

Sơ đồ dưới đây mô tả các tác nhân (Actors) và các ca sử dụng (Use Cases) của hệ thống eKYC ABC Bank:

```mermaid
graph TB
    subgraph "Module 1: Đăng ký tài khoản"
        UC1[Đăng ký thông tin]
        UC2[Xác thực OTP]
    end

    subgraph "Module 2: Upload & Đọc CCCD"
        UC3[Chụp ảnh CCCD]
        UC4[Trích xuất OCR]
        UC5[Rà soát thông tin]
    end

    subgraph "Module 3: Xác thực khuôn mặt"
        UC6[Quét khuôn mặt]
        UC7[Kiểm tra Liveness]
        UC8[So khớp khuôn mặt]
    end

    subgraph "Module 4: Kích hoạt tài khoản"
        UC9[Kiểm tra AML/PEP]
        UC10[Tạo CIF & tài khoản]
        UC11[Gửi thông báo]
    end

    %% Actors
    Customer((Khách hàng))
    OCR_Engine[/AI OCR Engine/]
    Biometric_Engine[/AI Biometric Engine/]
    Core_Banking[/Core Banking System/]
    SMS_Gateway[/SMS & Email Gateway/]
    AML_System[/AML/PEP System/]
    Teller((Giao dịch viên))

    %% Customer relationships
    Customer --> UC1
    Customer --> UC2
    Customer --> UC3
    Customer --> UC5
    Customer --> UC6

    %% Include relationships
    UC1 -.->|<<include>>| UC2
    UC3 -.->|<<include>>| UC4
    UC6 -.->|<<include>>| UC7
    UC6 -.->|<<include>>| UC8
    UC4 -.->|<<extend>>| UC5

    %% System actor relationships
    UC4 --> OCR_Engine
    UC7 --> Biometric_Engine
    UC8 --> Biometric_Engine
    UC9 --> AML_System
    UC10 --> Core_Banking
    UC11 --> SMS_Gateway

    %% Teller relationships
    Teller --> UC5
    Teller --> UC9

    %% Cross-module flows
    UC2 --> UC3
    UC5 --> UC6
    UC8 --> UC9
    UC9 --> UC10
    UC10 --> UC11
```

### 5.2 Activity Flow Diagram (Sơ đồ luồng hoạt động)

Sơ đồ dưới đây mô tả toàn bộ luồng xử lý từ khi khách hàng bắt đầu đăng ký đến khi nhận được tài khoản:

```mermaid
flowchart TD
    Start([Bắt đầu]) --> Step1[Mở ứng dụng ABC Bank]
    Step1 --> Step2[Nhập SĐT & Xác thực OTP]
    Step2 -- OTP hợp lệ --> Step3[Chụp CCCD mặt trước & mặt sau]
    Step2 -- Sai OTP 3 lần --> Lock[Khóa 15 phút]
    
    Step3 --> Step4[AI OCR trích xuất thông tin]
    Step4 -- Score >= 90% --> Step5[Khách hàng rà soát thông tin]
    Step4 -- Score 70-89% --> Flag1[Đánh cờ nghi vấn]
    Step4 -- Score < 70% --> Retry1{Yêu cầu chụp lại}
    Retry1 -- Đã chụp < 3 lần --> Step3
    Retry1 -- >= 3 lần --> Manual[Chuyển duyệt thủ công]
    
    Step5 --> Step6[Quét khuôn mặt & Liveness Detection]
    Flag1 --> Step6
    
    Step6 -- Liveness Pass --> Step7[So khớp khuôn mặt với CCCD]
    Step6 -- Liveness Fail --> Reject1[Từ chối - Nghi vấn giả mạo]
    
    Step7 -- Score >= 85% --> Step8[Kiểm tra AML/PEP]
    Step7 -- Score 70-84% --> Flag2[Đánh cờ nghi vấn]
    Step7 -- Score < 70% --> Retry2{Yêu cầu quét lại}
    Retry2 -- Đã quét < 3 lần --> Step6
    Retry2 -- >= 3 lần --> Manual
    
    Step8 -- Clean --> Step9[Kiểm tra trùng CIF]
    Step8 -- AML Hit --> Reject2[Từ chối - AML Blacklist]
    
    Step9 -- Chưa có CIF --> Step10[Tạo CIF & Mở tài khoản]
    Step9 -- Đã có CIF --> Guide[Hướng dẫn đăng nhập]
    
    Step10 --> Step11[Gửi SMS & Email thông báo]
    Step11 --> End([Hoàn thành - Có tài khoản])
    
    Manual --> TellerReview[Giao dịch viên xem xét]
    TellerReview -- Phê duyệt --> Step10
    TellerReview -- Từ chối --> Reject3[Gửi thông báo từ chối]
    
    Flag2 --> Manual
```

### 5.3 Sequence Diagram - Luồng xử lý eKYC tự động thành công

```mermaid
sequenceDiagram
    participant Customer as Khách hàng
    participant MobileApp as Ứng dụng Mobile
    participant eKYC as Hệ thống eKYC
    participant OCR as AI OCR Engine
    participant Biometric as AI Biometric
    participant AML as AML/PEP System
    participant Core as Core Banking
    participant Notif as SMS/Email Gateway

    Customer->>MobileApp: Mở ứng dụng & Đăng ký
    MobileApp->>eKYC: Gửi yêu cầu đăng ký
    eKYC->>Customer: Yêu cầu xác thực OTP
    Customer->>eKYC: Nhập OTP
    eKYC-->>Customer: Xác thực OTP thành công

    Customer->>MobileApp: Chụp CCCD mặt trước & sau
    MobileApp->>eKYC: Upload ảnh CCCD
    eKYC->>OCR: Gửi ảnh OCR
    OCR-->>eKYC: Trả dữ liệu + Confidence Score
    eKYC-->>Customer: Hiển thị thông tin trích xuất
    Customer->>eKYC: Xác nhận thông tin

    Customer->>MobileApp: Thực hiện Face Scan
    MobileApp->>eKYC: Gửi video khuôn mặt
    eKYC->>Biometric: Liveness Detection + Face Matching
    Biometric-->>eKYC: Kết quả Liveness + Similarity Score

    eKYC->>AML: Tra cứu AML/PEP
    AML-->>eKYC: Clean
    eKYC->>Core: Kiểm tra trùng CIF
    Core-->>eKYC: Chưa có CIF
    eKYC->>Core: Tạo CIF & Mở tài khoản
    Core-->>eKYC: CIF + Số tài khoản
    eKYC->>Notif: Gửi SMS/Email thông báo
    Notif-->>Customer: Nhận thông báo thành công
    eKYC-->>Customer: Kết quả mở tài khoản thành công
```

---

*--- Hết tài liệu SRS ---*

| Phê duyệt | Chức vụ | Ký tên |
|:---|:---|:---|
| Soạn thảo | Nhóm BA | |
| Rà soát | Trưởng phòng BA | |
| Phê duyệt | Ban Giám đốc | |
