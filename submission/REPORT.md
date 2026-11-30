# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1`) |
| Tên lab và Region | `day16-cuong-tf` · `ap-southeast-1` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:b374c95efec25df9d906e93484033cfb23f72e1ec95856a0456d14b6e7295796` |

## Deploy và kiểm chứng API

Kết quả deploy từ `./aws/lab.sh deploy-tf v1`:

```text
aws_ecs_service.chatbot[0]: Creation complete after 2m11s [id=arn:aws:ecs:ap-southeast-1:<AWS_ACCOUNT_ID>:service/day16-cuong-tf/chatbot]
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.

Outputs:
ecs_cluster = "day16-cuong-tf"
log_group = "/ecs/day16-cuong-tf"
repository_url = "<AWS_ACCOUNT_ID>.dkr.ecr.ap-southeast-1.amazonaws.com/day16-cuong-tf"
task_definition = "arn:aws:ecs:ap-southeast-1:<AWS_ACCOUNT_ID>:task-definition/day16-cuong-tf:1"
Deployed v1 (sha256:b374c95efec25df9d906e93484033cfb23f72e1ec95856a0456d14b6e7295796). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả kiểm chứng API từ `./aws/lab.sh verify`:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "6f0e34aa19d14794b01e33da3882e2b4", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud (tổng quan cho cả AWS và GCP) gồm:\n\n1. **Đóng gói container:** Lưu trữ hình ảnh container trong kho lưu trữ (ECR trên AWS hoặc Artifact Registry trên GCP).\n2. **Cung cấp tài nguyên & chạy dịch vụ:** Lên lịch và chạy dịch vụ container bằng tính toán không máy chủ hoặc dịch vụ quản lý (ECS với Fargate trên AWS, hoặc Cloud Run trên GCP).\n3. **Quản lý cấu hình & bảo mật (Secrets):** Cung cấp thông tin xác thực khi container khởi động và giữ giá trị của chúng tránh xa image cũng như nhật ký ứng dụng.\n4. **Giám sát (Monitoring):** Nhận và theo dõi nhật ký hoạt động thông qua hệ thống log (CloudWatch trên AWS hoặc Cloud Logging trên GCP)."}
```

Tóm tắt đối chiếu:
- Health check (`/healthz`): `status: ok`
- `/version` & `/chat`: `version: v1`, `provider: gemini`, `model: gemini-3.5-flash-lite`
- `request_id`: `6f0e34aa19d14794b01e33da3882e2b4`

## Đối chiếu log

Log lấy từ CloudWatch log group `/ecs/day16-cuong-tf` (log stream `ecs/chatbot/32194154044242b5a19cf904663fd8e1`) bằng lệnh `./aws/lab.sh logs`:

```text
2026-11-30T08:50:14.731000+00:00 ecs/chatbot/32194154044242b5a19cf904663fd8e1 INFO:     agent_ready version=v1 provider=gemini model=gemini-3.5-flash-lite
2026-11-30T08:58:04.238000+00:00 ecs/chatbot/32194154044242b5a19cf904663fd8e1 INFO:     <CLIENT_IP>:3573 - "GET /healthz HTTP/1.1" 200 OK
2026-11-30T08:58:04.349000+00:00 ecs/chatbot/32194154044242b5a19cf904663fd8e1 INFO:     <CLIENT_IP>:50421 - "GET /version HTTP/1.1" 200 OK
2026-11-30T08:58:08.424000+00:00 ecs/chatbot/32194154044242b5a19cf904663fd8e1 INFO:     chat_ok request_id=6f0e34aa19d14794b01e33da3882e2b4 version=v1 latency_ms=3973 tool_calls=3
2026-11-30T08:58:08.425000+00:00 ecs/chatbot/32194154044242b5a19cf904663fd8e1 INFO:     <CLIENT_IP>:50422 - "POST /chat HTTP/1.1" 200 OK
```

Đối chiếu:
- `request_id=6f0e34aa19d14794b01e33da3882e2b4` trong dòng `chat_ok` trên CloudWatch khớp chính xác với `request_id` trong kết quả `DAY16_SMOKE`.
- `version=v1` (release `v1`), `latency_ms=3973`, `tool_calls=3` (agent đã gọi tool `lookup_lab_topic` tra cứu đủ 3 chủ đề `aws`, `gcp`, `secret`).

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `day16-deployer` thông qua AWS CLI profile `day16-sandbox`, được `aws/lab.sh` và Terraform sử dụng để tạo hạ tầng mạng/IAM/ECR/ECS/CloudWatch, build & push Docker image lên ECR, và lưu API key vào SSM Parameter Store.
- **Danh tính runtime:** ECS Task Execution Role `day16-cuong-tf-execution` (trusted principal `ecs-tasks.amazonaws.com` kèm điều kiện `aws:SourceAccount`). Role này chỉ có 2 inline policy với quyền tối thiểu: `PullImageAndWriteLogs` (pull image từ đúng ECR repo `day16-cuong-tf` và ghi log vào đúng log group `/ecs/day16-cuong-tf`) và `ReadChatbotKey` (`ssm:GetParameters` trên đúng ARN parameter chứa key của lab). Container không cần gắn ECS Task Role vì ứng dụng chỉ gọi HTTPS ra Google Gemini API, không gọi AWS API lúc chạy.
- **Đường request tới container:** Máy học viên (`app/smoke.py`) → Internet → Internet Gateway của VPC `10.16.0.0/16` → public subnet (`ap-southeast-1a` / `ap-southeast-1b`) → Security Group `day16-cuong-tf-chatbot` (chỉ mở inbound TCP `8080` cho đúng IPv4 `/32` `STUDENT_CIDR`) → ENI có Public IPv4 của Fargate task → container FastAPI lắng nghe trên cổng `8080`. Ở chiều ra (egress), Security Group chỉ mở TCP `443` (`0.0.0.0/0`) để container gọi HTTPS tới Google Gemini API.
- **Cách runtime nhận key (secret):** `LLM_API_KEY` được lưu cục bộ trong `.env` (không đóng gói vào Docker image và không ghi vào log ứng dụng). Khi deploy, `aws/lab.sh` đọc key qua `app/read_key.py` và lưu vào **AWS SSM Parameter Store** dạng `SecureString` tại `/day16/terraform/day16-cuong-tf/<lineage>/llm-api-key/gemini`. Khi task khởi động, ECS dùng Task Execution Role giải mã và inject giá trị vào biến môi trường `LLM_API_KEY` của container thông qua trường `secrets` trong Task Definition.

## Dọn tài nguyên

- **Lệnh đã dùng:** `./aws/lab.sh destroy-tf` (nhánh AWS Terraform, Region `ap-southeast-1`, `LAB_NAME=day16-cuong-tf`).
- **Bằng chứng hoàn tất:**

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-cuong-tf
```

Toàn bộ 18 tài nguyên Terraform (ECS service, task definition, ECS cluster, ECR repository, CloudWatch log group, IAM execution role + policies, VPC, subnets, IGW, route tables, security group + rules) cùng SSM Parameter Store chứa API key của lab đã được thu hồi hoàn toàn.

## Phần tự chọn hoặc lỗi còn gặp

- **Phần L4 tự chọn:** Không thực hiện (`v1 → v2 → v1`), tập trung hoàn thành đầy đủ phần Core.
- **Vấn đề môi trường đã xử lý trong quá trình chạy:**
  1. Chạy script Bash trên Windows UCRT64: chuyển line ending các file `.sh` sang `LF` và dùng lớp wrapper tạm thời (gitignored) trong `.states/winbin` để loại bỏ `\r` và chuyển đổi đường dẫn MSYS2 cho `aws.exe`, `terraform.exe`, `jq.exe` và `python3`.
  2. Mạng dual-WAN khiến IP outbound HTTP cổng `8080` khác với IP HTTPS từ `checkip.amazonaws.com`: kiểm tra bằng `portquiz.net:8080` để xác định đúng IPv4 outbound cổng `8080`, cập nhật `STUDENT_CIDR` rồi chạy lại `./aws/lab.sh deploy-tf v1` và `./aws/lab.sh verify` thành công.
