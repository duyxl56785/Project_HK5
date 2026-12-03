# Soopi: sàn thương mại điện tử nhiều người bán

Soopi là đồ án môn Công nghệ phần mềm của nhóm 5 người. Sản phẩm là một sàn thương mại điện tử: nhiều cửa hàng cùng bán trên một sàn, khách trả tiền khi nhận hàng (COD), sàn kiểm duyệt người bán, sản phẩm và đối soát tiền cho người bán.

Bản đóng băng dùng để nghiệm thu ngày 21–22/11/2026 là commit [`eaf3bf2`](https://github.com/duyxl56785/Project_HK5/commit/eaf3bf270255b80db4525f836bfae7e495dc8651). Nhánh `main` có thêm các commit sửa lỗi và tài liệu sau mốc này.

> Đây là bản đồ án chạy trên máy local với dữ liệu giả, chưa phải hệ thống dùng thật. Giới hạn cụ thể ở [cuối trang](#giới-hạn-đã-biết).

## Tầm nhìn sản phẩm

- **Vấn đề:** cửa hàng nhỏ muốn bán online nhưng không tự làm website; khách muốn mua của nhiều cửa hàng trong một lần đặt và trả tiền khi nhận hàng.
- **Giải pháp:** một sàn chung. Mỗi người bán có cửa hàng riêng. Một đơn của khách được tách thành các đơn con theo từng cửa hàng. Sàn thu tiền COD, giữ phí sàn 5% với cửa hàng thường (House Store của sàn là 0%) và trả phần còn lại cho người bán.
- **Người dùng:** khách vãng lai, khách hàng, người bán, quản trị viên. Tổng cộng 29 chức năng, đối chiếu chi tiết ở [bảng truy vết yêu cầu](docs/project-report/REQUIREMENTS_TRACEABILITY.md).

## Chức năng chính

| Người dùng | Làm được gì |
| --- | --- |
| Khách vãng lai | Xem danh mục, tìm kiếm, lọc theo giá, xem sản phẩm đang giảm giá |
| Khách hàng | Đăng ký, đăng nhập, hồ sơ và địa chỉ; giỏ hàng nhiều cửa hàng; đặt hàng COD; dùng mã giảm giá; theo dõi và hủy đơn; yêu cầu trả hàng; đánh giá sản phẩm đã nhận |
| Người bán | Đăng ký bán hàng và chờ duyệt; quản lý cửa hàng, sản phẩm, biến thể size/màu, ảnh; xử lý đơn; xử lý trả hàng; xem doanh thu; tạo mã giảm giá và đợt xả kho |
| Quản trị viên | Duyệt người bán và sản phẩm; khóa và mở tài khoản; quản lý danh mục và đánh giá; duyệt hạn mức mã giảm giá; lên lịch Flash Sale, Siêu sale; xác nhận thu COD và đối soát tiền cho người bán |

## Kiến trúc

```mermaid
flowchart TB
    B[Trình duyệt] --> N[Nginx: giao diện React]
    N -->|/api| GW[API Gateway]
    GW --> AUTH[auth-service]
    GW --> USER[user-service]
    GW --> SELLER[seller-service]
    GW --> PRODUCT[product-service]
    GW --> CART[cart-service]
    GW --> INV[inventory-service]
    GW --> ORDER[order-service]
    GW --> NOTI[notification-service]
    GW -.-> EUREKA[Eureka]
    AUTH & USER & SELLER & PRODUCT & CART & INV & ORDER & NOTI -.-> CFG[Config Server]
    ORDER -->|outbox| KAFKA[(Kafka)]
    KAFKA --> NOTI
    KAFKA --> PRODUCT
    PRODUCT --> REDIS[(Redis: cache danh mục)]
    AUTH & USER & SELLER & PRODUCT & CART & INV & ORDER & NOTI --> PG[(PostgreSQL: mỗi service một database)]
```

Các quyết định thiết kế chính:

- **Microservices, mỗi service một database.** Không có khóa ngoại xuyên database; service gọi nhau qua HTTP nội bộ khi cần trả lời ngay, và qua sự kiện Kafka cho việc chạy sau.
- **Transactional outbox.** Sự kiện được ghi cùng transaction với dữ liệu, rồi mới gửi lên Kafka, nên không mất sự kiện khi service dừng giữa chừng.
- **Chống trùng và ghi đè.** Đặt hàng và trả hàng dùng `Idempotency-Key`; các thao tác sửa dùng `expectedVersion` (khóa lạc quan); thu COD và đối soát khóa dòng dữ liệu.
- **Mỗi service tự kiểm tra quyền.** Gateway kiểm tra JWT, Origin và header chống CSRF, nhưng service không tin gateway hoàn toàn. Không ai tự đăng ký làm ADMIN được.

Chi tiết: [ARCHITECTURE.md](docs/ARCHITECTURE.md), [CONTRACTS.md](docs/CONTRACTS.md), [ADR 0001](docs/adr/0001-tv1-mvp-auth-trust-boundaries.md).

## Công nghệ

| Phần | Công nghệ |
| --- | --- |
| Backend | Java 21, Spring Boot 3.3, Spring Cloud Gateway, Eureka, Config Server, Gradle nhiều module |
| Frontend | React 19, TypeScript, Vite; Nginx phục vụ bản build |
| Dữ liệu | PostgreSQL 16 và Flyway, Kafka, Redis |
| Triển khai | Docker Compose, Docker secrets |
| Kiểm thử | JUnit, Testcontainers, Playwright, GitHub Actions |

## Chạy trên máy

Cần **Docker Desktop**, **JDK 21** và **Node.js 22** trở lên. Trên Windows nên bật `git config --global core.longpaths true` trước khi clone.

```bash
git clone https://github.com/duyxl56785/Project_HK5.git
cd Project_HK5
node scripts/demo/up.mjs
```

Script tự tạo `.env.demo` với mật khẩu ngẫu nhiên, build, chạy Docker Compose và nạp dữ liệu mẫu. Khi script báo sẵn sàng, mở <http://localhost:5173>. Chạy không kèm cờ thì stack vẫn chạy, nạp dữ liệu mẫu và xem hàng được, nhưng Checkout bị từ chối. Đây là mặc định an toàn có chủ đích.

Chỉ thêm các cờ `--approved-...` khi đã có phê duyệt tương ứng (xem bảng tình trạng phê duyệt ở [docs/RUN_LOCAL.md](docs/RUN_LOCAL.md)), và chỉ cho demo local cô lập với dữ liệu giả:

```bash
# Finance chờ TV4, TV5 ký; Inventory chờ TV3 duyệt. Cờ chỉ bật cổng trên máy, không thay cho phê duyệt.
node scripts/demo/up.mjs --approved-inventory-pair --approved-finance-policy
```

- Thanh toán bằng mã giảm giá cần thêm `--approved-voucher-c2` cùng hai cờ trên.
- Dừng: `docker compose --env-file .env.demo -f docker/compose.demo.yml stop`. Thêm `down -v` sẽ **xóa toàn bộ dữ liệu**.

Hướng dẫn đầy đủ, các lỗi hay gặp và cách sửa: [docs/RUN_LOCAL.md](docs/RUN_LOCAL.md).

### Tài khoản mẫu

| Vai trò | Email | Mật khẩu |
| --- | --- | --- |
| Quản trị viên | `admin@hk5.local` | `ADMIN_BOOTSTRAP_PASSWORD` trong `.env.demo` |
| Người bán | `seller1@hk5.local`, `seller2@hk5.local`, `seller3@hk5.local` | `SEED_PASSWORD` trong `.env.demo` |
| Khách hàng | `customer@hk5.local` | `SEED_PASSWORD` trong `.env.demo` |

Không commit `.env.demo`, thư mục `docker/secrets/`, token hay mật khẩu.

## Kiểm thử

| Loại kiểm thử | Kết quả | Bằng chứng |
| --- | --- | --- |
| Backend, kiểm thử từng phần | 1.169 đạt, 16 bỏ qua | [Issue #222](https://github.com/duyxl56785/Project_HK5/issues/222) |
| Backend, chạy với PostgreSQL thật | 528 đạt | [Issue #222](https://github.com/duyxl56785/Project_HK5/issues/222) |
| Frontend, kiểm thử từng phần | 187 đạt | [Run #44746995567](https://github.com/duyxl56785/Project_HK5/actions/runs/44746995567) |
| Toàn luồng trên trình duyệt (E2E) | 24 đạt khi tắt mã giảm giá, 25 đạt khi bật | [Run #44746995567](https://github.com/duyxl56785/Project_HK5/actions/runs/44746995567) |
| Script hỗ trợ demo | 21 đạt | [Issue #222](https://github.com/duyxl56785/Project_HK5/issues/222) |
| Nghiệm thu UAT trên bản đóng băng | 37 ca: 34 đạt, 1 đạt một phần, 2 bị chặn, 0 lỗi | [Biên bản #158](https://github.com/duyxl56785/Project_HK5/issues/158#issuecomment-7075353935) |
| Hiệu năng khi đông người dùng | Chưa chạy | — |

Ca đạt một phần là Flash Sale chưa chạy được trong đúng khung giờ. Hai ca bị chặn là hai tình huống lỗi mạng giữa các service (UAT-16, UAT-17), chưa có công cụ chạy. Kế hoạch và quy ước ghi kết quả ở [docs/QA.md](docs/QA.md).

Chạy lại trên máy, mỗi lệnh chạy từ thư mục gốc của repo. Docker phải đang chạy vì một số test dùng Testcontainers. `integrationTest` chạy các test với PostgreSQL thật. `npm run e2e` cần stack demo đang chạy.

Bash (Linux, macOS, Git Bash):

```bash
(cd backend && ./gradlew test integrationTest)
(cd frontend && npm test)
(cd frontend && npm run e2e)
```

PowerShell (Windows):

```powershell
Push-Location backend; .\gradlew.bat test integrationTest; Pop-Location
Push-Location frontend; npm test; Pop-Location
Push-Location frontend; npm run e2e; Pop-Location
```

## Nhóm và phân công

| Thành viên | GitHub | Phụ trách |
| --- | --- | --- |
| TV1 Lê Xuân Bảo | `lexuanbao258-collab` | Thiết kế Auth, Gateway và ranh giới bảo mật ban đầu; từ 01/11 review hỗ trợ PR của TV2 khi được nhờ; kiểm tra bảo mật Auth/Gateway và chạy thử từ clone sạch ngày 22/11 |
| TV2 Nguyễn Văn Duy | `duyxl56785` | Người bán, cửa hàng, sản phẩm, danh mục, duyệt sản phẩm; hạ tầng Docker, Gateway, Eureka, Config; khung giao diện; nhận phần Auth/User từ 01/11; tích hợp |
| TV3 Trần Văn Chính | `tranvanchinhbg2006-alt` | Giỏ hàng, đặt hàng, trả hàng phía khách; mã giảm giá và khuyến mãi |
| TV4 Phạm Thế Cường | `phamthecuong2022006-alt` | Kho, xử lý đơn, COD, thông báo |
| TV5 Nguyễn Minh Duy | `nguyenminhduy090-alt` | Đánh giá sản phẩm, tài chính và đối soát; QA, nghiệm thu, báo cáo |

Ai sở hữu và ai review từng phần: [docs/OWNERSHIP.md](docs/OWNERSHIP.md).

## Quy trình làm việc trên GitHub

1. Mỗi việc là một Issue, có người được giao và tiêu chí hoàn thành.
2. Tạo nhánh riêng từ `main`, không push thẳng vào `main`.
3. Mở Pull Request theo [mẫu PR](.github/PULL_REQUEST_TEMPLATE.md), ghi `Refs #<issue>` và kết quả kiểm thử.
4. Ít nhất một thành viên khác review; người sở hữu phần bị ảnh hưởng phải duyệt.
5. GitHub Actions chạy kiểm thử backend, frontend và E2E trước khi merge.

Quy định chi tiết: [CONTRIBUTING.md](CONTRIBUTING.md), [DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Giới hạn đã biết

- Chỉ có thanh toán COD; chưa có thanh toán online, đơn vị vận chuyển thật hay xác thực danh tính.
- Chưa đo hiệu năng khi nhiều người dùng cùng lúc.
- Trả hàng chưa tự hoàn tiền và chưa tự cộng lại kho.
- Tài khoản bị khóa vẫn đọc được dữ liệu bằng access token cũ tới khi token hết hạn (tối đa 15 phút); mọi thao tác ghi bị chặn ngay.
- Muốn chạy ngoài máy local cần thêm HTTPS, kho lưu secret và rà soát lại CORS, cookie, proxy. Chi tiết ở [RUN_LOCAL.md](docs/RUN_LOCAL.md#giới-hạn-của-bản-demo).
