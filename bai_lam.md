# Bài làm DevOps – ShopLite

Họ tên: (Điền họ tên sinh viên)
Mã sinh viên: (Điền mã sinh viên)
Lớp: HCM-KS24-CNTT1
Repository: https://github.com/HuyGia-Dev/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up` báo lỗi `service "web" depends on undefined service "api": invalid compose project` ngay khi chạy lệnh compose | Trong `junior/docker-compose.yml`, service `web` khai báo `depends_on: - api` nhưng tên service backend thực tế là `shop` | Đổi `depends_on` của `web` sang `shop` với `condition: service_healthy` | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | Container `web` lỗi khi khởi động / mount sai cấu hình (`not a directory` / `Are you trying to mount a directory onto a file` xem ở `docker compose up` hoặc `docker logs shoplite-tk-web-1`) | Trong `junior/docker-compose.yml`, service `web` mount thư mục `./nginx` vào tệp `/etc/nginx/conf.d/default.conf:ro` | Sửa volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` và `docker inspect shoplite-tk-web-1` |
| 3 | Service `shop` lỗi khởi động hoặc không kết nối được CSDL (`FATAL: database "shoplite" does not exist` xem ở `docker compose logs shop`) | Trong `junior/docker-compose.yml`, service `db` đặt `POSTGRES_DB: shop` trong khi `shop` đặt `DB_NAME: shoplite` | Đổi `POSTGRES_DB: shoplite` ở service `db` để khớp với `DB_NAME: shoplite` | `docker compose -f junior/docker-compose.yml logs shop` và `curl -s http://localhost:8085/actuator/health` |
| 4 | Gọi `http://localhost:8085/api/products` trả lỗi `502 Bad Gateway` (`connect() failed (111: Connection refused) while connecting to upstream` xem ở `docker compose logs web`) | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop:8080;`, trong khi `shop` chạy ở cổng `9090` (`SERVER_PORT: "9090"`) | Sửa `proxy_pass http://shop:9090;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8085/api/products` (trả `200 OK`) |
| 5 | Khởi động lần đầu trên volume trống, `shop` chạy trước khi PostgreSQL sẵn sàng nên gặp `Connection refused` rồi crash/restart (`docker compose logs shop` và `docker inspect`) | `depends_on: - db` mặc định chỉ chờ container `db` start chứ chưa chờ PostgreSQL sẵn sàng nhận kết nối; thiếu `healthcheck` cho `db` và `shop` | Thêm `healthcheck` (`pg_isready`) cho `db`, `healthcheck` (`wget` `/actuator/health` cổng 9090) cho `shop`; đặt `depends_on` `condition: service_healthy`, `restart: unless-stopped` và `mem_limit: 512m` cho `shop` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build`, kiểm tra `docker compose -f junior/docker-compose.yml ps` (cả `db` và `shop` đều `healthy`) và `docker inspect shoplite-tk-shop-1 --format '{{.RestartCount}}'` (bằng `0`) |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai (`on: release: types: [published]`)**: Khi push tag `phat-hanh-*`, workflow không tự chạy. Sửa thành `on: push: tags: ['phat-hanh-*']`.
2. **Thiếu quyền ghi GHCR (`permissions`)**: Chỉ có `contents: read`, không thể push image lên `ghcr.io`. Thêm `packages: write`.
3. **Thiếu `distribution` ở `actions/setup-java@v4`**: Step cài JDK báo lỗi thiếu tham số bắt buộc `distribution`. Thêm `distribution: temurin` (kèm `cache: gradle`).
4. **Lệnh `gradlew test` lỗi trên Linux runner**: Trên `ubuntu-latest`, thư mục hiện tại không nằm trong `PATH` nên báo `gradlew: command not found`. Sửa thành `./gradlew test` và tách thành job `test` riêng để job `image` (`needs: test`) chỉ build & push khi test đã xanh.
5. **Chưa đẩy image (`push: false`) và lỗi viết hoa tên owner trên GHCR**: `docker/build-push-action@v6` đặt `push: false` nên không đẩy lên GHCR, đồng thời `${{ github.repository_owner }}` có chữ hoa (`HuyGia-Dev`) không hợp lệ với tên image OCI/GHCR. Sửa `push: true`, chuyển owner sang chữ thường bằng `tr '[:upper:]' '[:lower:]'`, gắn thêm tag `latest` và truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `/api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích log lỗi `docker compose -f junior/docker-compose.yml up` và kiểm tra sự khác biệt cấu hình giữa `db`, `shop`, `web` | AI chỉ ra 4 lỗi chính: `depends_on: api` không tồn tại, mount nhầm thư mục `./nginx` vào tệp `default.conf`, lệch tên DB `shop` vs `shoplite`, và Nginx proxy nhầm cổng `8080` thay vì `9090` | **Giữ** toàn bộ 4 phát hiện sau khi đối chiếu trực tiếp với `junior/docker-compose.yml` và `junior/nginx/default.conf`; **bổ sung** kiểm chứng từng bước bằng `docker compose logs` và `curl` |
| 2 | Cách cấu hình `healthcheck` cho `db` và `shop` (cổng `9090`) trong `junior/docker-compose.yml` để `shop` không bị restart khi khởi động trên volume trống | AI gợi ý dùng `pg_isready` cho `db`, `curl` cho `shop` và `condition: service_healthy` | **Giữ** `pg_isready -U shoplite -d shoplite` và `condition: service_healthy`; **sửa** lệnh healthcheck của `shop` từ `curl` sang `wget -qO- http://127.0.0.1:9090/actuator/health \| grep -q '"UP"'` vì image runtime Alpine chỉ có `wget`, không có `curl` |
| 3 | Kiểm tra lỗi trong `.github/workflows/release.yml` và cách đáp ứng yêu cầu tag chữ thường, `latest`, `APP_VERSION` theo tên tag | AI gợi ý đổi trigger sang `push.tags: phat-hanh-*`, thêm `packages: write`, `distribution: temurin`, `./gradlew test`, `push: true`, dùng `tr` chuyển owner về chữ thường và truyền `build-args: APP_VERSION=${{ github.ref_name }}` | **Giữ** các sửa đổi trên và **cấu trúc lại** thành 2 job (`test` rồi `image` với `needs: test`) để đảm bảo chỉ build/push image lên GHCR khi test đã xanh hoàn toàn |
