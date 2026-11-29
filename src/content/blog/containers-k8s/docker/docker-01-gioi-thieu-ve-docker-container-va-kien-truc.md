---
title: "Docker #01: Giới Thiệu Về Container, Kiến Trúc Docker & Cơ Chế Cô Lập OS"
description: "Bài mở đầu về Docker: hiểu rõ Container là gì, so sánh Container vs Virtual Machine, cơ chế cô lập ở mức OS (Namespaces & cgroups), các thành phần cốt lõi (Image, Dockerfile, Engine, Registry) và vòng đời Container."
pubDate: 2026-11-29
tags:
  - docker
  - containers
  - devops
  - linux
  - cloud-engineer
draft: false
---

# Docker #01: Giới Thiệu Về Container, Kiến Trúc Docker & Cơ Chế Cô Lập OS

Chắc hẳn bạn đã từng nghe câu nói kinh điển trong giới lập trình: *"Trên máy em chạy bình thường mà, sao lên server lại lỗi?"* (**"It works on my machine"**). Nguyên nhân phổ biến nhất là sự sai lệch giữa các môi trường: phiên bản thư viện khác nhau, thiếu biến môi trường, khác hệ điều hành hoặc xung đột dependency giữa nhiều ứng dụng chạy chung một máy chủ.

**Container** và **Docker** ra đời để giải quyết triệt để vấn đề này.

---

## 1. Container là gì?

**Container** là một đơn vị đóng gói phần mềm **độc lập, nhẹ, di động và có thể thực thi**. Bên trong một Container chứa đầy đủ mọi thứ mà ứng dụng cần để chạy:
- Mã nguồn ứng dụng (Application code).
- Runtime (ví dụ: Node.js, Python, JVM).
- Thư viện hệ thống, công cụ và các tệp cấu hình đi kèm.

Nhờ đóng gói trọn vẹn như vậy, ứng dụng trong Container sẽ hoạt động **nhất quán tuyệt đối** từ máy tính cá nhân của lập trình viên, sang môi trường kiểm thử (Staging) cho đến môi trường sản xuất (Production) mà không bị xung đột môi trường.

---

## 2. So sánh Virtual Machine (VM) và Container

Trước khi có Container, người ta thường dùng **Máy ảo (Virtual Machine - VM)** để cô lập ứng dụng. Vậy Container khác gì VM?

| Tiêu chí | Virtual Machine (VM) | Container |
| :--- | :--- | :--- |
| **Lớp ảo hóa** | Ảo hóa ở mức **phần cứng** thông qua Hypervisor (VMware, KVM, Hyper-V). | Ảo hóa ở mức **hệ điều hành (OS-level)**, dùng chung Kernel của máy chủ Host. |
| **Hệ điều hành** | Mỗi VM phải cài đặt một **Guest OS** hoàn chỉnh riêng biệt. | Không cần Guest OS riêng; chỉ chứa các thư viện/binary cần thiết của ứng dụng. |
| **Dung lượng** | Rất nặng (thường vài GB đến hàng chục GB). | Rất nhẹ (thường vài chục MB đến vài trăm MB). |
| **Thời gian khởi động** | Chậm (tính bằng **phút** vì phải boot cả OS). | Tức thì (tính bằng **mili-giây** hoặc **vài giây**). |
| **Hiệu năng & Mật độ** | Tốn nhiều RAM/CPU cho Guest OS; chạy được ít VM trên một server. | Hao phí tài nguyên gần như bằng 0; có thể chạy hàng trăm Container trên một server. |
| **Mức độ cô lập** | Cô lập hoàn toàn ở cấp độ phần cứng/Kernel (bảo mật rất cao). | Cô lập tiến trình ở mức OS (chia sẻ chung Host Kernel). |

---

## 3. Cơ chế cô lập ở mức OS (OS-Level Isolation)

Tại sao Container nhẹ hơn VM nhưng các ứng dụng bên trong vẫn không nhìn thấy hay tranh giành tài nguyên của nhau? Bí mật nằm ở hai tính năng cốt lõi của **Linux Kernel**:

1. **Linux Namespaces (Cô lập tầm nhìn — Isolation):**
   Namespaces chia nhỏ tài nguyên hệ thống để mỗi Container có cảm giác mình đang chạy trên một máy chủ riêng biệt:
   - `PID namespace`: Container chỉ thấy các tiến trình (process) của chính nó (tiến trình chính bên trong thường mang `PID 1`).
   - `NET namespace`: Mỗi Container có card mạng ảo, địa chỉ IP và bảng định tuyến riêng.
   - `MNT namespace`: Có hệ thống tệp tin (filesystem) độc lập.
   - `UTS` & `IPC`: Có hostname và vùng giao tiếp liên tiến trình riêng.

2. **Control Groups — `cgroups` (Giới hạn tài nguyên — Resource Limiting):**
   Nếu Namespaces quy định *"Container được nhìn thấy gì"*, thì `cgroups` quy định *"Container được phép tiêu thụ bao nhiêu"*. Nhờ `cgroups`, bạn có thể giới hạn một Container chỉ được dùng tối đa `512MB RAM` hoặc `0.5 CPU`, tránh tình trạng một dịch vụ bị rò rỉ bộ nhớ làm treo cả máy chủ Host.

> [!NOTE]
> Container thực chất **không phải là một máy ảo thu nhỏ**, mà là một (hoặc một nhóm) **tiến trình Linux thông thường** được bọc lại bằng `Namespaces` và `cgroups`.

---

## 4. Docker là gì & Lợi ích cốt lõi

**Docker** là một nền tảng mã nguồn mở giúp **đóng gói, phân phối và vận hành** ứng dụng dưới dạng Container một cách đơn giản và chuẩn hóa.

**Những lợi ích lớn nhất khi sử dụng Docker:**
- **Tính nhất quán (Consistency):** Đóng gói 1 lần, chạy giống hệt nhau ở mọi nơi (*Build once, run anywhere*).
- **Tốc độ triển khai nhanh:** Khởi tạo hoặc nhân bản (scale) thêm bản sao ứng dụng chỉ trong vài giây.
- **Tối ưu chi phí hạ tầng:** Tận dụng tối đa CPU/RAM của máy chủ vật lý hoặc EC2 vì không phải gánh nhiều Guest OS.
- **Tách biệt rõ ràng giữa Dev & Ops:** Lập trình viên chịu trách nhiệm đóng gói ứng dụng vào Image (`Dockerfile`), đội ngũ vận hành chỉ cần kéo Image đó về chạy.

---

## 5. Kiến trúc Docker & Các khái niệm cốt lõi

```mermaid
flowchart LR
    DF["Dockerfile<br/>(Công thức đóng gói)"] -->|"docker build"| IMG["Docker Image<br/>(Bản mẫu Read-Only)"]
    IMG <-->|"docker push / pull"| REG["Docker Hub / Registry<br/>(Kho lưu trữ Image)"]
    IMG -->|"docker run"| CNT["Docker Container<br/>(Phiên bản đang chạy)"]
    
    subgraph Engine["Docker Engine"]
        CLI["Docker CLI"] -->|"REST API"| DAEMON["Docker Daemon (dockerd)"]
    end
```

### 5.1. Nhóm thành phần bắt buộc nắm vững
- **Dockerfile:** Một tệp văn bản chứa các chỉ thị tuần tự (`FROM`, `COPY`, `RUN`, `CMD`...) hướng dẫn Docker cách đóng gói ứng dụng thành Image.
- **Docker Image:** Một bản mẫu chỉ đọc (Read-Only template) được tạo ra từ Dockerfile, chứa mã nguồn và toàn bộ môi trường chạy. Một Image có thể dùng để khởi tạo ra hàng trăm Container giống hệt nhau.
- **Docker Container:** Thực thể đang chạy (running instance) được tạo ra từ một Image, có thêm một lớp ghi (Writable Layer) mỏng ở trên cùng.
- **Docker Engine:** Phần mềm cốt lõi cài trên máy chủ, gồm **Docker CLI** (giao diện dòng lệnh bạn gõ), **REST API** và **Docker Daemon (`dockerd`)** chạy ngầm để quản lý Image, Container, Network và Volume.
- **Docker Hub / Container Registry:** Kho lưu trữ và chia sẻ Docker Image (tương tự GitHub nhưng dành cho Image). Ngoài Docker Hub công khai, doanh nghiệp thường dùng Private Registry như **Amazon ECR**, Google Artifact Registry hoặc Harbor.

### 5.2. Nhóm mở rộng trong hệ sinh thái Docker
Khi triển khai ứng dụng thực tế gồm nhiều thành phần (Web + API + Database), Docker cung cấp thêm 3 mảnh ghép quan trọng:
- **Docker Volume:** Cơ chế lưu trữ dữ liệu bền vững (Persistent Storage). Vì dữ liệu ghi trong Container sẽ mất khi Container bị xóa, Volume giúp gắn dữ liệu ra ngoài máy chủ Host để bảo toàn dữ liệu cho Database.
- **Docker Network:** Hệ thống mạng ảo giúp các Container giao tiếp an toàn với nhau (ví dụ: Container Backend gọi tới Container Postgres theo tên service thay vì IP cứng).
- **Docker Compose:** Công cụ cho phép định nghĩa và khởi chạy **nhiều Container cùng lúc** chỉ bằng một tệp cấu hình `compose.yaml` và một lệnh `docker compose up`.

---

## 6. Vòng đời cơ bản của một Container

Một quy trình làm việc tiêu chuẩn với Docker thường đi qua vòng đời từ lúc viết mã đến khi dọn dẹp:

```mermaid
flowchart LR
    A["Image<br/>(docker pull / build)"] -->|"docker create / run"| B["Running<br/>(Đang chạy)"]
    B -->|"docker stop / pause"| C["Stopped / Exited<br/>(Đã dừng)"]
    C -->|"docker start"| B
    C -->|"docker rm"| D["Removed<br/>(Đã xóa)"]
```

Bạn có thể thử nghiệm ngay vòng đời này trên máy đã cài Docker với 5 lệnh cơ bản sau:

```bash
# 1. Tải image Nginx và chạy một Container ở chế độ nền (-d), mở cổng 8080 trỏ vào cổng 80
docker run -d --name my-nginx -p 8080:80 nginx:alpine

# 2. Kiểm tra danh sách Container đang chạy
docker ps

# 3. Xem nhật ký (logs) hoạt động của Container
docker logs my-nginx

# 4. Dừng Container (chuyển sang trạng thái Exited)
docker stop my-nginx

# 5. Xóa hoàn toàn Container khỏi hệ thống
docker rm my-nginx
```

---

## 7. Tổng kết

Qua bài viết đầu tiên về Docker, chúng ta đã nắm được:
- **Container** giải quyết bài toán sai lệch môi trường nhờ đóng gói trọn vẹn code + runtime + thư viện.
- **Khác biệt bản chất giữa VM và Container:** Container dùng chung Host OS Kernel và cô lập ở mức OS nhờ **Linux Namespaces** và **cgroups**, giúp nhẹ và khởi động nhanh hơn VM rất nhiều.
- Bức tranh tổng thể về **Dockerfile → Image → Container**, vai trò của **Docker Engine**, **Registry**, cùng các khái niệm mở rộng (**Volume**, **Network**, **Compose**) và vòng đời thao tác cơ bản.

Ở các bài tiếp theo trong chủ đề Docker, chúng ta sẽ đi sâu vào cách viết **Dockerfile tối ưu (Multi-stage Build)**, quản lý dữ liệu với **Volumes**, kết nối **Networking** và điều phối nhiều dịch vụ bằng **Docker Compose**.
