# AWS Chaos Lab

Cloud Computing đợt 2 · HK1 2026–2027 · Nhóm Advanced · GVHD: Huỳnh Xuân Phụng

## Giới thiệu

Triển khai **web đăng ký vé sự kiện** trên AWS Learner Lab (`us-east-1`) với Application Load Balancer (ALB), EC2 Auto Scaling Group trên hai Availability Zone và RDS Multi-AZ. Nhóm thực hiện các thí nghiệm **Chaos Engineering** bằng AWS Lambda và Systems Manager (SSM), quan sát hệ thống qua CloudWatch và ghi lại giả thuyết, kết quả, bài học cho từng lần chạy.

![Kiến trúc hệ thống](https://raw.githubusercontent.com/aws-chaos-lab/basic-chaos-engineering/main/tuan-01/KIEN-TRUC.png)

## Repository và lộ trình

| Nội dung | Liên kết |
| --- | --- |
| Repo chính | [basic-chaos-engineering](https://github.com/aws-chaos-lab/basic-chaos-engineering) |
| Tuần 1: Kiến trúc, mạng, quyền và tagging | [KE-HOACH.md](https://github.com/aws-chaos-lab/basic-chaos-engineering/blob/main/tuan-01/KE-HOACH.md) |
| Tuần 2: ALB, ASG hai AZ, RDS Multi-AZ, SSM | [KE-HOACH.md](https://github.com/aws-chaos-lab/basic-chaos-engineering/blob/main/tuan-02/KE-HOACH.md) |
| Tuần 3: Dashboard, đường cơ sở, năm kịch bản | [KE-HOACH.md](https://github.com/aws-chaos-lab/basic-chaos-engineering/blob/main/tuan-03/KE-HOACH.md) |
| Tuần 4: Kết quả thực đo, báo cáo, chi phí, dọn tài nguyên | [KE-HOACH.md](https://github.com/aws-chaos-lab/basic-chaos-engineering/blob/main/tuan-04/KE-HOACH.md) |
| Worklog | [WORKLOG.md](https://github.com/aws-chaos-lab/basic-chaos-engineering/blob/main/WORKLOG.md) |

## Công nghệ

- AWS: ALB, EC2 Auto Scaling, RDS Multi-AZ, Lambda, Systems Manager, CloudWatch, CloudFormation
- Ứng dụng web: Python, Flask
