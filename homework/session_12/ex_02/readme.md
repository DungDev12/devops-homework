```text
Ứng dụng Spring Boot xử lý export báo cáo tốn khoảng 90 giây. Tuy nhiên, request qua Nginx thường xuyên bị ngắt và trả về lỗi `504 Gateway Time-out` sau khoảng 60 giây (mặc định).
server {
    listen 80;
    server_name api.example.com;

    location /api/export/ {
        proxy_pass http://localhost:8080;
        # Chưa có cấu hình timeout
    }
}
```

Để tăng khả năng duy trì xử lý xuất và gửi file bổ sung thêm cấu hình
```text
server {
    listen 80;
    server_name api.example.com;

    location /api/export/ {
        proxy_pass http://localhost:8080;
        # Chưa có cấu hình timeout
		
		proxy_connect_timeout: 60s; # Thời gian kết nối máy chủ backend là 1 phút nếu 1 phút chưa kết nối thì mới báo lỗi
		proxy_send_timeout: 120s;   # Thời gian khi đã kết nối đc backend và client đang gửi dữ liệu thì sẽ là 120s
		proxy_read_timeout: 120s;
    }
}
```

