# BÀI TẬP LỚN HỌC PHẦN: LẬP TRÌNH WEB
**Chủ đề:** Triển khai hạ tầng Multi-domain, Docker hóa hệ thống và Tích hợp dịch vụ API

---

## 1. Thông tin sinh viên thực hiện
* **Họ và tên:** Ngô Văn Nguyên
* **Mã sinh viên:** K235480106052
* **Lớp:** K59KMT01
* **Tên miền chính:** `k59kmt.id.vn`
* **Tên miền triển khai:**
  * Website 1 (Trang tĩnh): `https://nguyen-web1.k59kmt.id.vn`
  * Website 2 (Tích hợp API): `https://nguyen-web2.k59kmt.id.vn`
  * Endpoint API: `https://nguyen-web2.k59kmt.id.vn/api/sinhvien`

---

## 2. Kiến trúc tổng thể hệ thống

Hệ thống được đóng gói hoàn toàn trên môi trường Docker (Ubuntu WSL2) gồm 5 container giao tiếp qua mạng nội bộ `btl_net` (Bridge Network) và xuất bản ra Internet thông qua Cloudflare Tunnel (Zero Trust) mà không cần mở cổng (Port Forwarding) trên Router:

```text
[Người dùng / Trình duyệt]
          │ (HTTPS)
          ▼
  [Cloudflare Edge / DNS]
          │ (Encrypted Tunnel)
          ▼
[Container: cloudflared] ──► [Container: nginx (Reverse Proxy :80)]
                                   │
                 ┌─────────────────┼─────────────────┐
                 ▼                                   ▼
   (nguyen-web1.k59kmt.id.vn)          (nguyen-web2.k59kmt.id.vn)
        [Static HTML/CSS]                 ├── /     ──► [Static HTML/JS]
                                          └── /api/ ──► [Container: nodered (:1880)]
                                                             │
                                                [Container: mariadb] ◄── [Container: phpmyadmin (:8080)]

---

## 3. Bài tập 1: Triển khai hạ tầng Multi-domain & Docker hóa hệ thống

### 3.1. Cài đặt môi trường & Cấu hình Cloudflare Tunnel
* Cài đặt thành công **Docker Engine v29.10.1** và **Docker Compose v5.8.1** trên Ubuntu WSL2.
* Khởi tạo Tunnel `btl-ngovannguyen` trên Cloudflare Zero Trust và định tuyến 2 Public Hostname (`nguyen-web1.k59kmt.id.vn` và `nguyen-web2.k59kmt.id.vn`) trỏ về dịch vụ nội bộ `http://nginx:80`.

![Cài đặt Docker](images/01_docker_install.png)
*Hình 1: Kiểm tra phiên bản Docker và Docker Compose trên môi trường Ubuntu.*

![Cấu hình Cloudflare Tunnel](images/02_cloudflare_routes.png)
*Hình 2a: Trạng thái kết nối Tunnel trên Cloudflare Zero Trust.*

![Cấu hình Routes Cloudflare](images/02_cloudflare_routes2.png)
*Hình 2b: Cấu hình định tuyến Multi-domain trên Cloudflare Tunnel.*

### 3.2. Triển khai các dịch vụ với Docker Compose
Tệp `docker-compose.yml` quản lý đồng thời 5 dịch vụ (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`):

![Trạng thái Docker Container](images/03_docker_ps.png)
*Hình 3: Toàn bộ 5 container hoạt động ổn định ở trạng thái Up.*

### 3.3. Kết quả vận hành Bài tập 1
* **Website 1 (`https://nguyen-web1.k59kmt.id.vn`):** Hiển thị thông tin sinh viên với chứng chỉ bảo mật HTTPS tự động từ Cloudflare.

![Kết quả Website 1](images/04_web1_result.png)
*Hình 4: Giao diện Website 1 hoạt động trên tên miền thật.*

* **Hệ quản trị CSDL (`http://localhost:8080`):** phpMyAdmin kết nối thành công tới máy chủ MariaDB và cơ sở dữ liệu `btl_db`.

![Kết quả phpMyAdmin](images/05_phpmyadmin_result.png)
*Hình 5: Đăng nhập thành công phpMyAdmin quản lý cơ sở dữ liệu MariaDB.*

---

## 4. Bài tập 2: Xây dựng và tích hợp dịch vụ API

### 4.1. Cấu hình Reverse Proxy trên Nginx
Bổ sung khối `location /api/` trong tệp `nginx/conf.d/default.conf` sử dụng `proxy_pass http://nodered:1880/api/;` để chuyển tiếp yêu cầu API từ Client sang container Node-RED, giúp đồng nhất tên miền (Same-Origin) và tránh lỗi CORS.

### 4.2. Phát triển Backend API trên Node-RED
Xây dựng luồng xử lý gồm 3 node: **`http in` (`GET /api/sinhvien`)** $\rightarrow$ **`function`** $\rightarrow$ **`http response`**.
* **Thuật toán xử lý dữ liệu:** Tiếp nhận danh sách sinh viên gồm điểm quá trình (`qt`) và điểm thi (`thi`), thực hiện tính điểm tổng kết theo công thức $Đ_{TK} = 0.4 \times Đ_{QT} + 0.6 \times Đ_{Thi}$ và tự động phân loại học lực (*Giỏi*, *Khá*, *Trung bình*), sau đó đóng gói thành đối tượng JSON chuẩn `{ ok: 1, msg: "thành công", dssv: [...] }`.

![Luồng xử lý Node-RED](images/06_nodered_flow.png)
*Hình 6: Luồng API `/api/sinhvien` đã triển khai (Deploy) trên Node-RED.*

### 4.3. Tích hợp Frontend & Kết quả nghiệm thu Bài tập 2
* **Kiểm tra Endpoint API trực tiếp:** Truy cập `https://nguyen-web2.k59kmt.id.vn/api/sinhvien` trả về đúng định dạng JSON.

![Kết quả JSON API](images/07_api_json_result.png)
*Hình 7: Dữ liệu JSON trả về từ Endpoint `/api/sinhvien` qua HTTPS.*

* **Tích hợp trên giao diện Web:** Trang `web2/index.html` sử dụng JavaScript `fetch('/api/sinhvien')` bất đồng bộ (`async/await`) để lấy dữ liệu từ API và hiển thị trực quan lên bảng HTML.

![Kết quả Website 2 tích hợp API](images/08_web2_api_table.png)
*Hình 8: Giao diện Website 2 gọi API thành công và hiển thị danh sách sinh viên.*
