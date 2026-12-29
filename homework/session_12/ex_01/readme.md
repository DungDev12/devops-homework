```text
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

Lỗi:
nginx: [emerg] unexpected "proxy_set_header" in /etc/nginx/sites-enabled/app.conf:7
```

Trong cấu hình bị sai vì thiếu dấu ; ở http://localhost:8080 dẫn đến xảy ra lỗi, và bị ở hàng 7 trước proxy_set_header

Cách khắc phực là thêm ; ở cuối 8080
```text
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

sau đó thực hiện câu lệnh *sudo nginx -t* để kiểm tra lại cú pháp và có thông báo
```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

thì mình sẽ reload lại nginx để nạp cấu hình mới

```text
sudo systemctl reload nginx
```