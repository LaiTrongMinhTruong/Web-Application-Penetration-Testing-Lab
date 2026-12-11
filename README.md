# Web Application Penetration-Testing Lab in an Isolated VPC

**Môn học:** Điện toán đám mây  
**Nhóm đề tài:** Security & Compliance  
**Sinh viên thực hiện:** Lại Trọng Minh Trường — MSSV: `21110934` *(Thực hiện cá nhân — 1 sinh viên)*  
**Môi trường triển khai:** AWS Learner Lab (`us-east-1` — US East, N. Virginia)

---

## 1. Mô tả dự án

Dự án xây dựng một **môi trường kiểm thử xâm nhập (Penetration Testing Lab) hợp pháp và cô lập hoàn toàn** trong một VPC riêng trên AWS nhằm thực hành khai thác và khắc phục các lỗ hổng bảo mật web theo chuẩn **OWASP Top 10**.

Hệ thống được thiết kế theo nguyên tắc **cô lập mạng và đặc quyền tối thiểu**:
- Đặt máy tấn công (**EC2 Kali Linux `t3.medium`**) và ứng dụng web mục tiêu (**OWASP Juice Shop / DVWA**) trong cùng một VPC riêng (`10.0.0.0/16`).
- Sử dụng **AWS Systems Manager (Session Manager)** để truy cập và quản trị máy ảo thay vì mở cổng SSH (`22`) ra ngoài Internet.
- Khóa chặt Security Groups để chỉ cho phép lưu lượng kiểm thử diễn ra giữa máy tấn công và máy mục tiêu trong nội bộ VPC, tuyệt đối không phát sinh lưu lượng tấn công ra Internet và tuân thủ nghiêm ngặt **AWS Penetration Testing Policy**.

---

## 2. Dịch vụ AWS sử dụng & Tuân thủ giới hạn Learner Lab

- **Dịch vụ cốt lõi:** Amazon VPC, Amazon EC2, AWS Systems Manager (Session Manager), Amazon CloudWatch, IAM (`LabRole` / `LabInstanceProfile`).
- **Quy chuẩn vận hành:**
  - Chỉ triển khai tại vùng `us-east-1`.
  - Sử dụng sẵn `LabRole` / `LabInstanceProfile` (không tự tạo IAM User/Role mới).
  - Tuân thủ giới hạn tài nguyên (EC2 từ `nano` đến `large`, EBS `gp2`/`gp3` ≤ 100 GB).
  - Gắn thẻ `Project=Pentest-Lab` và `Owner=LaiTrongMinhTruong` cho mọi tài nguyên; dừng/xóa tài nguyên sau mỗi phiên làm việc để tối ưu chi phí.

---

## 3. Sản phẩm dự kiến (Phase 1 — 4 tuần)

- Hạ tầng VPC cô lập hoạt động thực tế trên AWS Learner Lab.
- 01 máy chủ tấn công EC2 Kali Linux (`t3.medium`) và 01 ứng dụng web mục tiêu (OWASP Juice Shop hoặc DVWA).
- Khai thác và **khắc phục (remediate) tối thiểu 6 lỗ hổng** thuộc OWASP Top 10.
- Báo cáo kiểm thử xâm nhập chuẩn (Standard Pentest Report), sơ đồ kiến trúc, bộ minh chứng đầy đủ trên GitHub và video demo (≤ 10 phút).

---

## 4. Kế hoạch thực hiện chi tiết (4 tuần)

| Tuần | Giai đoạn | Công việc cụ thể | Trạng thái |
| :-: | :--- | :--- | :---: |
| **Tuần 1** | **Khảo sát & Dựng nền tảng** | Nghiên cứu VPC, EC2, Systems Manager và chính sách pentest AWS; thiết kế kiến trúc; tạo VPC cô lập (`10.0.0.0/16`), Public/Private Subnets, Route Tables, Internet Gateway; cấu hình `SG-Kali-Attacker` và `SG-Target-App`; gắn Tags (`Project`, `Owner`); kiểm tra `LabRole`; lưu minh chứng vào `evidence/week-1/`. | Hoàn thành |
| **Tuần 2** | **Triển khai thành phần lõi** | Khởi tạo EC2 Kali Linux (`t3.medium`) và EC2 chạy ứng dụng mục tiêu (OWASP Juice Shop / DVWA) gắn `LabInstanceProfile`; thiết lập kết nối an toàn qua AWS Systems Manager (Session Manager); kiểm thử kết nối nội bộ giữa máy tấn công và máy mục tiêu; lưu minh chứng vào `evidence/week-2/`. | Kế hoạch |
| **Tuần 3** | **Tích hợp, Bảo mật, Giám sát & Pentest** | Siết chặt bảo mật và kiểm tra tính cô lập của VPC; bật giám sát bằng Amazon CloudWatch; áp dụng tự động hóa / IaC (nếu phù hợp); thực hiện khai thác và khắc phục (remediate) tối thiểu 6 lỗ hổng OWASP Top 10; ghi nhận bằng chứng vào `evidence/week-3/`. | Kế hoạch |
| **Tuần 4** | **Kiểm thử tổng thể & Bàn giao** | Kiểm thử toàn bộ hệ thống đầu cuối; tối ưu chi phí, tổng hợp chi phí cuối kỳ và dọn dẹp tài nguyên; hoàn thiện sơ đồ kiến trúc, báo cáo pentest chuẩn và quay video demo (≤ 10 phút); hoàn tất `evidence/week-4/`. | Kế hoạch |

---

## 5. Cấu trúc thư mục

```text
.
├── evidence/
│   ├── week-1/          # Minh chứng Tuần 1 (VPC, Tags, Security Groups, IAM LabRole)
│   ├── week-2/          # Minh chứng Tuần 2 (EC2 Kali, Target App, SSM Session Manager)
│   ├── week-3/          # Minh chứng Tuần 3 (CloudWatch, khai thác & vá >= 6 lỗ hổng)
│   └── week-4/          # Minh chứng Tuần 4 (Kiểm thử tổng thể, báo cáo chi phí, dọn dẹp)
├── iac/                 # (Dự kiến) Template hạ tầng dưới dạng mã (CloudFormation / Terraform)
├── docs/                # (Dự kiến) Sơ đồ kiến trúc và báo cáo pentest
├── .gitignore
└── README.md