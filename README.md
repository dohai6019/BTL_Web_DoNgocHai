# BTL_Web_DoNgocHai

## 1. Thông tin sinh viên

- Họ và tên: Đỗ Ngọc Hải
- MSSV: K235480106019
- Lớp: K59KTP.K01
- Học phần: Lập trình web

## 2. Tên đề tài

Xây dựng hạ tầng máy chủ và triển khai đa tên miền
(Multi-domain Hosting).

## 3. Công nghệ sử dụng

- WSL 2
- Ubuntu
- Docker
- Docker Compose
- Nginx
- Node-RED
- MariaDB
- phpMyAdmin
- Cloudflare Tunnel

## 4. Mô hình hệ thống

Hệ thống sử dụng Docker Compose để triển khai
đồng thời các dịch vụ.

Nginx thực hiện Virtual Host để vận hành
hai website độc lập.

Cloudflare Tunnel kết nối hệ thống với Internet.

## 5. Hai website

Website 1:
https://thuvien1.ngochaido.id.vn

Website 2:
https://thuvien2.ngochaido.id.vn

## 6. Cài đặt và chạy

Clone repository:

```bash
git clone https://github.com/TEN_GITHUB_CUA_BAN/BTL_Web_DoNgocHai.git
cd BTL_Web_DoNgocHai
