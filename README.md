# 🐳 LAB 5: Dockerized Multi-Model AI Inference Service cho AIoT

## 1. Giới thiệu & Mục tiêu Bài Lab

Lab 5 tập trung vào giai đoạn **Triển khai (Deployment)** trong vòng đời phát triển AI cho hệ thống AIoT. Mục tiêu chính không phải là huấn luyện lại mô hình, mà là đóng gói các mô hình đã có thành một dịch vụ (service) hoàn chỉnh, cung cấp API xử lý dữ liệu telemetry (JSON) và hình ảnh (Upload). Dịch vụ sau đó được ảo hóa bằng Docker để đảm bảo tính ổn định và tính di động trên mọi môi trường.

**Sau khi hoàn thành Lab này, hệ thống đạt được các năng lực:**
* Chạy AI inference service thông qua FastAPI.
* Giám sát trạng thái qua endpoint `/health`.
* Xử lý dữ liệu chuỗi thời gian qua các API: `/detect-anomaly`, `/forecast`, `/predict-risk`.
* Phân loại ảnh qua giao diện web `/classify-image-demo` với mô hình SqueezeNet ONNX ImageNet-1K.
* Ghi nhận và lưu trữ tự động nhật ký suy luận (inference logs) vào thư mục `outputs/`.
* Build thành công Docker image `lab5-aiot-inference:v4` và điều phối bằng Docker Compose.

---

## 2. Liên kết Kiến trúc với Lab 3 và Lab 4

Lab 5 đóng vai trò là lớp vỏ triển khai cho các giải thuật đã nghiên cứu ở Lab 3 và Lab 4:

* **Lab 3 (Anomaly Detection):** Được tích hợp thành endpoint `/detect-anomaly` với đầu ra là mức độ nghiêm trọng và quyết định xử lý.
* **Lab 4 (Forecasting):** Được tích hợp thành endpoint `/forecast` và `/predict-risk` để dự báo giá trị tương lai và cảnh báo rủi ro.
* **Lab 5 (Deployment):** Sử dụng Docker để đóng gói runtime, thư viện, port, volume và log. Docker không làm mô hình thông minh hơn, nhưng giúp dịch vụ dễ chia sẻ, kiểm thử và vận hành bền bỉ hơn.

---

## 3. Ngăn xếp Công nghệ (Tech Stack)

* **Ngôn ngữ & Framework:** Python, FastAPI, Uvicorn
* **AI & Xử lý số liệu:** ONNX Runtime, NumPy, Pillow
* **Hạ tầng triển khai:** Docker, Docker Compose

---

## 4. Cấu trúc Dự án (Directory Tree)

```text
lab5_dockerized_ai_inference/
├── app/                  # Mã nguồn chính của FastAPI service
├── docs/                 # Tài liệu hướng dẫn và giải thích
├── models/vision/        # Mô hình ONNX và file nhãn ImageNet
├── optional_examples/    # Kịch bản chuyển đổi model sang ONNX/TFLite
├── outputs/              # File nhật ký sinh ra khi inference
├── sample_images/        # Ảnh mẫu để kiểm thử upload
├── sample_requests/      # Các file JSON mẫu để test API
├── scripts/              # Kịch bản tự động tải model và smoke test
├── tests/                # Bộ test API nội bộ (local)
├── Dockerfile            # Kịch bản cấu trúc build Docker image
├── docker-compose.yml    # Cấu hình khởi chạy cụm dịch vụ
└── requirements.txt      # Thư viện phụ thuộc
5. Danh sách API EndpointsEndpointPhương thứcChức năng nghiệp vụ/healthGETKiểm tra trạng thái "sống" của service./model-infoGETXem siêu dữ liệu của service và model đang nạp./detect-anomalyPOSTPhát hiện bất thường từ chuỗi dữ liệu telemetry./forecastPOSTDự báo giá trị đo lường trong tương lai./predict-riskPOSTÁnh xạ giá trị dự báo thành các mức độ rủi ro./vision/model-infoGETXem thông tin mô hình xử lý ảnh SqueezeNet./classify-imagePOSTTải ảnh lên và nhận về JSON chứa Top-K phân lớp./classify-image-annotatedPOSTTrả về ảnh PNG đã được vẽ nhãn dự đoán trực tiếp./classify-image-demoGETGiao diện Web HTML để upload ảnh và xem kết quả.6. Hướng dẫn Chạy trên Local (Môi trường phát triển)Bước 1: Khởi tạo môi trường ảo và cài đặt thư việnPowerShellpython -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Bước 2: Tải mô hình thị giác và kiểm tra luồng (Smoke Test)PowerShell# Tải SqueezeNet ONNX vào thư mục models/vision/
python scripts/download_vision_model.py

# Chạy test toàn bộ luồng pipeline cục bộ
python scripts/smoke_test_local.py
(Yêu cầu kết quả in ra màn hình: LOCAL_PIPELINE_TEST_PASS)Bước 3: Khởi động FastAPIPowerShelluvicorn app.main:app --reload
Các đường dẫn truy cập trên trình duyệt:Trạng thái: http://127.0.0.1:8000/healthTài liệu API: http://127.0.0.1:8000/docsGiao diện Demo: http://127.0.0.1:8000/classify-image-demo7. Đóng gói và Triển khai với DockerLựa chọn 1: Sử dụng Docker CLIBuild Image:PowerShelldocker build -t lab5-aiot-inference:v4 .
Khởi chạy Container với ánh xạ Port và Volumes:PowerShelldocker run --rm --name lab5-aiot-api -p 8000:8000 `
  -v ${PWD}/outputs:/app/outputs `
  -v ${PWD}/models/vision:/app/models/vision `
  lab5-aiot-inference:v4
Lựa chọn 2: Sử dụng Docker Compose (Khuyên dùng)Quản lý toàn bộ hạ tầng chỉ với các lệnh đơn giản:PowerShell# Khởi tạo và chạy service
docker compose up --build

# Xem log thời gian thực
docker compose logs -f

# Dừng service
docker compose down
8. So sánh Môi trường: Local vs DockerTiêu chíChạy LocalChạy DockerMôi trườngPhụ thuộc vào phiên bản Python .venv trên máyĐồng nhất tuyệt đối qua Docker ImageCài đặt thư việnGọi lệnh pip install thủ côngTự động hóa hoàn toàn trong docker buildBản ghi logLưu trực tiếp vào thư mục outputs/Ràng buộc an toàn qua mapping volume outputs:/app/outputsKhả năng chia sẻDễ phát sinh lỗi xung đột phiên bảnHoạt động trơn tru theo tiêu chí "Build once, run anywhere"Mức độ khả thiPhát triển (Development)Sẵn sàng vận hành (Production-ready)
10. Tổng kết
Lab 5 hoàn thiện chu trình phát triển bằng cách đưa các mô hình AI từ môi trường thử nghiệm (notebooks) sang một Inference Service đạt chuẩn công nghiệp. Sự kết hợp giữa FastAPI (quản lý giao tiếp) và Docker (đảm bảo môi trường thực thi cô lập) giúp dịch vụ đủ độ tin cậy để sẵn sàng tích hợp vào bất kỳ hệ thống AIoT diện rộng nào.
