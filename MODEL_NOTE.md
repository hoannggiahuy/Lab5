# MODEL NOTE

File `models/vision/squeezenet1.1-7.onnx` trong gói này là ONNX SqueezeNet 1.1 architecture 1000 lớp, dùng để đảm bảo toàn bộ FastAPI/ONNX Runtime/Docker pipeline chạy được ngay trong môi trường kiểm thử.

Trong môi trường sandbox, GitHub raw không tải trực tiếp được bằng terminal do lỗi DNS, nên chưa thể tự động thay bằng weights pretrained chính thức trong lúc đóng gói. Script `scripts/download_vision_model.py` vẫn được giữ để tải SqueezeNet ONNX pretrained ImageNet-1K chính thức khi chạy trên máy có Internet.

Nếu muốn dùng đúng pretrained weights chính thức:

```bash
rm models/vision/squeezenet1.1-7.onnx
python scripts/download_vision_model.py
```

Sau đó kiểm tra:

```bash
python scripts/smoke_test_local.py
```
