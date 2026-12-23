# Nginx dùng chung

Nginx nhận HTTPS trên cổng 443 và chọn website theo domain. API Tử Vi Việt chạy ở `tuviviet-api:2001` trên mạng Docker `tuviviet-proxy`.

## Cài API Tử Vi Việt lần đầu trên server

Xác nhận DNS `api.tuviviet.vndtech.vn` trỏ tới server này và cổng 80/443 có thể truy cập từ internet. Các lệnh dưới đây chạy trên server Linux nơi Nginx và backend dùng chung Docker daemon.

Tạo mạng Docker một lần, rồi vào thư mục `backend` để khởi động API. Cung cấp cấu hình Cloudflare cho môi trường deploy nếu sử dụng các endpoint AI.

```sh
docker network inspect tuviviet-proxy >/dev/null 2>&1 || docker network create tuviviet-proxy
docker compose up -d --build --wait
```

Trong thư mục có Compose của Nginx, cấu hình HTTP trong `nginx.conf` đã mở đường dẫn xác minh cho Certbot.

```sh
docker compose run --rm --no-deps nginx nginx -t && docker compose up -d nginx
```

Nếu cần cấp chứng chỉ, chạy Certbot trên host với webroot hiện có.

```sh
sudo certbot certonly --webroot -w /var/www/certbot \
  --cert-name api.tuviviet.vndtech.vn -d api.tuviviet.vndtech.vn
```

Khi chứng chỉ đã có, kích hoạt mẫu HTTPS. `nginx.conf` đã cấu hình chuyển HTTP sang HTTPS và dành riêng đường dẫn ACME cho Certbot. Kiểm tra cấu hình trước khi reload.

```sh
cp sites/tuviviet-api.https.conf.template sites/tuviviet-api.conf
docker compose exec -T nginx nginx -t && docker compose exec -T nginx nginx -s reload
curl -fsS https://api.tuviviet.vndtech.vn/v1/status
curl -I http://api.tuviviet.vndtech.vn/v1/status
```

HTTP sẽ trả `308` sau khi bật HTTPS. Nếu kiểm tra thất bại, sửa lỗi trước khi reload. Khi Certbot gia hạn thành công, reload Nginx để nạp chứng chỉ mới. Nếu server đã có deploy hook reload Nginx, dùng lại hook đó.

Khi cập nhật `nginx.conf` trên VPS bằng Git, tạo lại container để Docker mount đúng bản file mới.

```sh
docker compose run --rm --no-deps nginx nginx -t &&
docker compose up -d --no-deps --force-recreate nginx
```

## Cập nhật backend hoặc thêm website

- Cập nhật Tử Vi Việt bằng `docker compose up -d --build --wait` trong thư mục `backend`.
- Với mỗi website mới, thêm một file `sites/<website>.conf` có `server_name`, upstream và chứng chỉ tương ứng. Với upstream chạy bằng Docker, nối Nginx và ứng dụng vào cùng mạng Docker. Chạy `nginx -t` trước khi reload.
