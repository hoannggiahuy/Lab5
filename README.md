LAB 5: DOCKERIZED MULTI-MODEL AI INFERENCE SERVICE CHO AIoTI. TỔNG QUAN HỆ THỐNG & MỤC TIÊU (OVERVIEW & OBJECTIVES)
Lab 5 tập trung vào giai đoạn Triển khai (Deployment) trong vòng đời phát triển phần mềm AI. Thay vì huấn luyện lại mô hình, dự án xây dựng một AI Inference Service sử dụng FastAPI để xử lý luồng dữ liệu telemetry (JSON) và phân tích hình ảnh (Upload). Dịch vụ sau đó được đóng gói hoàn chỉnh bằng Docker để đảm bảo tính cô lập và khả năng vận hành ổn định trên mọi môi trường.1. Mục tiêu cốt lõi của Lab 5Khởi chạy API Service: Vận hành dịch vụ dự đoán AI đa mô hình bằng FastAPI.Xử lý Đa luồng Dữ liệu: Tiếp nhận và xử lý cả chuỗi dữ liệu telemetry (/detect-anomaly, /forecast) lẫn dữ liệu thị giác máy tính (/classify-image-demo).Tích hợp Computer Vision: Phân loại hình ảnh sử dụng mô hình SqueezeNet ONNX ImageNet-1K, trích xuất top-k class, độ tin cậy (confidence) và thời gian suy luận.Đóng gói & Ảo hóa: Build Docker image (lab5-aiot-inference:v4) và quản lý luồng chạy thông qua Docker Container cùng Docker Compose.2. Định vị Lab 5 trong Hệ sinh thái Dự ánGiai đoạnTiêu điểm Kỹ thuậtTrách nhiệm ở Lab 5Lab 3Phát hiện bất thường (Anomaly Detection)Đóng gói thành API endpoint /detect-anomaly.Lab 4Dự báo chuỗi thời gian (Forecasting)Đóng gói thành API endpoint /forecast & /predict-risk.Lab 5Triển khai thực tế (Deployment)Ảo hóa runtime, thư viện, port, và volume bằng Docker để hệ thống sẵn sàng đưa vào vận hành (Production-ready).II. NGĂN XẾP CÔNG NGHỆ (TECH STACK)Ngôn ngữ & Khung làm việc (Framework): Python, FastAPI, Uvicorn.Xử lý Dữ liệu & AI: ONNX Runtime, NumPy, Pillow, SqueezeNet ONNX ImageNet-1K.Hạ tầng Ảo hóa: Docker, Docker Compose.III. CẤU TRÚC KIẾN TRÚC THƯ MỤC (DIRECTORY TREE)Mã nguồn được tổ chức theo chuẩn Microservice, phân tách rõ ràng giữa ứng dụng, mô hình, kịch bản kiểm thử và cấu hình hạ tầng:Plaintextlab5_dockerized_ai_inference/
├── app/                  # Mã nguồn chính của FastAPI service
├── docs/                 # Tài liệu giải thích và thiết kế hệ thống
├── models/
│   └── vision/           # Chứa mô hình ONNX và file nhãn ImageNet
├── optional_examples/    # Script chuyển đổi PyTorch/TensorFlow sang ONNX/TFLite
├── outputs/              # File nhật ký (log) sinh ra tự động khi inference
├── sample_images/        # Thư viện ảnh mẫu để test endpoint Computer Vision
├── sample_requests/      # Các payload JSON mẫu để test API Telemetry
├── scripts/              # Kịch bản tải mô hình và smoke test hệ thống
├── tests/                # Bộ kiểm thử API local
├── Dockerfile            # Cấu trúc lệnh build Docker image
├── docker-compose.yml    # Cấu hình orchestrate service qua Docker Compose
├── requirements.txt      # Danh mục thư viện Python phụ thuộc
└── README.md             # Tài liệu đặc tả dự án
IV. BẢNG ĐẶC TẢ API ENDPOINTSHệ thống cung cấp một dải API phục vụ cho cả kiểm tra sức khỏe hệ thống, dự báo chuỗi thời gian và phân tích thị giác máy tính:EndpointMethodChức năng nghiệp vụ/healthGETTrả về trạng thái hoạt động của dịch vụ (Health Check)./model-infoGETTruy xuất siêu dữ liệu (metadata) của service và các model đang nạp./detect-anomalyPOSTPhân tích chuỗi dữ liệu telemetry để phát hiện dị thường./forecastPOSTDự báo xu hướng giá trị telemetry trong tương lai./predict-riskPOSTÁnh xạ giá trị dự báo thành các cấp độ rủi ro vận hành./vision/model-infoGETXem thông tin chi tiết về mô hình phân loại ảnh (SqueezeNet)./classify-imagePOSTXử lý ảnh tải lên, trả về JSON chứa Top-K phân lớp và độ tin cậy./classify-image-annotatedPOSTTrả về file ảnh định dạng PNG đã được gắn nhãn dự đoán (Bounding box/Text)./classify-image-demoGETGiao diện Web UI trực quan để người dùng thử nghiệm upload ảnh.V. HƯỚNG DẪN TRIỂN KHAI VÀ KIỂM THỬ TÍCH HỢP1. Khởi chạy trên Môi trường Cục bộ (Local Environment)Bước 1: Thiết lập không gian ảo & Cài đặt phụ thuộcPowerShellpython -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Bước 2: Tải trọng số mô hình và Smoke TestPowerShell# Tải SqueezeNet ONNX
python scripts/download_vision_model.py

# Chạy kiểm thử tự động các luồng cơ bản
python scripts/smoke_test_local.py
(Hệ thống trả về LOCAL_PIPELINE_TEST_PASS nếu tất cả các luồng hoạt động ổn định).Bước 3: Khởi động máy chủ UvicornPowerShelluvicorn app.main:app --reload
Truy cập tài liệu API tự động tại: http://127.0.0.1:8000/docs2. Kiểm thử API bằng cURLKiểm thử luồng Dự báo (Forecasting):PowerShellcurl.exe -X POST "http://127.0.0.1:8000/forecast" -H "Content-Type: application/json" -d "@sample_requests/forecast_request.json"
Kiểm thử luồng Thị giác máy tính (Vision):PowerShellcurl.exe -X POST "http://127.0.0.1:8000/classify-image?top_k=5" -F "file=@sample_images/classroom_object.jpg;type=image/jpeg"
VI. ẢO HÓA VÀ TRIỂN KHAI VỚI DOCKER1. Build & Run bằng Docker CLIĐóng gói mã nguồn thành một Docker Image và chạy thành container độc lập, đồng thời mount volumes để lưu trữ log và nạp mô hình:PowerShell# Build Docker Image
docker build -t lab5-aiot-inference:v4 .

# Chạy Container với Port Mapping và Volumes
docker run --rm --name lab5-aiot-api -p 8000:8000 `
  -v ${PWD}/outputs:/app/outputs `
  -v ${PWD}/models/vision:/app/models/vision `
  lab5-aiot-inference:v4
2. Triển khai bằng Docker ComposeGiải pháp tối ưu hóa việc cấu hình hạ tầng chỉ với một lệnh duy nhất:PowerShell# Khởi động cụm dịch vụ
docker compose up --build

# Kiểm tra log hệ thống
docker compose logs -f

# Tạm dừng và tháo dỡ cụm
docker compose down
VII. ĐỐI CHIẾU MÔI TRƯỜNG VẬN HÀNH: LOCAL vs DOCKERHạng mục phân tíchChạy Local (Môi trường máy tính trần)Chạy Docker (Môi trường ảo hóa)Không gian hoạt độngPhụ thuộc vào Python .venv của máy cá nhân.Sử dụng Docker Image cô lập, đồng nhất trên mọi máy.Quản lý biến cố (Log)File ghi trực tiếp vào thư mục outputs/.Dữ liệu được ánh xạ qua Volume binding outputs:/app/outputs.Bảo trì & Gỡ lỗiDễ dàng chỉnh sửa code và hot-reload trực tiếp.Yêu cầu truy xuất Docker logs để giám sát tiến trình.Mức độ Production-readyThấp - Dễ xảy ra xung đột phiên bản chéo giữa các thiết bị.Cao - Triển khai nhất quán "Build once, run anywhere".VIII. TỔNG KẾT NĂNG LỰCLab 5 cung cấp một minh chứng rõ ràng về khả năng chuyển giao công nghệ: Một mô hình AI đơn thuần chỉ mang lại giá trị khi được bọc trong một Service chuẩn mực. Việc tích hợp FastAPI định hình rõ các giao thức giao tiếp, trong khi Docker cung cấp một lá chắn bảo vệ môi trường thực thi vững chắc, tạo tiền đề để dịch vụ có thể mở rộng (scale) một cách linh hoạt trong các dự án AIoT quy mô lớn.
