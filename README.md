# Bài tập 3: Cấu hình HTTP Security Headers trên Nginx

## 1. Mục tiêu & Tình huống

Đội Security yêu cầu cấu hình Nginx trả về các HTTP Security Headers chuẩn cho dịch vụ chạy HTTPS (`secure.example.com`) nhằm phòng chống các lỗ hổng web phổ biến: **Clickjacking**, **MIME-sniffing**, và **SSL Stripping / Man-in-the-Middle (MITM)**.

---

## 2. Cấu hình Nginx hoàn chỉnh (`secure.conf`)

```nginx
server {
    listen 443 ssl;
    server_name secure.example.com;

    ssl_certificate     /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    # Ẩn phiên bản Nginx trong header Server (giảm lộ thông tin hạ tầng)
    server_tokens off;

    # Security Headers (thêm 'always' để áp dụng cho cả response lỗi 4xx/5xx)
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 3. Ý nghĩa các Security Headers đã cấu hình

| Header | Giá trị | Tác dụng bảo mật |
| :--- | :--- | :--- |
| **`X-Frame-Options`** | `SAMEORIGIN` | **Chống Clickjacking:** Chỉ cho phép nhúng trang web vào `<iframe>` / `<frame>` từ cùng một origin (cùng domain, protocol, port), chặn các trang độc hại bên ngoài nhúng để đánh lừa người dùng click. |
| **`X-Content-Type-Options`** | `nosniff` | **Chống MIME-sniffing & XSS:** Bắt buộc trình duyệt tuân thủ đúng `Content-Type` do server khai báo, không tự đoán (sniff) kiểu file (ngăn kịch bản file ảnh/text chứa mã độc bị trình duyệt thực thi như JavaScript). |
| **`Strict-Transport-Security` (HSTS)** | `max-age=31536000; includeSubDomains` | **Chống SSL Stripping / MITM:** Yêu cầu trình duyệt chỉ giao tiếp qua **HTTPS** trong vòng 1 năm (`31536000` giây) cho cả domain chính và toàn bộ subdomain, tự động nâng cấp mọi kết nối HTTP sang HTTPS. |

---

## 4. Kiểm tra cấu hình, áp dụng và kiểm chứng bằng `curl`

### Bước 1: Test cú pháp và reload Nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Bước 2: Kiểm chứng HTTP Headers bằng `curl -I`

```bash
# Kiểm tra toàn bộ response headers trên môi trường có chứng chỉ SSL hợp lệ
curl -I https://secure.example.com
```

*(Nếu dùng chứng chỉ tự ký / self-signed certificate trên môi trường lab hoặc test nội bộ, thêm cờ `-k` để bỏ qua bước xác thực CA:)*

```bash
curl -Ik https://secure.example.com
```

*(Lọc nhanh đúng 3 security headers cần kiểm tra:)*

```bash
curl -sI https://secure.example.com | grep -iE "x-frame-options|x-content-type-options|strict-transport-security"
```

**Kết quả đầu ra mong đợi:**

```http
HTTP/1.1 200 OK
Server: nginx
...
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

## 5. Lưu ý chuyên sâu khi vận hành Production

1. **Tại sao bắt buộc dùng tham số `always`?**
   Mặc định, `add_header` chỉ gắn header cho các mã trạng thái thành công/chuyển hướng (`200, 201, 204, 206, 301, 302, 303, 304, 307, 308`). Nếu thiếu `always`, các response lỗi (`401`, `403`, `404`, `500`) sẽ không có security headers và bị các công cụ security scan (OWASP ZAP, Nessus, Qualys) đánh lỗi.
2. **Cạm bẫy kế thừa `add_header` trong Nginx:**
   Nếu bạn khai báo `add_header` ở cấp `server {}`, nhưng sau đó khai báo thêm bất kỳ `add_header` nào khác trong một block `location {}` con, Nginx sẽ **không kế thừa** toàn bộ các `add_header` từ cấp `server {}` vào `location` đó. Khi cần dùng lại cho nhiều `location`, hãy tách vào file snippet riêng (ví dụ `/etc/nginx/snippets/security-headers.conf`) và `include` lại.
3. **Tránh trùng lặp header với Backend (Spring Security):**
   Spring Security mặc định cũng tự thêm `X-Frame-Options`, `X-Content-Type-Options`, và `Strict-Transport-Security`. Để tránh trả về 2 dòng header giống nhau, có thể dùng `proxy_hide_header` ở Nginx hoặc tắt cấu hình trùng phía backend để quản lý tập trung tại một tầng duy nhất (Reverse Proxy / API Gateway).
