# Bài tập 3: Cấu hình Header Security

File cấu hình hoàn chỉnh: [app.conf](app.conf)

## 1. Cấu hình Nginx hoàn chỉnh

```nginx
server {
    listen 443 ssl;
    server_name secure.example.com;

    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    # Chống Clickjacking: chỉ cho phép nhúng trang vào iframe cùng origin
    add_header X-Frame-Options "SAMEORIGIN" always;

    # Chống MIME-sniffing: trình duyệt phải tuân theo Content-Type đã khai báo
    add_header X-Content-Type-Options "nosniff" always;

    # HSTS: buộc trình duyệt chỉ dùng HTTPS trong 1 năm, gồm cả subdomain
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://localhost:8080;
    }
}
```

## 2. Ý nghĩa các header

| Header | Giá trị | Tác dụng |
|---|---|---|
| `X-Frame-Options` | `SAMEORIGIN` | Chống Clickjacking: chỉ trang cùng origin mới được nhúng trang này vào iframe |
| `X-Content-Type-Options` | `nosniff` | Chống MIME-sniffing: trình duyệt không tự đoán kiểu nội dung, giảm nguy cơ file tải lên bị chạy như script (một hướng tấn công XSS) |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Buộc trình duyệt chỉ dùng HTTPS trong 1 năm (31536000 giây), áp dụng cả subdomain |

Lưu ý:

- **`always`**: mặc định `add_header` chỉ áp dụng cho một số mã trạng thái (200, 201, 204, 206, 301, 302, 303, 304, 307, 308). Thêm `always` để các trang lỗi 4xx, 5xx cũng có header.
- **Tính kế thừa**: nếu trong `location` có khai báo `add_header` riêng, các `add_header` ở cấp `server` sẽ không được kế thừa vào `location` đó và phải khai báo lại.
- **HSTS**: trình duyệt ghi nhớ trong suốt `max-age`, nên trước khi bật `includeSubDomains` cần chắc chắn mọi subdomain đều hỗ trợ HTTPS.
- Ba header này không thay thế hoàn toàn việc chống XSS; ứng dụng vẫn cần escape dữ liệu đầu ra và nên bổ sung `Content-Security-Policy`.

## 3. Áp dụng và kiểm chứng

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -I https://secure.example.com
```

Nếu dùng chứng chỉ tự ký, thêm `-k` để bỏ qua kiểm tra chứng chỉ (chỉ dùng khi test):

```bash
curl -kI https://secure.example.com
```

Chỉ lọc các header bảo mật:

```bash
curl -skI https://secure.example.com | grep -iE "x-frame-options|x-content-type-options|strict-transport-security"
```

## 4. Kết quả chạy thử

Chạy trên nginx 1.24.0 (Ubuntu) với chứng chỉ tự ký, cổng tạm và backend giả lập bằng Python.

Trước khi sửa, không có header bảo mật nào:

```
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Connection: keep-alive
```

Sau khi sửa:

```
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
Connection: keep-alive
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Response `404 Not Found` cũng trả về đủ ba header, nhờ tham số `always`.
