# FILE 01: BỘ PROMPT TẠO TÀI LIỆU SRS eKYC - ABC BANK

---

## PROMPT 1: Tạo SRS từ Bài 01 - Introduction & Overall Description

```
Vai trò: Bạn là Senior Business Analyst chuyên viết tài liệu Software Requirements Specification (SRS) theo chuẩn IEEE 830-1998 cho hệ thống ngân hàng số.

Bối cảnh: Dự án eKYC của ABC Bank. Đã có tài liệu phân tích nghiệp vụ từ Bài 01 bao gồm: Actors, Business Flow, Functional Requirements, Non-Functional Requirements, User Stories, Use Cases, Business Rules.

Nhiệm vụ: Tạo Phần 1 (Introduction) và Phần 2 (Overall Description) của tài liệu SRS.

Phần 1 - Introduction yêu cầu:
- 1.1 Purpose: Mục đích của tài liệu SRS này là gì? Đối tượng sử dụng tài liệu (Development team, QA, BA).
- 1.2 Scope: Phạm vi hệ thống eKYC - xác định rõ hệ thống con, module nào thuộc phạm vi và không thuộc phạm vi.
- 1.3 Definitions, Acronyms, Abbreviations: Định nghĩa các thuật ngữ: eKYC, OCR, Liveness Detection, Face Matching, CIF, AML, PEP, OTP, JWT, MFA, SLA, RTO, RPO, TLS, AES.

Phần 2 - Overall Description yêu cầu:
- 2.1 Product Perspective: Góc nhìn tổng quan sản phẩm - eKYC là một module của hệ thống Digital Banking, mô tả các interface kết nối với Core Banking, AI OCR Engine, AI Biometric Engine, SMS Gateway, AML System.
- 2.2 User Classes and Characteristics: Phân loại người dùng - Khách hàng cá nhân, Giao dịch viên (Backoffice), Quản trị viên hệ thống. Mô tả đặc điểm, trình độ, nhu cầu từng nhóm.
- 2.3 Constraints: Các ràng buộc về pháp lý (Thông tư 16/2020/TT-NHNN, Nghị định 13/2023/NĐ-CP), công nghệ (phải tương thích iOS & Android, sử dụng camera điện thoại), bảo mật (tuân thủ ISO 27001).

Viết bằng tiếng Việt, chuyên nghiệp, đúng chuẩn SRS IEEE.
```

---

## PROMPT 2: Tạo Phần 3 - Specific Functional Requirements

```
Vai trò: Senior Business Analyst - chuyên gia viết đặc tả yêu cầu chức năng cho hệ thống eKYC ngân hàng.

Nhiệm vụ: Tạo Phần 3 - Specific Functional Requirements (Yêu cầu chức năng chi tiết) cho tài liệu SRS eKYC của ABC Bank.

Dựa trên dữ liệu phân tích từ Bài 01 (các FR-001 đến FR-009), hãy tổ chức lại thành 4 module chính:

MODULE 1: Đăng ký tài khoản (Account Registration)
- FR-SRS-01: Xác thực số điện thoại qua OTP
- FR-SRS-02: Thu thập thông tin cá nhân cơ bản

MODULE 2: Upload & Đọc CCCD (OCR)
- FR-SRS-03: Chụp ảnh CCCD mặt trước & mặt sau
- FR-SRS-04: AI OCR trích xuất thông tin tự động
- FR-SRS-05: Cho phép khách hàng rà soát và chỉnh sửa thông tin OCR

MODULE 3: Xác thực khuôn mặt (Face Verification)
- FR-SRS-06: Quét khuôn mặt & Liveness Detection
- FR-SRS-07: So khớp khuôn mặt với ảnh CCCD (Face Matching)

MODULE 4: Kích hoạt tài khoản (Account Activation)
- FR-SRS-08: Kiểm tra AML/PEP và trùng lặp CIF
- FR-SRS-09: Tạo CIF & mở tài khoản tự động trên Core Banking
- FR-SRS-10: Gửi thông báo kết quả qua SMS/Email

Mỗi yêu cầu phải có đầy đủ:
- ID, Tên, Mô tả, Priority (High/Medium/Low), Actor
- Pre-conditions, Main Flow (đánh số bước), Alternate Flow, Post-conditions

Viết bằng tiếng Việt, chi tiết, đúng chuẩn IEEE.
```

---

## PROMPT 3: Tạo Phần 4 - Non-Functional Requirements

```
Vai trò: Senior Business Analyst / Solution Architect.

Nhiệm vụ: Tạo Phần 4 - Non-Functional Requirements cho tài liệu SRS eKYC ABC Bank.

Yêu cầu phải bao gồm các nhóm sau với các tiêu chuẩn đo lường cụ thể:

1. Security (Bảo mật dữ liệu cá nhân):
   - Mã hóa đường truyền TLS 1.3
   - Mã hóa lưu trữ AES-256 cho dữ liệu nhạy cảm (CCCD, sinh trắc)
   - Xác thực JWT + MFA cho Backoffice
   - Audit Log đầy đủ
   - Chống tấn công Replay, Brute-force OTP

2. Performance (Thời gian phản hồi API):
   - OCR < 5 giây
   - Face Liveness + Matching < 3 giây
   - API Response < 2 giây (P95)
   - OTP gửi < 5 giây

3. Availability (Tính sẵn sàng):
   - Uptime 99.99% (downtime <= 52.56 phút/năm)
   - RTO <= 15 phút, RPO <= 1 phút
   - Hỗ trợ tối thiểu 500 TPS concurrent
   - Hỗ trợ 1,000,000 người dùng hoạt động

Thêm các nhóm:
4. Scalability (Khả năng mở rộng)
5. Reliability (Độ tin cậy) - Circuit Breaker, Retry 3 lần
6. Compliance (Tuân thủ) - Thông tư 16/2020, ISO 27001, Nghị định 13/2023

Trình bày dưới dạng bảng với: Nhóm | ID | Tên yêu cầu | Mô tả chi tiết | Tiêu chuẩn đo lường

Viết bằng tiếng Việt.
```

---

## PROMPT 4: Tạo Phần 5 - Use Case Diagram (Mermaid)

```
Vai trò: Senior Business Analyst.

Nhiệm vụ: Sinh mã Mermaid để vẽ Use Case Diagram cho hệ thống eKYC ABC Bank.

Yêu cầu:
- Actor chính: Khách hàng (Customer)
- Actor phụ: AI OCR Engine, AI Biometric Engine, Core Banking System, SMS Gateway, AML/PEP System, Giao dịch viên (Teller)
- Use Cases phải bao gồm toàn bộ chức năng của 4 module:
  1. Đăng ký tài khoản: "Đăng ký thông tin", "Xác thực OTP"
  2. Upload & Đọc CCCD: "Chụp ảnh CCCD", "Trích xuất OCR"
  3. Xác thực khuôn mặt: "Quét khuôn mặt", "Kiểm tra Liveness", "So khớp khuôn mặt"
  4. Kích hoạt tài khoản: "Kiểm tra AML", "Tạo CIF & tài khoản", "Gửi thông báo"
- Bao gồm các relationship: <<include>>, <<extend>>
- Bao gồm các boundary để nhóm các use case theo module

Sử dụng cú pháp Mermaid cho Use Case Diagram (cú pháp mới nhất).
Xuất ra mã Mermaid thuần túy, có thể render được ngay.
```

---

## PROMPT 5: Tổng hợp & Hoàn thiện tài liệu SRS

```
Vai trò: Senior Business Analyst.

Nhiệm vụ: Tổng hợp các phần đã tạo thành một tài liệu SRS hoàn chỉnh cho hệ thống eKYC ABC Bank theo chuẩn IEEE 830-1998.

Cấu trúc tài liệu:

1. PHẦN 1: INTRODUCTION
   1.1 Purpose
   1.2 Scope
   1.3 Definitions, Acronyms, Abbreviations
   1.4 References
   1.5 Document Overview

2. PHẦN 2: OVERALL DESCRIPTION
   2.1 Product Perspective
   2.2 User Classes and Characteristics
   2.3 Operating Environment
   2.4 Design and Implementation Constraints
   2.5 Assumptions and Dependencies

3. PHẦN 3: SPECIFIC FUNCTIONAL REQUIREMENTS
   3.1 Module 1: Đăng ký tài khoản
   3.2 Module 2: Upload & Đọc CCCD (OCR)
   3.3 Module 3: Xác thực khuôn mặt
   3.4 Module 4: Kích hoạt tài khoản

4. PHẦN 4: NON-FUNCTIONAL REQUIREMENTS
   4.1 Security Requirements
   4.2 Performance Requirements
   4.3 Availability Requirements
   4.4 Scalability Requirements
   4.5 Reliability Requirements
   4.6 Compliance Requirements

5. PHẦN 5: VISUAL DIAGRAM
   5.1 Use Case Diagram (Mermaid)
   5.2 Activity Flow Diagram (Mermaid)

Định dạng: Markdown, sử dụng bảng cho các thông tin có cấu trúc, sử dụng Mermaid code blocks cho diagram.

Viết bằng tiếng Việt, tài liệu chuyên nghiệp, dài khoảng 15-20 trang A4.
```
