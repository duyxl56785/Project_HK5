# Ownership và điều phối thay đổi

| Module/Path | Người phụ trách chính | Reviewer khi ảnh hưởng |
|---|---|---|
| backend/auth-service, user-service, api-gateway, discovery-server, config-server | TV2 Nguyễn Văn Duy | TV1 Lê Xuân Bảo |
| docker/, frontend/src/app/, frontend/src/shared/ | TV2 | TV1 |
| backend/seller-service | TV2 Nguyễn Văn Duy | TV1 |
| backend/seller-service/**/voucher, backend/seller-service/**/voucherlimit (FR-VC-05 C1) | TV3 Trần Văn Chính (implementer) | TV2 Nguyễn Văn Duy (owner/reviewer; merge authority) |
| frontend/src/features/voucher (FR-VC-05 C1), C1 Seller/Admin UI, gateway route voucher-limit | TV3 Trần Văn Chính (implementer) | TV2 Nguyễn Văn Duy (owner/reviewer) |
| backend/product-service/** (catalog, category, images, moderation) | TV2 | TV1, thêm TV5 nếu chung model/review |
| backend/product-service/** (reviews) | TV5 Nguyễn Minh Duy | TV5 và TV2 nếu đổi Product |
| backend/cart-service | TV3 Trần Văn Chính | TV3 |
| backend/order-service/** (checkout/order creation) | TV3 | TV3, TV4 nếu status/inventory |
| backend/order-service/** (fulfillment, COD) | TV4 Phạm Thế Cường | TV4, TV3 nếu đổi trạng thái chung |
| backend/order-service/** (finance, settlement) | TV5 | TV5, TV4 nếu đổi COD |
| backend/inventory-service, notification-service | TV4 | TV4 và TV3 nếu contract inventory |
| frontend/src/features/seller, catalog, product | TV2 | TV1 |
| frontend/src/features/cart, checkout, orders | TV3 | TV3, TV4 nếu fulfillment |
| frontend/src/features/fulfillment, inventory, notifications | TV4 | TV4 |
| frontend/src/features/reviews, finance | TV5 | TV5 |
| docs/QA.md, reports/ | TV5 | TV5 và TV2 khi nghiệm thu |

**Trước 01/11/2026:** TV1 Lê Xuân Bảo chốt contract Auth/JWT v1.0 và ranh giới Gateway (#23, #24, [ADR 0001](adr/0001-tv1-mvp-auth-trust-boundaries.md)), thêm Gradle wrapper và hạ tầng CSDL Auth/User (#22, #27), làm persistence Auth V2 kèm test hồi quy (#51), ghi gate S01 Store và cặp service OD-09 (#48), sửa lỗi mật khẩu chứa ký tự NUL (#96).

**Từ 01/11/2026:** TV1 bàn giao phần phát triển Auth, User, Gateway và quyền quyết định kỹ thuật cho TV2. TV1 chuyển sang review các phần TV2 làm theo bảng trên: đến 02/12/2026 có 98 lượt review trên 49 PR của TV2, gần nhất là duyệt #232 ngày 25/11. Ngày 22/11 TV1 kiểm tra bảo mật Auth/Gateway và thêm test hồi quy (#225), cập nhật README (#224), chạy thử từ clone sạch (#226). Review, quyết định và bằng chứng đã ghi tên TV1 giữ nguyên, tài liệu lịch sử không đổi nghĩa. Issue #1, #8, #14 giữ nguyên người được gán để lưu lịch sử. PR Auth hoặc Gateway do TV2 viết cần TV1 hoặc một thành viên khác review.

**Quy tắc:** Đường dẫn trên chỉ để tổ chức công việc. Mọi chỉnh sửa API, entity dùng chung, migration, trạng thái enum, router và API client phải báo trước qua Issue/PR. Không tự động coi mọi thư mục là độc quyền: business ownership quan trọng hơn đường dẫn.
