## Họ và tên: Đỗ Ngọc Hải
## Lớp: K59KTP.K01
## MSSV: K235480106019

# BÀI TẬP LỚN LẬP TRÌNH WEB

## BÀI TẬP SỐ 1
### 1. Yêu cầu bài tập
- Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)
  
- Thiết lập môi trường hệ điều hành: Khởi tạo môi trường ảo hóa Linux OS (lựa chọn một trong các nền tảng: Hyper-V, VirtualBox, VMware hoặc WSL).
  
- Cài đặt công cụ điều phối container: Cài đặt và cấu hình hoàn chỉnh Docker cùng Docker Compose trên hệ điều hành vừa thiết lập.
  
- Triển khai hệ thống dịch vụ (Microservices): Sử dụng docker-compose.yml để khởi chạy đồng thời các dịch vụ: nginx, nodered, mariadb, phpmyadmin và cloudflared (yêu cầu sử dụng tên miền thực tế).
  
- Cấu hình Web Server (Reverse Proxy / Virtual Host): Cấu hình Nginx để vận hành độc lập 02 website tĩnh hoặc động tương ứng với 02 tên miền (hoặc tên miền phụ) khác nhau.
  
### 2. Đăng ký một tên miền 

Sử dụng CCCD để đang ký tên miền trên mắt bão

<img width="605" height="340" alt="image" src="https://github.com/user-attachments/assets/63b18002-54e3-4143-b75d-3c2ff5969add" />

### 3. Bài làm

Thiết lập môi trường hệ điều hành

Khởi tạo môi trường ảo hóa Linux OS sử dụng nền tảng: WSL Sau khi đã cài đặt WLS và Ubutu

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/a1b78b47-6180-4641-83b7-c94858bdb8a7" />

- Cài đặt công cụ điều phối container:
  
Cài đặt và cấu hình hoàn chỉnh Docker cùng Docker Compose trên hệ điều hành vừa thiết lập.

  + Sau khi tải docker desktop

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/18f1ce62-310e-4dcd-8186-8c6b4e7de5cf" />

Bật tích hợp WSL trên docker desktop

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/57e86199-ac31-4601-a83c-faeea7556518" />

Kiểm tra Docker :

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/d55a943c-4f80-4eca-80f2-c2a899978cbb" />


Tạo thư mục dự án: BTL_Web_DoNgocHai

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/ecfb01f3-71c3-41f4-acdc-f9a6e52b7fca" />

Sau khi tạo thư mục dự án xong ta tạo các thư mục khác :

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/ed435e37-73fc-41b0-a27a-953f1a57031a" />

*Tạo website thứ nhất

Website thứ nhất 

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/e4e9bf0e-2c60-45d2-9558-85c24c9afe5a" />

Code:

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 1 - Đỗ Ngọc Hải</title>
    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #102a43, #247ba0);
            color: white;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .container {
            background: white;
            color: #263238;
            width: 90%;
            max-width: 650px;
            padding: 40px;
            border-radius: 18px;
            text-align: center;
            box-shadow: 0 10px 30px #0004;
        }

        h1 {
            color: #176b87;
        }

        .info {
            text-align: left;
            background: #edf6f9;
            padding: 20px;
            border-radius: 10px;
            line-height: 2;
        }

        .domain {
            color: #176b87;
            font-weight: bold;
        }

        footer {
            margin-top: 25px;
            color: #607d8b;
        }
    </style>
</head>
<body>

<div class="container">

    <h1>WEBSITE GIỚI THIỆU CÁ NHÂN</h1>

    <p>Chào mừng bạn đến với website thứ nhất!</p>

    <div class="info">
        <p><strong>Họ và tên:</strong> Đỗ Ngọc Hải</p>

        <p><strong>Mã sinh viên:</strong> K235480106019</p>

        <p><strong>Lớp:</strong> K59KTP.K01</p>

        <p><strong>Học phần:</strong> Lập trình web</p>

        <p><strong>Website:</strong>
        <span class="domain">www.ngochaido.id.vn</span></p>
    </div>

    <footer>
        Bài tập 1 - Multi-domain Hosting
        <br>
        Docker - Nginx - Cloudflare Tunnel
    </footer>

</div>

</body>
</html>

Website thứ hai

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/cb62076d-b7cc-4c53-881d-e29b69ad8900" />


Code:

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website 2 - Đỗ Ngọc Hải</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f1f5f9;
            color: #1e293b;
        }

        header {
            background: #7c3aed;
            color: white;
            padding: 50px 20px;
            text-align: center;
        }

        .content {
            max-width: 700px;
            margin: 40px auto;
            padding: 30px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 20px #0002;
        }

        .item {
            padding: 15px;
            margin: 12px 0;
            background: #f3e8ff;
            border-radius: 8px;
        }

        footer {
            text-align: center;
            padding: 20px;
            color: #64748b;
        }
    </style>
</head>

<body>

<header>
    <h1>WEBSITE THỨ HAI</h1>
    <p>Hệ thống Multi-domain Hosting</p>
</header>

<div class="content">

    <h2>Thông tin sinh viên</h2>

    <div class="item">
        <strong>Họ và tên:</strong> Đỗ Ngọc Hải
    </div>

    <div class="item">
        <strong>Mã sinh viên:</strong> K235480106019
    </div>

    <div class="item">
        <strong>Lớp:</strong> K59KTP.K01
    </div>

    <div class="item">
        <strong>Học phần:</strong> Lập trình web
    </div>

    <div class="item">
        <strong>Tên miền:</strong> vang.ngochaido.id.vn
    </div>

    <h3>Thông tin bài tập</h3>

    <p>
        Website được triển khai bằng Docker Compose,
        Nginx Virtual Host và Cloudflare Tunnel.
    </p>

</div>

<footer>
    © 2026 - Đỗ Ngọc Hải
    <br>
    Bài tập 1 - Lập trình web
</footer>

</body>
</html>

* Cấu hình Cấu hình Nginx

Nginx sẽ tiếp nhận yêu cầu HTTP từ Cloudflare Tunnel và tự động xác định website dựa vào tên miền người dùng truy cập.

Tạo tệp nginx.conf

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/4ab42878-cb3f-47d6-b278-5905ff99fd8b" />

Giải thích

listen 80:Nginx nhận yêu cầu HTTP tại cổng 80.

server_name:	Xác định tên miền mà website phục vụ.

root:	Chỉ định thư mục chứa mã nguồn website.

index index.html:	Chọn file mặc định khi truy cập website.

try_files:	Tìm file theo đường dẫn, nếu không có thì trả về lỗi 404.

Nginx không cần tạo hai container riêng. Một container Nginx có thể phục vụ nhiều website thông qua các Virtual Host khác nhau.

Code:

# WEBSITE 1
server {
    listen 80;

    server_name www.ngochaido.id.vn;

    root /usr/share/nginx/html/website1;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}


# WEBSITE 2
server {
    listen 80;

    server_name vang.ngochaido.id.vn;

    root /usr/share/nginx/html/website2;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}


# TEN MIEN KHONG HOP LE
server {
    listen 80 default_server;

    server_name _;

    return 404;

* Tạo một file để Docker khởi chạy đồng thời cả 5 dịch vụ.
  
Thư mục gốc: docker-compose.yml

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/4c6e8bc1-5d68-4106-8e7a-683db58d41ab" />

giải thích

nginx:	Phục vụ hai website, phân biệt tên miền

nodered:	Công cụ lập trình trực quan bằng các node

mariadb:	Lưu trữ dữ liệu

phpmyadmin:	Giao diện quản trị MariaDB

cloudflared:	Kết nối máy chủ đến Cloudflare Tunnel

Code:

name: btl_web_dongochai

services:

  # 1. NGINX WEB SERVER
  nginx:
    image: nginx:alpine
    container_name: haido_nginx
    restart: unless-stopped

    ports:
      - "127.0.0.1:8081:80"

    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./website1:/usr/share/nginx/html/website1:ro
      - ./website2:/usr/share/nginx/html/website2:ro

    networks:
      - haido_network


  # 2. NODE RED
  nodered:
    image: nodered/node-red:latest
    container_name: haido_nodered
    restart: unless-stopped

    ports:
      - "127.0.0.1:1880:1880"

    volumes:
      - ./nodered/data:/data

    networks:
      - haido_network


  # 3. MARIADB
  mariadb:
    image: mariadb:11
    container_name: haido_mariadb
    restart: unless-stopped

    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MARIADB_DATABASE: web_database
      MARIADB_USER: haido
      MARIADB_PASSWORD: ${DB_PASSWORD}

    volumes:
      - ./mariadb/data:/var/lib/mysql

    networks:
      - haido_network


  # 4. PHPMYADMIN
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: haido_phpmyadmin
    restart: unless-stopped

    ports:
      - "127.0.0.1:8080:80"

    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306

    depends_on:
      - mariadb

    networks:
      - haido_network


  # 5. CLOUDFLARED
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: haido_cloudflared
    restart: unless-stopped

    command:
      - tunnel
      - --no-autoupdate
      - run
      - --token
      - ${TUNNEL_TOKEN}

    depends_on:
      - nginx

    networks:
      - haido_network


# DOCKER NETWORK
networks:
  haido_network:
    driver: bridge

* Tạo file cấu hình biến môi trường
* 
Tạo file .env

DB_ROOT_PASSWORD=Haido@

DB_PASSWORD=Haido@

TUNNEL_TOKEN= 

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/8a615604-c99e-40df-af4f-75f2dc5273b4" />

Ở thời điểm này, vẫn chưa có Tunnel Token nên để trống.

Sau khi tạo Tunnel ở bước tiếp theo, sẽ điền token vào đây.

* Đăng ký và cấu hình tên miền thật trên Cloudflare

 Sau khi đã đăng ký và cấu hình tên miền thật trên Cloudflare

 <img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/dfa70828-2a4c-4586-8ed3-d5177c9d0486" />

+ Lấy Tunnel Token
  
<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/094fb11d-6703-4a48-a3ad-eb3a9d971a2e" />

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/5234b216-4f97-47f0-b39f-0733eb10f5cc" />

* Tạo hai Public Hostname
  
Trong Tunnel vừa tạo:

+ Chọn mục Routes
  
+ Tạo tuyến thứ nhất:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/8e88583d-7a64-4664-8a2a-c26b08b3c132" />

+ Tạo tuyến thứ hai:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/38762b21-8f7d-4ced-80ea-e6696a6f31b3" />

Sau khi tạo xong:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/1d302d4f-4b1d-4b0c-a880-938faca32b29" />

Kiểm tra Node-RED và phpMyAdmin

+ Node-RED
  
http://localhost:1882

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/fd0d581a-1aea-4915-bc8c-caafb504413e" />

* Chạy web
  
Website 1:

<img width="605" height="340" alt="image" src="https://github.com/user-attachments/assets/27996197-be1c-4794-9d3e-dfc73841f080" />

Đường link: https://www.ngochaido.id.vn/

Website 2:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/c691134f-d6ff-4b82-b130-f00d98c0a001" />

Đường link: https://vang.ngochaido.id.vn/
