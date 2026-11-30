---
title: "Docker #02: Hướng Dẫn Đóng Gói Ứng Dụng Với Dockerfile & Tối Ưu Image"
description: "Hướng dẫn chi tiết cách viết Dockerfile để đóng gói ứng dụng thực tế: các chỉ thị cốt lõi, cơ chế Layer Caching, file .dockerignore, thực hành build & run ứng dụng Python, và kỹ thuật Multi-Stage Build chuẩn Production."
pubDate: 2026-11-30
tags:
  - docker
  - dockerfile
  - containers
  - multi-stage-build
  - devops
  - cloud-engineer
draft: false
---

# Docker #02: Hướng Dẫn Đóng Gói Ứng Dụng Với Dockerfile & Tối Ưu Image

Ở [Bài #01](/james-blog/blog/containers-k8s/docker/docker-01-gioi-thieu-ve-docker-container-va-kien-truc), chúng ta đã chạy thử Container từ image `nginx:alpine` có sẵn trên Docker Hub. Trong thực tế công việc, nhiệm vụ hàng ngày của lập trình viên và DevOps Engineer là **tự đóng gói mã nguồn ứng dụng của mình** thành Docker Image để chạy ổn định trên mọi môi trường hoặc đẩy lên ECS/Kubernetes.

Trong **Bài #02** này, chúng ta sẽ đi từ cú pháp `Dockerfile`, cơ chế **Layer Caching**, thực hành đóng gói một ứng dụng web hoàn chỉnh, đến các kỹ thuật tối ưu dung lượng và bảo mật chuẩn Production.

---

## 1. Giải phẫu `Dockerfile` & Các chỉ thị cốt lõi

**`Dockerfile`** là một tệp văn bản không có phần mở rộng, chứa danh sách các chỉ thị (instructions) được thực thi tuần tự từ trên xuống dưới để tạo ra Docker Image.

### 1.1. Các chỉ thị quan trọng nhất

| Chỉ thị | Chức năng | Ví dụ |
| :--- | :--- | :--- |
| `FROM` | Chỉ định **Base Image** nền tảng (bắt buộc là dòng lệnh thực thi đầu tiên). | `FROM python:3.12-slim` |
| `WORKDIR` | Thiết lập thư mục làm việc bên trong Container (tự tạo nếu chưa có). | `WORKDIR /app` |
| `COPY` | Sao chép tệp/thư mục từ máy Host vào trong Image. | `COPY requirements.txt .` |
| `RUN` | Thực thi lệnh shell **trong lúc build Image** (cài thư viện, gói OS...). | `RUN pip install -r requirements.txt` |
| `ENV` | Khai báo biến môi trường tồn tại cả khi build lẫn khi Container chạy. | `ENV APP_ENV=production` |
| `ARG` | Khai báo biến chỉ có hiệu lực **trong lúc build** (`docker build --build-arg`). | `ARG APP_VERSION=1.0` |
| `EXPOSE` | Tài liệu hóa cổng mạng mà ứng dụng bên trong sẽ lắng nghe (không tự mở cổng ra ngoài). | `EXPOSE 8000` |
| `USER` | Chuyển sang user không phải `root` để tăng bảo mật khi chạy Container. | `USER appuser` |
| `CMD` | Lệnh mặc định chạy **khi Container khởi động** (có thể bị ghi đè qua `docker run`). | `CMD ["python", "app.py"]` |

### 1.2. Hai cặp chỉ thị dễ nhầm lẫn

1. **`COPY` vs. `ADD`:**
   - `COPY` chỉ làm một việc đơn giản và minh bạch: copy file/folder từ máy cục bộ vào Image.
   - `ADD` làm được thêm việc tự giải nén file `.tar` và tải URL từ xa. **Khuyến nghị:** Luôn dùng `COPY` trừ khi bạn thực sự cần tính năng tự giải nén file nén cục bộ.
2. **`CMD` vs. `ENTRYPOINT`:**
   - `CMD` cung cấp lệnh mặc định (hoặc tham số mặc định) và dễ dàng bị ghi đè khi bạn truyền lệnh mới ở cuối `docker run`.
   - `ENTRYPOINT` cố định chương trình chính sẽ chạy; tham số truyền vào `docker run` sẽ được nối thêm vào sau `ENTRYPOINT`.
   - **Lưu ý:** Luôn viết `CMD` và `ENTRYPOINT` theo dạng **Exec form** (`["python", "app.py"]`) thay vì Shell form (`python app.py`) để tiến trình ứng dụng nhận đúng tín hiệu dừng `SIGTERM` khi chạy `docker stop`.

---

## 2. Cơ chế Image Layers & Layer Caching

Mỗi chỉ thị trong `Dockerfile` (`FROM`, `COPY`, `RUN`...) sẽ tạo ra một **Layer** (tầng) chỉ đọc (Read-Only) xếp chồng lên nhau:

```mermaid
flowchart TB
    L4["Container Writable Layer (Read/Write)<br/>Sinh ra khi chạy docker run"]
    L3["Layer 3: COPY . .<br/>(Mã nguồn ứng dụng — hay thay đổi)"]
    L2["Layer 2: RUN pip install -r requirements.txt<br/>(Thư viện — ít thay đổi)"]
    L1["Layer 1: FROM python:3.12-slim<br/>(Base Image)"]

    L1 --> L2 --> L3 --> L4
```

**Tại sao thứ tự dòng lệnh lại quyết định tốc độ build?**
Khi bạn chạy `docker build` lại lần thứ hai, Docker kiểm tra từng Layer từ trên xuống dưới. Nếu nội dung của một Layer không đổi, Docker dùng lại **Build Cache** ngay lập tức. Nhưng **ngay khi một Layer bị thay đổi** (ví dụ bạn sửa 1 dòng code), toàn bộ các Layer nằm **bên dưới nó** đều bị hủy cache và phải build lại từ đầu.

> [!TIP]
> **Quy tắc vàng tối ưu Cache:** Luôn copy tệp khai báo thư viện (`requirements.txt`, `package.json`, `go.mod`) và chạy lệnh cài đặt **trước**, rồi mới `COPY . .` toàn bộ mã nguồn ở phía sau. Nhờ vậy, khi bạn sửa code, Docker không phải tải lại hàng trăm MB thư viện!

---

## 3. Thực hành: Đóng gói ứng dụng Web Python hoàn chỉnh

Hãy cùng tạo một dự án nhỏ gồm 4 tệp để thực hành quy trình đóng gói chuẩn từ đầu đến cuối.

### Bước 1: Chuẩn bị mã nguồn

Tạo thư mục làm việc:

```bash
mkdir docker-python-demo && cd docker-python-demo
```

**1. Tạo `requirements.txt`:**

```text
flask==3.1.0
gunicorn==23.0.0
```

**2. Tạo `app.py`:**

```python
import os
import socket
from flask import Flask, jsonify

app = Flask(__name__)


@app.route("/")
def home():
    return jsonify({
        "message": "Xin chao tu Docker Container!",
        "hostname": socket.gethostname(),
        "env": os.getenv("APP_ENV", "development"),
    })


@app.route("/health")
def health():
    return jsonify({"status": "healthy"}), 200


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)
```

### Bước 2: Tạo tệp `.dockerignore`

Tương tự `.gitignore`, tệp `.dockerignore` ngăn Docker gửi các tệp rác, thư mục `.git`, biến môi trường bí mật (`.env`) hoặc `venv` vào Build Context, giúp build nhanh hơn và tránh lộ secret:

```text
.git
.gitignore
__pycache__/
*.pyc
.venv/
.env
README.md
```

### Bước 3: Viết `Dockerfile`

Tạo tệp `Dockerfile` áp dụng đúng nguyên tắc Layer Caching và Non-Root User:

```dockerfile
# 1. Chọn Base Image gọn nhẹ
FROM python:3.12-slim

# 2. Thiết lập biến môi trường giúp Python in log trực tiếp ra stdout
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_ENV=production

# 3. Thiết lập thư mục làm việc
WORKDIR /app

# 4. Copy và cài đặt dependencies trước để tận dụng Layer Cache
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 5. Tạo user không có quyền root để tăng bảo mật
RUN useradd -m appuser

# 6. Copy toàn bộ mã nguồn vào sau cùng
COPY --chown=appuser:appuser . .

USER appuser

# 7. Khai báo cổng ứng dụng lắng nghe
EXPOSE 8000

# 8. Khởi chạy bằng Gunicorn (Production WSGI server)
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

### Bước 4: Build Image & Chạy Container kiểm thử

```bash
# Build image với tên my-flask-app và tag 1.0
docker build -t my-flask-app:1.0 .

# Kiểm tra kích thước Image vừa build
docker images my-flask-app

# Chạy Container ở chế độ nền và ánh xạ cổng 8000
docker run -d --name flask-demo -p 8000:8000 my-flask-app:1.0

# Kiểm tra kết quả phản hồi
curl http://localhost:8000/
curl http://localhost:8000/health
```

Nếu nhận được JSON `{"message": "Xin chao tu Docker Container!", ...}` và `{"status": "healthy"}`, bạn đã đóng gói thành công!

Dọn dẹp Container thử nghiệm khi xong:

```bash
docker rm -f flask-demo
```

---

## 4. Tối ưu Image chuẩn Production với Multi-Stage Build

Với các ngôn ngữ cần biên dịch (như **Go, Rust, Java, TypeScript/React**), nếu bạn build code và chạy ứng dụng chung trong một Base Image chứa đầy đủ compiler/SDK, kích thước Image có thể phình to tới **800MB – 1.2GB**.

**Multi-Stage Build** giải quyết triệt để vấn đề này bằng cách chia `Dockerfile` làm nhiều giai đoạn (`AS builder` và stage chạy cuối cùng), chỉ giữ lại tệp thực thi hoặc artifact cần thiết:

```dockerfile
# --- Stage 1: Build (Chứa đầy đủ công cụ biên dịch) ---
FROM node:22-alpine AS builder
WORKDIR /build

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# --- Stage 2: Runtime (Chỉ chứa Nginx cực nhẹ ~45MB) ---
FROM nginx:alpine
COPY --from=builder /build/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Nhờ kỹ thuật này:
- Image cuối cùng giảm dung lượng **từ ~1GB xuống chỉ còn ~45MB** (kéo Image về server hoặc ECS/Kubernetes nhanh hơn gấp nhiều lần).
- Không mang theo mã nguồn gốc, `node_modules` dev hay trình biên dịch lên môi trường Production → giảm tối đa bề mặt tấn công bảo mật (Attack Surface).

---

## 5. Đẩy Image lên Registry (Docker Hub / Amazon ECR)

Sau khi build và kiểm thử cục bộ, bước cuối cùng để đưa Image lên server hoặc Cloud là gắn tag và `push` lên Container Registry:

```bash
# 1. Đăng nhập Docker Hub
docker login

# 2. Gắn tag theo chuẩn <username>/<repo>:<tag>
docker tag my-flask-app:1.0 <your-dockerhub-username>/my-flask-app:1.0

# 3. Đẩy Image lên Registry
docker push <your-dockerhub-username>/my-flask-app:1.0
```

*(Nếu triển khai trên AWS, bạn sẽ đẩy Image này lên **Amazon ECR** rồi cho **ECS Fargate** kéo về chạy — như trong bài thực hành [Lab 06: Triển khai Microservices với ECR, ECS Fargate & ALB](/james-blog/blog/cloud/aws/lab-06-trien-khai-microservices-ecr-ecs-fargate-alb)).*

---

## 6. Checklist 5 nguyên tắc viết `Dockerfile` sạch

1. **Chọn Base Image phù hợp:** Ưu tiên bản `-slim` hoặc `-alpine` thay vì bản mặc định nặng nề, và luôn **pin version rõ ràng** (`python:3.12-slim` thay vì `latest`).
2. **Luôn có `.dockerignore`:** Không để `.git`, `.env`, `node_modules` hay cache lọt vào Image.
3. **Sắp xếp đúng thứ tự Layer Cache:** Cài dependencies trước, `COPY` source code sau.
4. **Không chạy bằng `root`:** Tạo và chuyển sang user thường (`USER appuser`) ở cuối `Dockerfile`.
5. **Dùng Multi-Stage Build** cho các ứng dụng cần bước biên dịch/build để tối ưu cả dung lượng lẫn bảo mật.
