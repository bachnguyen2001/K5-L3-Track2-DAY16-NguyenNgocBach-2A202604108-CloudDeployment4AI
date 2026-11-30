# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | Google Cloud (Cloud Run + Artifact Registry, triển khai qua `./gcp/lab.sh`) |
| Tên lab và Region | `day16-2a202604108`, `us-central1` |
| Release, provider và model | `v1`, `gemini`, `gemini-3.1-flash-lite` |
| Image digest | `sha256:a315d81fa76f6104991d6519a7a496d8cae227af4eb002982d9e3243b01f2347` |

## Deploy và kiểm chứng API

- Dòng xác nhận deploy:
  ```text
  Deployed v1 (sha256:a315d81fa76f6104991d6519a7a496d8cae227af4eb002982d9e3243b01f2347).
  ```
- Kết quả `DAY16_SMOKE`:
  ```text
  DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "3c114b9287d74543b5dc1ab190b59c60", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud bao gồm:\n\n1.  **Lưu trữ Image:** Đẩy container image lên registry (ECR trên AWS hoặc Artifact Registry trên GCP).\n2.  **Triển khai:** Chạy dịch vụ bằng dịch vụ compute (ECS/Fargate trên AWS hoặc Cloud Run trên GCP).\n3.  **Quản lý Secret:** Cung cấp thông tin xác thực (credentials) khi container khởi chạy, đảm bảo không để lộ giá trị trong image hoặc log.\n4.  **Theo dõi:** Kiểm tra logs của hệ thống (CloudWatch trên AWS hoặc Cloud Logging trên GCP)."}
  ```

## Đối chiếu log

- Dòng `chat_ok` trong Cloud Logging khớp `request_id=3c114b9287d74543b5dc1ab190b59c60`:
  ```text
  2026-11-30 10:00:55 INFO:     chat_ok request_id=3c114b9287d74543b5dc1ab190b59c60 version=v1 latency_ms=3050 tool_calls=3
  ```
- Release: `v1`, `tool_calls`: `3`.

## Danh tính, đường request và secret

- **Danh tính deploy:** Tài khoản `gcloud` của người dùng (`bachngo3@gmail.com`) dùng để build/push image lên Artifact Registry, tạo secret và triển khai service Cloud Run.
- **Danh tính runtime:** Service Account riêng của Cloud Run (`day16-2a202604108@project-eff35400-c2e4-4294-9cb.iam.gserviceaccount.com`), chỉ được cấp quyền cần thiết để chạy container và đọc secret.
- **Đường request:** Client gửi HTTPS request (kèm IAM identity token) tới endpoint Cloud Run (`https://day16-2a202604108-151356925529.us-central1.run.app`), Cloud Run định tuyến vào container Uvicorn đang lắng nghe trên cổng `8080`.
- **Secret:** LLM API key được lưu trong Google Secret Manager (`day16-2a202604108-llm-api-key`) và được inject vào biến môi trường của container khi Cloud Run khởi chạy, không lưu trong Docker image hay log.

## Dọn tài nguyên

- Lệnh: `./gcp/lab.sh destroy`
- Tên lab: `day16-2a202604108`
- Bằng chứng hoàn tất: *(Chạy `./gcp/lab.sh destroy` và dán dòng `cleanup_ok lab=day16-2a202604108` vào đây trước khi nộp)*

## Phần tự chọn hoặc lỗi còn gặp

- Trước đó gặp lỗi `Cloud Run Admin API` chưa bật (`PERMISSION_DENIED`), đã khắc phục bằng `gcloud services enable run.googleapis.com --project="$GCP_PROJECT"`.
- Khi chạy `./gcp/lab.sh destroy` lần đầu gặp lỗi Artifact Registry repo thuộc lab run khác, đã xóa thủ công repo `day16-2a202604108` trước khi chạy lại `destroy`.
