# Chạy toàn bộ dự án trên máy

Cần Docker Desktop đang chạy, JDK 21 và Node.js 22 trở lên.

Trên Windows, clone ở đường dẫn ngắn hoặc bật `git config --global core.longpaths true`: một số file trong `reports/evidence/` có tên dài, clone vào thư mục quá sâu sẽ lỗi `Filename too long`.

## Khởi động

Từ thư mục gốc của repo:

```bash
node scripts/demo/up.mjs
```

Lệnh mặc định khởi động stack, tạo `.env.demo` với secret ngẫu nhiên nếu chưa có, ghi từng secret vào `docker/secrets/`, build jar và image frontend, chờ gateway sẵn sàng rồi seed dữ liệu qua API công khai. Các cổng Inventory, Finance và Voucher đều giữ OFF. Stack vẫn cho xem Catalog và dữ liệu seed, nhưng Checkout bị từ chối cho tới khi cả Inventory và Finance được bật theo phê duyệt tương ứng. Chạy lại an toàn; thêm `--skip-build` nếu backend không đổi.

### Bật cổng Checkout cho demo local

Chỉ thêm cờ sau khi đã có phê duyệt tương ứng trong quyết định nghiệp vụ và từ các owner được nêu ở bảng dưới. Khi chưa đủ phê duyệt, tiếp tục dùng lệnh mặc định không có cờ; không coi việc truyền cờ là bằng chứng phê duyệt.

Khi cả Inventory và Finance đã được duyệt, chạy lại với cả hai cờ:

```bash
node scripts/demo/up.mjs --approved-inventory-pair --approved-finance-policy
```

Hai cờ được áp dụng riêng theo từng lần chạy. Nếu chỉ truyền một cờ, cổng còn lại vẫn OFF và Checkout tiếp tục bị chặn. Nếu trước đó `.env.demo` đã bật cổng, lần chạy không truyền cờ sẽ đặt cổng đó về OFF.

Chỉ khi đã đủ điều kiện bật Voucher C2 theo quyết định C2, thêm cờ Voucher vào cùng lệnh:

```bash
node scripts/demo/up.mjs --approved-inventory-pair --approved-finance-policy --approved-voucher-c2
```

Các cờ trên chỉ bật cấu hình cho demo local với dữ liệu giả; không bật hoặc phê duyệt Finance production hay môi trường khác.

Truy cập `http://localhost:5173`. Nginx phục vụ bản build của frontend và chuyển `/api` tới gateway. Chỉ Nginx và gateway (`127.0.0.1:18080`) được mở ra máy; các service khác, PostgreSQL, Kafka, Redis, Eureka và Config Server chỉ nằm trong mạng Docker.

Mạng Docker dùng `172.30.250.0/24`: gateway cố định `.10`, Nginx `.11`. Auth chỉ tin `X-Forwarded-For` từ hai địa chỉ này (`HK5_TRUSTED_PROXIES`) khi giới hạn đăng nhập/đăng ký theo IP người dùng. Nếu dải này trùng mạng khác trên máy, đặt `HK5_NET_PREFIX` (ví dụ `172.30.252`) rồi chạy lại `docker compose ... down` và `up`.

Khi sửa giao diện, dừng container `frontend` rồi dùng Vite trên cùng cổng:

```bash
docker compose --env-file .env.demo -f docker/compose.demo.yml stop frontend
```

```bash
cd frontend && npm ci && npm run dev
```

## Chọn đúng script theo mục đích

- **Khởi động stack demo Soopi:** dùng `node scripts/demo/up.mjs` theo phần Khởi động ở trên. Script dùng `scripts/demo/seed.mjs` với ba seller, ba Store và Catalog demo; Checkout vẫn bị chặn khi chưa bật đủ hai cổng Inventory và Finance theo phê duyệt.
- **Kiểm thử UAT cô lập:** `scripts/qa/uat/Start-IsolatedUat.ps1` có seed fixture riêng (6 sản phẩm, không có ảnh), dùng cho kiểm thử giới hạn; **không thay** `up.mjs` để dựng bản demo đầy đủ hoặc chụp ảnh Catalog.
- Mọi script UAT phải dùng Compose project/volume/secret riêng và đúng phê duyệt; không sửa dữ liệu hoặc dọn volume của stack dùng chung.

## Tài khoản seed

| Vai trò | Email | Mật khẩu (trong `.env.demo`) |
| --- | --- | --- |
| Quản trị viên | `admin@hk5.local` | `ADMIN_BOOTSTRAP_PASSWORD` |
| Khách hàng | `customer@hk5.local` | `SEED_PASSWORD` |
| Người bán 1 (Tiệm Áo Sài Gòn) | `seller1@hk5.local` | `SEED_PASSWORD` |
| Người bán 2 (Nhà Xinh) | `seller2@hk5.local` | `SEED_PASSWORD` |
| Người bán 3 (Góc Tiện Ích) | `seller3@hk5.local` | `SEED_PASSWORD` |

`.env.demo` và `docker/secrets/` đã được git bỏ qua và chỉ dùng cho máy local. Compose nạp secret bằng Docker secrets, service đọc từ `/run/secrets` qua `configtree`, nên `docker inspect` không thấy mật khẩu hay token.

`INVENTORY_ORDER_PAIR_ENABLED` và `HK5_FINANCE_POLICY_APPROVED` mặc định là `false`. Nếu thiếu một trong hai cờ Inventory hoặc Finance, stack vẫn chạy, seed và xem hàng được, nhưng Checkout bị từ chối. Mỗi lần chạy, `gen-env.mjs` đặt lại từng cổng theo cờ của lần đó, nên `.env.demo` cũ đang `true` sẽ về `false` nếu không truyền cờ.

| Cờ | Cổng | Tình trạng phê duyệt |
| --- | --- | --- |
| `--approved-finance-policy` | `HK5_FINANCE_POLICY_APPROVED` | MD09 ở [M01_FINANCE_DECISION.md](project-report/M01_FINANCE_DECISION.md), chỉ cho demo local. Chờ TV4, TV5 ký |
| `--approved-inventory-pair` | `INVENTORY_ORDER_PAIR_ENABLED` | MD09 ở [M01_FINANCE_DECISION.md](project-report/M01_FINANCE_DECISION.md), chỉ cho demo local. TV2 đã nhận phần việc TV1. Chờ TV3 duyệt ủy quyền pair và delegated provenance |
| `--approved-voucher-c2` | `HK5_VOUCHER_C2_ENABLED` | Mặc định tắt. Xem [hướng dẫn demo Voucher C2](RUN_TV3_C2_DEMO.md). |

Để demo thanh toán bằng voucher, chỉ sau khi đủ điều kiện bật cả ba cổng theo quyết định tương ứng, chạy lại bằng lệnh có `--approved-inventory-pair --approved-finance-policy --approved-voucher-c2` ở phần trên. Khi C2 bật nhưng Finance Policy tắt, Checkout có voucher trả HTTP 503 `VOUCHER_FINANCE_POLICY_UNAVAILABLE`.

Cờ chỉ là thao tác bật cho demo local với dữ liệu giả, không phải bằng chứng owner đã duyệt. Kết quả CI chạy với các cờ chỉ chứng minh đường opt-in của demo local, không chứng minh môi trường khác. Đường mặc định tắt được kiểm ở `scripts/demo/gen-env.test.mjs`. Môi trường khác cần quyết định riêng.

## Luồng nghiệp vụ chính

1. Khách hàng thêm sản phẩm của hai cửa hàng vào giỏ, thanh toán COD. Đơn tách theo từng cửa hàng.
2. Mỗi người bán xử lý đơn: Xác nhận, Chuẩn bị, Sẵn sàng bàn giao, Giao cho vận chuyển, Đã giao.
3. Khách hàng đánh giá sản phẩm sau khi đơn cửa hàng ở trạng thái Đã giao.
4. Quản trị viên vào COD: xác nhận đã thu, sau đó thanh toán cho người bán. Tài chính sàn và tài chính cửa hàng cập nhật theo.

## Dừng và xóa dữ liệu

```bash
docker compose --env-file .env.demo -f docker/compose.demo.yml down
```

Thêm `-v` vào lệnh trên để xóa cả volume database. Khi tạo lại `.env.demo` bằng `node scripts/demo/gen-env.mjs --force`, phải xóa volume vì mật khẩu database đã đổi.

Clone thứ hai trên cùng máy sinh secret mới nhưng vẫn dùng tên project `hk5-demo`, nên sẽ gặp volume cũ và service báo `password authentication failed`, `up.mjs` chờ hết 4 phút. Đặt tên project riêng cho mọi lệnh của clone đó, ví dụ `COMPOSE_PROJECT_NAME=hk5-clean node scripts/demo/up.mjs ...`, và chỉ chạy một stack mỗi lúc vì cổng `5173`/`18080` dùng chung.

## Kiểm thử

```bash
cd backend && ./gradlew test
```

```bash
cd frontend && npm test
```

Test tích hợp `*PostgresIT` và `OrderEventKafkaIT` cần Docker.

E2E trên stack đang chạy (cần `npx playwright install chromium` một lần):

```bash
cd frontend && npm run e2e
```

Kiểm tra Config, Eureka, Kafka, Redis và các tình huống sự cố trên stack đang chạy (script sẽ tắt và bật lại container):

```bash
node scripts/demo/smoke-platform.mjs
```

## Giới hạn của bản demo

Bản này chỉ dùng cho demo cô lập trên máy local với tài khoản và dữ liệu giả. Chưa được duyệt cho môi trường khác.

**Khóa tài khoản không thu hồi ngay mọi quyền.**

- Khóa chặn ngay refresh, đăng nhập và phép ghi có Bearer token dưới `/api/**`.
- Access token đã phát vẫn đọc được tới khi hết hạn, tối đa 900 giây cộng 60 giây lệch đồng hồ. `GET`, `HEAD`, `OPTIONS` không hỏi Auth. Việc này gồm cả dữ liệu riêng tư như Finance, Admin, Order, Notification.
- Mở khóa không hồi sinh refresh token cũ, nhưng access token cũ chưa hết hạn lại ghi được, vì Auth chỉ so trạng thái và role, không so thời điểm phát token. `anAccessTokenFromBeforeALockIsRefusedWhileLockedAndWorksAgainAfterUnlock` ghi lại hành vi này.
- Khóa tài khoản không khóa cửa hàng, nên sản phẩm của Seller bị khóa vẫn hiển thị.

**Phạm vi đã kiểm thử cho phép ghi đang chạy khi thu hồi quyền.**

| Service | Bằng chứng |
| --- | --- |
| Cart | HTTP thật với Auth thật |
| Order, Product | HTTP thật với PostgreSQL, Auth là stub |
| Seller | Smoke trên stack |
| User, Notification | NOT_RUN |

Chưa chứng minh được request đổi thread, chạy async hoặc nhiều transaction. Chưa kiểm thử xử lý khi `closeAll` timeout hoặc trả 503. Bảng `write_fence_abort` chưa được dọn.

**Trước khi dùng ngoài local cần:** owner chốt chính sách đọc dữ liệu nhạy cảm và kiểm tra thời điểm phát token; HTTPS, ranh giới cookie, CORS và proxy; kho secret khi chạy và rotation theo từng cặp service; không dùng lại key, token trong `.env.demo`; `HK5_FINANCE_POLICY_APPROVED`, `INVENTORY_ORDER_PAIR_ENABLED` giữ mặc định tắt cho tới khi owner quyết định triển khai. Quyết định M01 ở [M01_FINANCE_DECISION.md](project-report/M01_FINANCE_DECISION.md) chỉ áp dụng cho demo local.

## Hạ tầng

| Thành phần | Vai trò | Khi thành phần này tắt |
| --- | --- | --- |
| Config Server | Cấp cấu hình dùng chung từ `backend/config-server/src/main/resources/config/`; secret vẫn nằm trong biến môi trường | Service đang chạy không ảnh hưởng; service khởi động lại dùng cấu hình cục bộ, không có địa chỉ Kafka/Redis của Docker |
| Eureka | Gateway định tuyến `lb://`; lời gọi nội bộ chọn instance theo tên service | Gateway và lời gọi nội bộ dùng tên DNS của Docker |
| Kafka | `order.placed.v1`, `seller-order.status-changed.v1`; bản ghi lỗi sau 3 lần xử lý vào `<topic>.dlt` | Đặt hàng vẫn chạy, sự kiện chờ trong outbox và gửi lại khi Kafka hoạt động |
| Redis | Cache Catalog công khai: mới 10 giây, giữ tối đa 5 phút | Catalog đọc trực tiếp nguồn |

Catalog công khai cache cả giá gốc, giá hiện hành và thông tin khuyến mãi trong cùng response. Ở luồng bình thường, thay đổi giá, tồn kho, trạng thái Store hoặc mốc sale có thể hiển thị trễ tối đa 10 giây. Khi dependency không khả dụng, cache có thể phục vụ response cũ trong tối đa 5 phút. Sort và lọc theo giá vẫn dùng giá gốc. Giỏ hàng, đặt hàng và mọi thao tác ghi không đọc cache công khai.
