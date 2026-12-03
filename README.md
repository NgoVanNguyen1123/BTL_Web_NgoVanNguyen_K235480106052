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


