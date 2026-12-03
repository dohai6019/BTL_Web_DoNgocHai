## Họ và tên: Trần Thị Thùy
## Lớp: K59KTP.K01
## MSSV: K235480106070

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

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/853f6c79-3cd7-4614-8829-e5708c023749" />

Tạo thư mục dự án: BTL_Web_DoNgocHai

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/0d3bf2ba-eb8c-450a-ac98-03f7d22680df" />

Sau khi tạo thư mục dự án xong ta tạo các thư mục khác :

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/ebb21e81-f872-4fbe-80f2-5aad550c19b1" />

*Tạo website thứ nhất

Website thứ nhất 

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/25094d6f-6f8b-4ada-a642-d53ec891ac6a" />

Code:

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">
    <title>Giới thiệu sinh viên - Đỗ Ngọc Hải</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>TRANG GIỚI THIỆU SINH VIÊN</h1>
        <p>Hệ thống Multi-domain Hosting</p>
    </header>

    <main>
        <section class="card">
            <h2>Thông tin cá nhân</h2>

            <p><strong>Họ và tên:</strong> Đỗ Ngọc Hải</p>
            <p><strong>MSSV:</strong> K235480106019</p>
            <p><strong>Lớp:</strong> K59KTP.K01</p>
            <p><strong>Học phần:</strong> Lập trình web</p>
        </section>

        <section class="card">
            <h2>Giới thiệu</h2>
            <p>
                Đây là website giới thiệu sinh viên được triển khai
                bằng Nginx trên nền tảng Docker và WSL.
            </p>
            <p>
                Website sử dụng tên miền:
                web1.ngochaido.id.vn
            </p>
        </section>

        <a href="https://web2.ngochaido.id.vn">
            Chuyển sang website thứ hai
        </a>
    </main>

    <footer>
        <p>Bài tập 1 - Lập trình web</p>
    </footer>
</body>
</html>

Website thứ hai

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/0f90d875-83ab-4db3-9593-c4809166bf41" />

Code:

<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">
    <title>Học phần Lập trình web</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>HỌC PHẦN LẬP TRÌNH WEB</h1>
        <p>Website thứ hai trên hệ thống Multi-domain Hosting</p>
    </header>

    <main>
        <section class="card">
            <h2>Thông tin sinh viên thực hiện</h2>

            <p><strong>Họ và tên:</strong> Đỗ Ngọc Hải</p>
            <p><strong>MSSV:</strong> K235480106019</p>
            <p><strong>Lớp:</strong> K59KTP.K01</p>
            <p><strong>Học phần:</strong> Lập trình web</p>
        </section>

        <section class="card">
            <h2>Nội dung thực hành</h2>
            <ul>
                <li>Xây dựng hạ tầng máy chủ Linux trên WSL.</li>
                <li>Triển khai các dịch vụ bằng Docker Compose.</li>
                <li>Cấu hình Nginx Reverse Proxy và Virtual Host.</li>
                <li>Triển khai website qua Cloudflare Tunnel.</li>
            </ul>
        </section>

        <a href="https://web1.ngochaido.id.vn">
            Quay lại website giới thiệu sinh viên
        </a>
    </main>

    <footer>
        <p>Đỗ Ngọc Hải - K59KTP.K01</p>
    </footer>
</body>
</html>

* Cấu hình Cấu hình Nginx

Nginx sẽ tiếp nhận yêu cầu HTTP từ Cloudflare Tunnel và tự động xác định website dựa vào tên miền người dùng truy cập.

Tạo tệp nginx.conf

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/a4dc8f48-8163-4070-88bf-3cdca8332204" />

Giải thích

listen 80:Nginx nhận yêu cầu HTTP tại cổng 80.

server_name:	Xác định tên miền mà website phục vụ.

root:	Chỉ định thư mục chứa mã nguồn website.

index index.html:	Chọn file mặc định khi truy cập website.

try_files:	Tìm file theo đường dẫn, nếu không có thì trả về lỗi 404.

Nginx không cần tạo hai container riêng. Một container Nginx có thể phục vụ nhiều website thông qua các Virtual Host khác nhau.

Code:

# Website 1

server {
    listen 80;
    server_name web1.ngochaido.id.vn;

    root /usr/share/nginx/html/web1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# Website 2

server {
    listen 80;
    server_name web2.ngochaido.id.vn;

    root /usr/share/nginx/html/web2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

* Tạo một file để Docker khởi chạy đồng thời cả 5 dịch vụ.
  
Thư mục gốc: docker-compose.yml

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/843447ac-82d2-43ce-aa79-4a57d6199810" />

giải thích

nginx:	Phục vụ hai website, phân biệt tên miền

nodered:	Công cụ lập trình trực quan bằng các node

mariadb:	Lưu trữ dữ liệu

phpmyadmin:	Giao diện quản trị MariaDB

cloudflared:	Kết nối máy chủ đến Cloudflare Tunnel

Code:

services:
  nginx:
    image: nginx:alpine
    container_name: web_nginx
    restart: unless-stopped
    ports:
      - "127.0.0.1:8082:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/html:/usr/share/nginx/html:ro
    networks:
      - webnet

  nodered:
    image: nodered/node-red:latest
    container_name: web_nodered
    restart: unless-stopped
    ports:
      - "127.0.0.1:${NODERED_PORT}:1880"
    volumes:
      - ./nodered/data:/data
    networks:
      - webnet

  mariadb:
    image: mariadb:11
    container_name: web_mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD}
      MARIADB_DATABASE: ${MARIADB_DATABASE}
      MARIADB_USER: ${MARIADB_USER}
      MARIADB_PASSWORD: ${MARIADB_PASSWORD}
    volumes:
      - ./mariadb/data:/var/lib/mysql
    networks:
      - webnet

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: web_phpmyadmin
    restart: unless-stopped
    depends_on:
      - mariadb
    ports:
      - "127.0.0.1:${PMA_PORT}:80"
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
      UPLOAD_LIMIT: 64M
    networks:
      - webnet

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: web_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}
    depends_on:
      - nginx
    networks:
      - webnet

networks:
  webnet:
    driver: bridge
    
* Tạo file cấu hình biến môi trường
* 
Tạo file .env

MARIADB_ROOT_PASSWORD=Ngochai123

MARIADB_DATABASE=webdb

MARIADB_USER=webuser

MARIADB_PASSWORD=ngochai123

PMA_PORT=8080

NODERED_PORT=1880

CLOUDFLARE_TUNNEL_TOKEN=

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/bfbda300-ea59-4a22-9061-ae99f57f61ed" />

Ở thời điểm này, vẫn chưa có Tunnel Token nên để trống.

Sau khi tạo Tunnel ở bước tiếp theo, sẽ điền token vào đây.

* Đăng ký và cấu hình tên miền thật trên Cloudflare

 Sau khi đã đăng ký và cấu hình tên miền thật trên Cloudflare

 <img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/dfa70828-2a4c-4586-8ed3-d5177c9d0486" />

+ Lấy Tunnel Token
  
<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/2979c75d-7550-4af1-aa1d-7e6e167dcd7a" />

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/97f3e21b-f6e1-45dc-936c-80f9e67211a9" />

* Tạo hai Public Hostname
  
Trong Tunnel vừa tạo:

+ Chọn mục Routes
  
+ Tạo tuyến thứ nhất:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/0b5838c9-4bc3-447d-93c4-1e7d3e6e36a6" />

+ Tạo tuyến thứ hai:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/8f6d847f-d23b-45d7-b9f2-f17fa720d27c" />

Sau khi tạo xong:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/8811610f-920d-47c8-8780-1389fd334c45" />

Kiểm tra Node-RED và phpMyAdmin

+ Node-RED
  
http://localhost:1880

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/f43e20e6-42a1-431c-9f74-43ef9b2de5c9" />

* Chạy web
  
Website 1:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/0c647dd9-7a1c-4850-a0fc-8edfad3ae79d" />

Đường link: https://thuvien1.ngochaido.id.vn/

Website 2:

<img width="945" height="532" alt="image" src="https://github.com/user-attachments/assets/7210c86e-8e1d-41b2-804c-8a11c5342a1d" />

Đường link: https://thuvien2.ngochaido.id.vn/
