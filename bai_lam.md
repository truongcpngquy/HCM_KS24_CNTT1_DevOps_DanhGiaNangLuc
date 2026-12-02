# Bài làm DevOps – ShopLite

Họ tên: Trương Công Quý
Mã sinh viên: PTIT-HCM-087
Lớp: CNTT1 
Repository: https://github.com/truongcpngquy/HCM_KS24_CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` không khởi động được; `docker compose -f junior/docker-compose.yml logs db` báo thiếu `POSTGRES_PASSWORD` | `junior/docker-compose.yml` đọc `${POSTGRES_PASSWORD}`, nhưng `junior/.env.example` dùng khoá `DB_PASSWORD` | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` trong `junior/docker-compose.yml`; thêm `restart: unless-stopped` | `docker compose -f junior/docker-compose.yml up -d` và `docker compose -f junior/docker-compose.yml logs db` |
| 2 | `app` lỗi kết nối PostgreSQL khi khởi động (`UnknownHostException: postgres` hoặc connection refused lúc `db` chưa init xong, xem qua `docker compose logs app`) | `DB_HOST` đặt sai là `postgres` (tên service là `db`) và `depends_on: - db` chỉ chờ container chạy chứ chưa chờ DB sẵn sàng | Sửa `DB_HOST: db`, thêm `DB_PORT: 5432`, thêm `healthcheck` (`pg_isready`) cho `db`, đặt `depends_on: db: condition: service_healthy` cho `app`; thêm `healthcheck` (`/actuator/health`), `restart: unless-stopped` và giới hạn bộ nhớ `512M` cho `app` | `docker compose -f junior/docker-compose.yml ps` (`db`, `app` đều `healthy`); `docker inspect shoplite-km-app-1` (`RestartCount=0`, `Memory=536870912`) |
| 3 | `proxy` Nginx crash ngay khi lên (`docker compose logs proxy`: `"server" directive is not allowed here in /etc/nginx/nginx.conf:1`) | Mount `./nginx/default.conf` (chỉ có block `server {}`) đè vào `/etc/nginx/nginx.conf` thay vì `/etc/nginx/conf.d/default.conf` | Sửa volume thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro`, thêm `restart: unless-stopped` và `depends_on: app: condition: service_healthy` | `docker compose -f junior/docker-compose.yml ps` thấy `proxy` ở trạng thái `Up` |
| 4 | `proxy` báo lỗi upstream / 502 (`docker compose logs proxy`: `host not found in upstream "shop-app"`) | `junior/nginx/default.conf` dùng `proxy_pass http://shop-app:8080;` không đúng tên service `app` trong Compose | Sửa thành `proxy_pass http://app:8080;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8080/api/products` trả `200`; `curl http://localhost:8080/actuator/health` có `"status":"UP"` và `db` là `"UP"` |

### Pipeline phát hành (release.yml): lỗi đã sửa

- **Trigger sai**: sửa `on.push.branches: ['release-*']` thành `on.push.tags: ['release-*']` để workflow chạy khi push tag dạng `release-*`.
- **Thiếu quyền đẩy GHCR**: thêm `permissions: contents: read` và `packages: write`.
- **Sai phiên bản Java và thiếu cache**: đổi `java-version: '11'` thành `'17'` và bật `cache: 'gradle'` phù hợp `app/build.gradle`.
- **Sai thư mục chạy `./gradlew test`**: cấu hình `working-directory: app` và `chmod +x gradlew` trước khi chạy `./gradlew test`.
- **Chỉ đẩy khi test xanh & thêm tag `latest`**: tách thành 2 job `test` và `image` (`needs: test`) để chỉ build/push khi test đạt; gắn cả tag `${{ github.ref_name }}` và `latest`.
- **Sai build context & tên owner viết hoa**: đổi `context: .` thành `context: ./app`, thêm `docker/setup-buildx-action@v3` và chuẩn hoá `github.repository_owner` sang chữ thường trước khi gắn tag `ghcr.io/<owner>/shoplite-km:...`.
- **Gắn phiên bản theo tên tag**: thêm `ARG APP_VERSION=dev` và `ENV APP_VERSION=${APP_VERSION}` vào `app/Dockerfile`, truyền `build-args: APP_VERSION=${{ github.ref_name }}` trong `release.yml` để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ rà soát các lỗi làm `junior/docker-compose.yml` và `junior/nginx/default.conf` không chạy được, bổ sung healthcheck và tối ưu cấu hình nâng cao | Chỉ ra 4 lỗi (sai tên biến `POSTGRES_PASSWORD`, sai `DB_HOST: postgres`, mount nhầm `/etc/nginx/nginx.conf`, sai upstream `shop-app`), đề xuất thêm healthcheck bằng `pg_isready` và `wget`, `depends_on` theo `service_healthy`, `restart: unless-stopped`, `deploy.resources.limits.memory: 512M` | **Giữ** toàn bộ phần sửa lỗi và healthcheck/memory limit sau khi tự kiểm chứng bằng `docker compose -f junior/docker-compose.yml up -d --build`, `docker inspect` (`RestartCount=0`, `Memory=536870912`) và `curl` qua cổng `8080`. |
| 2 | Nhờ chẩn đoán lỗi của `.github/workflows/release.yml` và cách cấu hình tag `latest`, điều kiện test xanh, và `GET /api/version` trả đúng tên tag | Chỉ ra các lỗi về `tags` trigger, `permissions: packages: write`, Java 17, `working-directory: app`, `context: ./app`, lowercase owner, tách job `test`/`image`, thêm `ARG APP_VERSION` + `ENV APP_VERSION` trong `app/Dockerfile` | **Giữ** cách sửa và **kiểm chứng cục bộ** `docker build --build-arg APP_VERSION=release-1 app` xác nhận `/api/version` trả `{"version":"release-1"}` và `/actuator/health` trả `UP`. |
