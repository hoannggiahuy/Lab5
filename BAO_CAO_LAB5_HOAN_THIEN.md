# BÁO CÁO HOÀN THIỆN LAB 5 V4

## 1. Mục tiêu Lab 5
Lab 5 tập trung vào việc biến model AI đã có thành một **AI inference service** có thể chạy local, đóng gói bằng Docker, quan sát log, kiểm thử API và upload ảnh. Lab này không tập trung train lại model mà tập trung vào triển khai.

Các mục tiêu đã hoàn thiện:

- Chạy FastAPI service ở local.
- Có endpoint telemetry JSON: `/detect-anomaly`, `/forecast`, `/predict-risk`.
- Có endpoint vision: `/vision/model-info`, `/classify-image`, `/classify-image-annotated`.
- Có giao diện web `/classify-image-demo` để upload ảnh.
- Có Dockerfile và docker-compose.yml.
- Có thư mục model ONNX và labels.
- Có sample request, sample image, script test và log kết quả.

## 2. Đường đi của model trong thực tế

```text
Dữ liệu huấn luyện
-> train model trong PyTorch / TensorFlow / scikit-learn
-> lưu model ở định dạng gốc
-> kiểm thử inference local
-> chuyển sang ONNX / TFLite / quantized model nếu cần
-> đóng gói API service
-> build Docker image
-> chạy container
-> ghi log, giám sát, cập nhật version
```

Ý nghĩa:

- Model gốc thường đến từ PyTorch, TensorFlow/Keras hoặc scikit-learn.
- ONNX/TFLite thường xuất hiện ở giai đoạn triển khai, không phải điểm bắt đầu của toàn bộ quá trình học máy.
- Docker giúp đóng gói runtime, thư viện, source code, model path và lệnh chạy service.

## 3. Model dùng trong project

### 3.1. Sensor inference

Project có 3 luồng sensor:

| Endpoint | Model/logic | Ý nghĩa |
|---|---|---|
| `/detect-anomaly` | `zscore_fallback_v1` | Phát hiện bất thường bằng z-score demo |
| `/forecast` | `moving_average_baseline_v1` | Dự báo giá trị bằng moving average |
| `/predict-risk` | decision rule | Chuyển giá trị dự báo thành risk level |

### 3.2. Vision inference

Project có model ảnh ONNX tại:

```text
models/vision/squeezenet1.1-7.onnx
models/vision/imagenet_classes.txt
```

Endpoint ảnh sử dụng ONNX Runtime CPU để phân loại ảnh, trả về top-k class, confidence và inference time.

Lưu ý: Trong gói hoàn thiện này đã có sẵn file ONNX chạy được để test toàn bộ pipeline. Nếu muốn thay bằng SqueezeNet pretrained chính thức từ ONNX Model Zoo, chạy:

```bash
rm models/vision/squeezenet1.1-7.onnx
python scripts/download_vision_model.py
```

## 4. Bảng so sánh chạy local và Docker

| Tiêu chí | Chạy local bằng Python | Chạy bằng Docker |
|---|---|---|
| Môi trường | Phụ thuộc Python và package trên máy | Được mô tả trong Docker image |
| Cài thư viện | Cài trực tiếp bằng `pip install -r requirements.txt` | Cài trong quá trình `docker build` |
| Đường dẫn model | `models/vision/...` trên máy local | `/app/models/vision/...` trong container hoặc volume mount |
| Truy cập API | `http://127.0.0.1:8000` | Cần map port `8000:8000` |
| Ghi log | Ghi vào `outputs/` local | Cần mount `./outputs:/app/outputs` để giữ log |
| Debug | Dễ xem lỗi trực tiếp trong terminal | Cần xem Docker logs/container logs |
| Chia sẻ cho máy khác | Dễ lỗi do khác version Python/package | Dễ chạy lại nếu image và volume đúng |
| Gần triển khai doanh nghiệp | Thấp hơn | Cao hơn, nhất là Docker Engine/Compose |

## 5. Kết quả test API local

Đã chạy smoke test:

```text
GET /health 200 PASS
GET /model-info 200 PASS
POST /detect-anomaly 200 PASS
POST /forecast 200 PASS
GET /vision/model-info 200 PASS
GET /classify-image-demo 200 PASS
LOCAL_PIPELINE_TEST_PASS
```

Đã test thêm upload ảnh:

```text
POST /classify-image 200 PASS
POST /classify-image-annotated 200 PASS
```

File kết quả:

```text
RUN_TEST_LOG_completed.txt
outputs/service_log.csv
outputs/vision_inference_log.csv
outputs/annotated_result.png
```

## 6. Lệnh chạy project

### 6.1. Chạy local

```bash
cd lab5_aiot_completed
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/download_vision_model.py
uvicorn app.main:app --reload
```

Mở trình duyệt:

```text
http://127.0.0.1:8000/health
http://127.0.0.1:8000/docs
http://127.0.0.1:8000/classify-image-demo
```

### 6.2. Chạy test nhanh

```bash
python scripts/smoke_test_local.py
pytest -q tests/test_api_local.py
```

### 6.3. Build Docker image

```bash
docker build -t lab5-aiot-inference:v4 .
```

### 6.4. Chạy Docker bằng terminal

Linux/WSL/macOS:

```bash
docker run --rm --name lab5-aiot-api -p 8000:8000 \
  -v $(pwd)/outputs:/app/outputs \
  -v $(pwd)/models/vision:/app/models/vision \
  lab5-aiot-inference:v4
```

Windows PowerShell:

```powershell
docker run --rm --name lab5-aiot-api -p 8000:8000 `
  -v ${PWD}/outputs:/app/outputs `
  -v ${PWD}/models/vision:/app/models/vision `
  lab5-aiot-inference:v4
```

### 6.5. Chạy Docker Compose

```bash
docker compose up --build
```

Dừng service:

```bash
docker compose down
```

## 7. Trả lời câu hỏi phân tích sau lab

### 12. Vì sao cần chạy local trước khi Docker hóa?
Vì chạy local giúp kiểm tra code, thư viện, model path và API trước. Nếu local còn lỗi mà đưa vào Docker ngay thì phải debug thêm nhiều lớp như Dockerfile, COPY, port, volume và permission.

### 13. Train model khác inference model ở điểm nào?
Train là quá trình model học từ dữ liệu và cập nhật trọng số. Inference là quá trình dùng model đã huấn luyện để nhận input mới và trả output dự đoán.

### 14. Model PyTorch/TensorFlow/scikit-learn thường được lưu bằng định dạng nào?
PyTorch thường dùng `.pt`, `.pth`, `state_dict`; TensorFlow/Keras dùng `.keras`, SavedModel, `.h5`; scikit-learn dùng `.joblib`, `.pkl`.

### 15. ONNX giải quyết vấn đề gì trong triển khai?
ONNX giúp biểu diễn model ở định dạng mở, giảm phụ thuộc vào framework train ban đầu và có thể chạy inference bằng ONNX Runtime trong service độc lập.

### 16. TFLite hoặc quantized model phù hợp trong tình huống nào?
TFLite phù hợp mobile/edge device. Quantized model phù hợp khi cần model nhỏ hơn, nhẹ hơn, latency thấp hơn trên CPU hoặc thiết bị biên.

### 17. Vì sao API nên trả top-k class thay vì chỉ top-1?
Vì top-1 có thể sai hoặc confidence thấp. Top-k giúp người dùng xem nhiều khả năng dự đoán, so sánh confidence và ra quyết định cẩn thận hơn.

### 18. Confidence thấp gợi ý điều gì khi đọc kết quả model ảnh?
Confidence thấp cho thấy model không chắc chắn. Không nên dùng kết quả đó để tự động điều khiển thiết bị hoặc ra quyết định quan trọng nếu chưa có kiểm tra bổ sung.

### 19. Docker image khác container ở điểm nào?
Image là gói đóng sẵn gồm code, thư viện, runtime và lệnh chạy. Container là instance đang chạy được tạo ra từ image.

### 20. Vì sao cần port mapping `8000:8000`?
FastAPI chạy trong container ở port 8000. Cần map port để máy host truy cập được service qua `http://127.0.0.1:8000`.

### 21. Vì sao cần volume khi ghi log?
Nếu không mount volume, log sinh trong container có thể mất khi container bị xóa. Volume giúp lưu log ra thư mục host như `outputs/`.

### 22. Docker Desktop khác Docker Engine trên Ubuntu server ở điểm nào?
Docker Desktop có GUI, phù hợp học tập và development trên laptop Windows/macOS. Docker Engine trên Ubuntu server chạy trực tiếp trên Linux, chủ yếu dùng CLI/script/CI-CD và gần môi trường doanh nghiệp hơn.

### 23. Nếu container chạy nhưng trình duyệt không mở API được, cần kiểm tra những gì?
Cần kiểm tra container có Running không, port mapping có đúng không, port 8000 có bị chiếm không, logs Uvicorn có lỗi không, firewall/security group có chặn không và endpoint có đúng URL không.

### 24. Trong doanh nghiệp, vì sao cần image tag, model version và health check?
Image tag giúp quản lý phiên bản service và rollback khi lỗi. Model version giúp biết request đang dùng model nào. Health check giúp kiểm tra service còn sống và model có load thành công không.

## 8. Checklist sản phẩm nộp

- [x] Source code project.
- [x] Dockerfile.
- [x] docker-compose.yml.
- [x] requirements.txt.
- [x] README.md.
- [x] RUN_GUIDE.md.
- [x] Model ONNX và labels trong `models/vision/`.
- [x] Sample request JSON.
- [x] Sample image.
- [x] Test script.
- [x] Log test local.
- [x] File log trong `outputs/`.
- [x] Bảng so sánh local và Docker.
- [x] Trả lời câu hỏi phân tích sau lab.

## 9. Ghi chú sửa lỗi trong project

Đã sửa lỗi trong giao diện `/classify-image-demo`:

- Sửa thẻ HTML `<meta charset="UTF-8">`.
- Sửa lỗi JavaScript `formDa/formData` khiến upload ảnh bằng giao diện không gọi được API.
- Bổ sung `tests/conftest.py` để pytest import được module `app` khi chạy từ thư mục project.
