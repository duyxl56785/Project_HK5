# Phần báo cáo TV5 về Review Finance và kiểm thử Soopi

## Checkpoint GitHub mới nhất — 02/12/2026

**Nguồn kiểm tra:** `origin/main` tại `90eb7d906a07725a2f0abfdf59aa2e9e0c3721fb` (merge PR #227). Frozen SHA dùng cho Final UAT vẫn là `eaf3bf270255b80db4525f836bfae7e495dc8651`; không đồng nhất hai mốc. Sau freeze, `main` đã nhận các PR #224, #225, #228, #229, #230, #231, #232, #233 và #234; PR #227 cập nhật tài liệu TV5. Những thay đổi sau freeze không được bao phủ tự động bởi Final UAT trên `eaf3bf2`, và checkpoint này không tuyên bố đã có lượt Final UAT mới trên `main` hiện tại.

### Trạng thái Issue tại thời điểm kiểm tra

| Issue | Trạng thái GitHub | Checklist hiện tại | Kết luận TV5 |
|---|---|---:|---|
| [#5 — Review, Finance, QA](https://github.com/duyxl56785/Project_HK5/issues/5) | OPEN / PARTIAL | 141/219 | F15/F16 production chưa đủ bằng chứng về buyer/order eligibility, Admin moderation/public aggregate, COD authority, atomic settlement, Store-scoped Finance và bốn nhóm doanh thu. Không tick thêm mục ghép. |
| [#12 — QA/Contract integration](https://github.com/duyxl56785/Project_HK5/issues/12) | OPEN | 48/75 | Còn 27 mục; API/DB/Store isolation, owner/consumer contracts và live integration cần receipt/approval đúng phạm vi. |
| [#18 — E2E/UAT release](https://github.com/duyxl56785/Project_HK5/issues/18) | OPEN | 1/4 | Final UAT trên frozen SHA: 34 PASS, 1 PARTIAL (PROMO-02), 2 BLOCKED (UAT-16/17), 0 FAIL; chưa phải Final QA sign-off. |
| [#157 — Return/Finance follow-up](https://github.com/duyxl56785/Project_HK5/issues/157) | OPEN | 5/6 | Mục còn lại phụ thuộc rà soát/đóng #5 và #12; chưa đủ điều kiện đóng hai Issue này. |
| [#162 — Báo cáo và bản nộp](https://github.com/duyxl56785/Project_HK5/issues/162) | OPEN | 5/9 | Còn đối chiếu file Word chính thức, hoàn thiện report/deck cuối và đóng #18 khi đủ điều kiện. |

Số checklist là số checkbox trong nội dung Issue tại thời điểm kiểm tra, không phải số test PASS. Final UAT result và evidence intake vẫn gắn frozen SHA `eaf3bf2`: TV2 báo 34 PASS / 1 PARTIAL / 2 BLOCKED / 0 FAIL; TV5 đã kiểm 37/37 case manifests và 98/98 checksum tại PR #221. PROMO-02 Flash Sale trong khung giờ vẫn NOT_RUN; UAT-16/17 UNKNOWN vẫn BLOCKED; RET-05 exactly-once restock chưa có acceptance. Máy vật lý thứ hai chưa có receipt.

### Báo cáo, ảnh và review còn chờ

- TV2 cho biết đã chèn ảnh 6.1–6.8 vào `Bao_cao_Smart_ECommerce_ban_nop.docx` và giữ ngoài repository. TV5 chưa nhận được byte DOCX/ảnh gốc để kiểm tra trực tiếp nội dung, caption, thứ tự hình, actor/viewport và SHA256; trạng thái của TV5 là **NOT VERIFIED**, không phải PASS.
- `reports/submission/Bao_cao_Soopi_TV5_DRAFT_2026-11-14.docx` và `reports/submission/Soopi_TV5_notes_DRAFT_2026-11-14.pptx` vẫn là DRAFT. Không đổi tên hoặc mô tả chúng thành bản nộp chính thức. Speaker notes cần được kiểm tra trực tiếp trong PowerPoint trước khi nộp.
- Ảnh bổ sung B.1–B.5 trong phiếu `TV5_APPENDIX_B_CAPTURE_SHEET.md` vẫn NOT_RUN. Đây là bộ ảnh phụ lục riêng, không được đánh đồng với Hình 6.1–6.8 mà TV2 nói đã chèn vào DOCX ngoài repo.
- PR [#235](https://github.com/duyxl56785/Project_HK5/pull/235) về README vẫn OPEN. TV5 đã ghi `CHANGES_REQUESTED` tại head `cd126ab`: góp ý lệnh Windows đã được sửa, nhưng mô tả phí còn phải phân biệt cửa hàng thường 5% và House Store 0%. README thuộc luồng của TV2; TV5 không sửa branch owner.
- Finance production vẫn `NOT_APPROVED`; không bật `HK5_FINANCE_POLICY_APPROVED` hoặc `HK5_VOUCHER_C2_ENABLED` từ tài liệu này. Các runtime gate chỉ thay đổi theo quyết định của owner trong môi trường demo được phép.

**Kết luận tại 02/12:** phần đối chiếu trạng thái và chuẩn bị nội dung TV5 có thể tiếp tục ở mức tài liệu; không có căn cứ để tự ký Final QA, đóng #5/#12/#18/#157/#162, hoặc thay thế DOCX/ảnh gốc đang do TV2 giữ. Các mục còn thiếu phải chờ owner cung cấp file/receipt và các gate runtime tương ứng.

## Checkpoint GitHub mới nhất — 21/11/2026

PR #220 đã merge sau PR #218; TV2 xác nhận Frozen SHA `eaf3bf270255b80db4525f836bfae7e495dc8651`, thay thế freeze cũ `950279e`, lúc 20:44 ngày 20/11/2026 (+07). Post-merge CI [run `44746995567`](https://github.com/duyxl56785/Project_HK5/actions/runs/44746995567): Frontend, E2E C2 OFF và E2E C2 ON đều SUCCESS trên đúng Frozen SHA. PR #220 chỉ đổi frontend helper text và DOM test, không đổi backend/docker/workflow/runtime flags. Backend readiness [run `44493061575`](https://github.com/duyxl56785/Project_HK5/actions/runs/44493061575) gắn `cee7c87`; TV2 xác nhận áp dụng cho Frozen SHA vì `backend/` không đổi từ đó đến `eaf3bf2`.

PR #217 đã MERGED vào branch #216 tại `8cb67b6c364819d70e8f21da6af745ad3ee2fac9`; TV5 và TV2 đã APPROVED đúng HEAD. PR #216 đã MERGED vào `main` tại `dafb95f` ngày 22/11; đây là merge tài liệu/evidence, không phải nghiệm thu Final UAT.

TV2 công bố Final UAT trên Frozen SHA `eaf3bf270255b80db4525f836bfae7e495dc8651`: **34 PASS, 1 PARTIAL (PROMO-02), 2 BLOCKED (UAT-16/17), 0 FAIL; không có P0/P1** ([kết quả #158](https://github.com/duyxl56785/Project_HK5/issues/158#issuecomment-7075353935)). TV5 đã kiểm tra bộ receipt PR #221: 99 file, 37 case manifests, 98 checksum; tất cả checksum, frozen SHA, case status, artifact path, size và SHA256 khớp. PROMO-02 chỉ PASS phần Super Sale trong khung; Flash Sale trong khung 22:00–24:00 ngày 21/11 là NOT_RUN vì Docker đã tắt. UAT-16/17 vẫn BLOCKED do thiếu runner/provider receipt/approval; RET-05 exactly-once restock chưa triển khai. TV2 xác nhận ảnh 6.1–6.8 đã chụp và chèn vào DOCX chính thức, giữ ngoài repository. C2/Finance flags được bật chỉ trong stack UAT local theo quyền TV2; Finance production `NOT_APPROVED`. Đây không phải nghiệm thu production.

## Cập nhật kiểm chứng 19/11/2026 — PR #211/#212 đã merge, gate Final UAT

PR #211 Voucher C2 ở exact HEAD `4f3152bc2188511a26e2b41f64fc94c6f31968ba` đã được TV2, TV4 và TV5 formal `APPROVED`; finding MD21 được khắc phục bằng migration V10 trigger PostgreSQL bảo vệ `voucher_snapshot` sau INSERT và regression PostgreSQL. Thread review MD21 đã resolve. Merge commit #211 là `cee7c87d1c7437fc5ed0009405fd2d0fc394bfb2`.

TV5 so sánh nhánh và tạo ứng viên tích hợp trong worktree riêng từ `main@4471256` + PR #211. Git merge tự động, không có conflict. Trên cây tích hợp tạm, lệnh `:cart-service:test :inventory-service:test :order-service:test :product-service:test :seller-service:test --rerun-tasks` chạy lại toàn bộ 28 Gradle actions; 72 XML suites có **1.104 tests PASS, 0 fail/error/skip**. Frontend có **185/185 unit PASS**, `npm run typecheck` PASS, `npm run build` PASS và `git diff --check` PASS. Đây là unit/test-task preflight trên cây tích hợp local, không phải PostgreSQL integration, hosted CI, frozen SHA hay Final UAT.

CI của PR #211 trên exact PR HEAD: Backend readiness báo PostgreSQL Order **156/156 PASS, 0 skipped**; frontend/E2E **24 passed, 1 skipped**, trong đó `voucher-c2.spec.ts` không chạy vì cấu hình C2 OFF. TV2 đã đổi base PR #212 sang `main` sau khi #211 merge. Retarget run `44496245054` SUCCESS 3 jobs nhưng log checkout ghi synthetic merge ref `90a09ea` trên nền PR #211 `4f3152b`, không phải `main@cee7c87d`; vì vậy chỉ là CI của merge ref cũ, không dùng làm CI main sau tích hợp. TV2 formal APPROVED đúng HEAD `3483486acd375e2c45616974ab333d2b850b9771` lúc `2026-11-19T10:04:12Z`; PR #212 MERGED lúc `2026-11-19T10:05:23Z` tại `4b5bcb4ceb5a6a636e4c943db2d41c8a4c1bb14f`.

Post-merge push CI đúng `main@4b5bcb4` là [run `44502375038`](https://github.com/duyxl56785/Project_HK5/actions/runs/44502375038), event `push`, workflow Frontend and E2E, attempt 2 `SUCCESS` trên exact merge SHA. Attempt 1: frontend SUCCESS, E2E C2 OFF 24/24, nhưng C2 ON dừng ở bước `up.mjs` trước Playwright do Gradle Plugin Portal không resolve được dependency (lỗi tải dependency). TV2 rerun job lỗi; attempt 2 có frontend typecheck/unit/build SUCCESS, E2E C2 OFF **24/24, 0 skip**, C2 ON **25/25, 0 skip** gồm `voucher-c2.spec.ts` PASS; smoke `FAILS=0`. Backend readiness không được trigger bởi push #212 vì PR này chỉ đổi frontend/workflow; Backend readiness gần nhất `44493061575` vẫn gắn `cee7c87` sau merge #211. PR #215 sau đó được TV5 APPROVED đúng HEAD `be8aa539` và merge squash vào main tại `1b652751c76e5558d76d0f1b9037c275cef3ba34` ngày 20/11; PR chỉ cập nhật hai decision records, không thay source/runtime. Workflow `frontend-e2e.yml` chỉ trigger theo frontend/backend/docker/scripts/demo/workflow paths; `backend-readiness.yml` chỉ trigger theo backend/docker/workflow paths. `git diff 4b5bcb4..1b652751` chỉ có `M01_FINANCE_DECISION.md` và `M01_VOUCHER_C2_DECISION.md`, không đổi code/workflow paths. Main hiện tại `1b65275` **chưa được TV2 xác nhận frozen**; TV2 cần xác nhận bằng văn bản run `44502375038` bao phủ code frozen nếu freeze đúng SHA này. Nếu freeze SHA khác có delta code/workflow, cần CI phù hợp. Theo lịch TV2, freeze trước 18:00 ngày 20/11/2026 và Final UAT ngày 21/11. Final UAT hiện `NOT RUN`; chưa có clean-stack receipt, clean-clone receipt hoặc ảnh Hình 6.1–6.8 trên frozen SHA.

**Finance/C2 theo quyết định có thẩm quyền:** `docs/project-report/M01_FINANCE_DECISION.md` xác nhận MD01–MD11 đã chọn, áp dụng cho bản nộp và demo local: phí 5%, HALF_UP về đồng/scale 0, người quyết định `duyxl56785`; chỉ opt-in `HK5_FINANCE_POLICY_APPROVED` trong `.env.demo` local, mặc định `application.yml` vẫn OFF và không có phê duyệt production. M01 C2 chi tiết ở [`docs/project-report/M01_VOUCHER_C2_DECISION.md`](M01_VOUCHER_C2_DECISION.md), MD23 quy định cờ C2 riêng, default OFF. TV2 ngày 18/11 đặt bốn điều kiện bật C2 trong demo/UAT: #211/#212 merge, TV5 approve phần tiền #211, CI trên Frozen SHA có `voucher-c2.spec.ts` PASS không skip, và không còn P0 C2. Ba điều kiện đầu đã đạt (merge, TV5 approval tại exact HEAD `4f3152b`, CI run `44746995567` trên Frozen SHA `eaf3bf2`); P0 triage vẫn cần xác nhận trước khi opt-in. PR #215 đã merge tại `1b652751`; decision records hiện ghi rõ trạng thái chữ ký/triển khai và lịch freeze. **Production Finance vẫn NOT_APPROVED; runtime flags thực tế vẫn NOT_VERIFIED.**

Checklist thao tác 37 case được tách tại [TV5_FINAL_UAT_EXECUTION_CHECKLIST_20261121.md](../../tests/TV5_FINAL_UAT_EXECUTION_CHECKLIST_20261121.md); quy tắc nhận manifest/receipt và owner mapping tại [TV5_FINAL_UAT_EVIDENCE_INTAKE_20261121.md](../../tests/TV5_FINAL_UAT_EVIDENCE_INTAKE_20261121.md). Các tài liệu này là kế hoạch và biểu mẫu, không phải bằng chứng Final UAT.

**Giới hạn hồ sơ:** file M01 Voucher C2 thực tế nằm tại [`docs/project-report/M01_VOUCHER_C2_DECISION.md`](M01_VOUCHER_C2_DECISION.md), không phải `docs/M01_VOUCHER_C2_DECISION.md`. PR #215 đã cập nhật decision records và được merge tại `1b652751`; MD13–MD25 không bị thay đổi. Báo cáo Word chính thức `Bao_cao_Smart_ECommerce_ban_nop.docx` và ảnh 6.1–6.8 chưa có trong repository; TV2 xác nhận đã chèn ảnh vào DOCX và đang giữ cả bộ ngoài repo. TV5 không thay thế bằng DOCX draft của mình. Draft Word/PPTX 14/11 tiếp tục là nguồn nội dung, không phải bản nộp cuối.

---

**Cập nhật kiểm chứng 10/11/2026:** GitHub main `e61bbac2b2b8599384e0e035b89058a188e318ec` đã nhận #179/#182/#183/#184/#185/#186/#187/#188/#189. TV5 chạy trên đúng main: 29 PostgreSQL/MockMvc + 5 unit PASS; sau đó thêm assertion chỉ trong test, chạy lại 29 + 5 PASS tại commit [`6d45172`](https://github.com/duyxl56785/Project_HK5/commit/6d4517210ec92958931f046674e008f10fa9146e) với [raw XML/log/SHA256](../../reports/minh-chung-kiem-thu/tv5-return-finance-e61bbac-20261110/) và [ma trận RET-01..06](../../tests/TV5_RETURN_ACCEPTANCE_20261110.md). Hai lượt này là hai snapshot riêng, không cộng thành release total. #187 có [review APPROVED scoped](https://github.com/duyxl56785/Project_HK5/pull/187#pullrequestreview-5835076508). **Final UAT hai Store, UNKNOWN và Finance production chưa PASS**; B.1–B.5 là phiếu chụp chờ ảnh thật.

**Quyết định TV2 ngày 10/11 khi đóng [#154](https://github.com/duyxl56785/Project_HK5/issues/154#issuecomment-6757433313):** hai ca UNKNOWN giữ `BLOCKED_DESIGN` cho W5, không chạy live fixture khi thiếu gate. TV2 cũng xác nhận Inventory UI #169/#190 là backlog sau nộp trong [review #192](https://github.com/duyxl56785/Project_HK5/pull/192#pullrequestreview-5844015364), không thuộc phạm vi merge release hiện tại. Đây là quyết định về phạm vi, không phải kết quả CI, quyền chạy fixture hay final UAT PASS.

Nguyễn Minh Duy phụ trách F15 Product Review, F16 Finance, kiểm thử tích hợp và đối chiếu bằng chứng của nhóm. Phần nội dung này dùng cho báo cáo bản nộp và phần thuyết trình TV5. Kiểm chứng hiện có hỗ trợ các chức năng và trường hợp được nêu cụ thể; hệ thống vẫn chưa đạt final UAT vì Return RECEIVED → Inventory INCREASE, UNKNOWN và các gate live/production chưa đủ điều kiện.

## 1 Vai trò và phạm vi đóng góp

TV5 xây dựng quy tắc Review/Finance, đối chiếu API và sự kiện với các miền Order, Product và Inventory; viết regression cho tình huống sai quyền, gọi lặp, sai trạng thái và tranh chấp settlement. Các thay đổi shared được bàn giao owner review. TV5 cũng thực hiện formal review, phân loại lỗi, lưu raw JUnit/log/ảnh và gắn mỗi kết quả với Git SHA. Từ 01/11/2026, TV2 tiếp nhận Auth/Gateway/frontend chung từ TV1; các tên TV1 trong lịch sử được giữ để bảo toàn nguồn.

## 2 F15 Product Review

F15 cho phép người mua đánh giá sản phẩm đủ điều kiện từ đơn đã giao, kiểm tra rating 1–5, ngăn review trùng và hỗ trợ Admin ẩn/hiện. Khi ẩn, review không được tính vào tổng hợp công khai. Kiểm tra ở backend là căn cứ quyền truy cập; UI chỉ hỗ trợ thao tác. R06 bổ sung giới hạn comment theo UTF-16 và bảo toàn khả năng quản trị comment legacy. Input được render như văn bản; kiểm thử XSS phải phân biệt DOM/unit với hành vi trên stack thật.

Bằng chứng hẹp đã công bố: trên main `c1ac4d4e5dd450d5d3fc3d6a8267cb5b45f32d48`, ReviewCommentLimitTest 2 PASS và ReviewCommentMigrationPostgresTest 1 PASS ([XML](../../reports/minh-chung-kiem-thu/issue18-main-c1ac-r06/)). Trên Soopi source `6418d8a8ca9ae7a70c7fbf8a2fbeb4007d463839`, suite F15 có 18 unit PASS, gồm 16 rules và 2 R06. Các lượt này không chứng minh toàn bộ luồng Review hai Store trên main hiện hành; kết luận live cần receipt buyer/order/product, quyền Admin và aggregate trước/sau.

## 3 F16 Finance

F16 ghi nhận gross, commission và seller net từ snapshot của đơn cửa hàng. Phí thông thường là 5%; House 0% chỉ trong phạm vi policy được duyệt. Tiền dùng BigDecimal và quy tắc làm tròn của contract; không lấy giá hay tỷ lệ mới để sửa snapshot đơn cũ. Settlement yêu cầu trạng thái Order/COD hợp lệ, chống thực hiện lặp và kiểm quyền theo Store. Bốn nhóm doanh thu và House operation cần đối chiếu bản policy áp dụng, không suy production approval từ unit arithmetic.

Return MVP được TV2 chốt ở [Issue155](https://github.com/duyxl56785/Project_HK5/issues/155#issuecomment-6650087223): buyer trả nguyên SellerOrder DELIVERED COD chưa settled trong 7 ngày UTC; REQUESTED/APPROVED/RECEIVED chặn settlement, REJECTED bỏ chặn. collectCod vẫn được phép khi tiền thực tế đã thu. Tạo Return và settle khóa cùng SellerOrder trong transaction. Không tự refund/reversal hoặc RELEASE hàng đã CONSUME.

Trên main **618f9ea8f723d607454397012cd5613ca199f660**, FulfillmentPostgres16IT có **20 PASS/0 FAIL/0 SKIP**, gồm concurrent Return–settlement, pending/received block và rejected unblock. [JUnit XML và SHA256](../../reports/minh-chung-kiem-thu/tv5-main-return-settlement-20261107/) là receipt gốc; lần chạy đó không giữ raw console log. Đây là HTTP MockMvc + PostgreSQL Testcontainers với provider/Store mocks, không phải live Gateway, refund hay Finance production. Source không đổi trong phiên tiếp tục nên không chạy lại test chỉ để tạo số liệu mới.

## 4 QA và integration testing

Ma trận QA tách unit, PostgreSQL/Kafka integration, HTTP MockMvc, browser mock và live E2E. Mỗi evidence có command, môi trường, full source SHA, kết quả và manifest. Một suite xanh không tự khép finding ngoài assertion của suite; ví dụ PR182 có 22 PG PASS nhưng V7 vẫn cho receipt rỗng qua SQL. PR185 có full ordered E2E PASS nhưng spec wrong-role chưa có fixture độc lập. Final UAT chỉ chạy khi các dependency và quyền thực thi từng fixture đủ; không cộng kết quả khác SHA thành tổng release.

## 5 Security regression

Các ca cần bảo vệ gồm JWT sai/hết hạn, session revoke, Customer/Seller/Admin RBAC, Store isolation, moderation và input validation. Soopi live smoke trên stack giả đã kiểm invalid JWT401, JWT hết hạn ký đúng401, Customer Admin403, duplicate registration409, XSS query không thực thi và Cart quantity validation400. Đây là scope của source6418d8a, không thay nghiệm thu current authority mọi endpoint hay production rate limiting. PR184 demo register-limit đã có scoped TV5 approval tại HEAD528180e; giữ nguyên nếu source không đổi. Không thực hiện brute force hoặc UNKNOWN ngoài gate.

## 6 Formal reviews và phối hợp

| PR | Kết quả TV5 đã có | Giới hạn và owner tiếp theo |
|---|---|---|
| 179 | Tool TV5, source fixes849e2f4/6418d8a và evidence2a2c4e4 đã push | MERGED; evidence tool không chứng minh final UAT |
| 182 | COMMENTED c187e5b; 12 unit +22 PG PASS trong lượt trước | MERGED; main `e61bbac` có Return code, [29 PG + 5 unit preflight riêng](../../tests/TV5_RETURN_ACCEPTANCE_20261110.md) |
| 183 | APPROVED scoped c7defdc | MERGED; UI live hai Store chưa nghiệm thu |
| 184 | APPROVED scoped528180e | MERGED; không suy production approval từ demo |
| 185 | COMMENTED e0eb9aa trong lượt cũ | MERGED; full live UAT/UNKNOWN vẫn chờ gate riêng |
| 186 | Main Return PG evidence d83b974, docs2d13167 | MERGED; XML/hash20tests lịch sử là preflight, không phải UAT |

## 7 Lỗi TV5 đã phát hiện và sửa

Soopi có các lỗi start race, RUNNING mồ côi/reload, skipped-as-PASS, download404, exec exception chưa finalize, ảnh ZIP lệch manifest, dashboard tràn ngang375px và selector trùng sau restore. Regression ban đầu 5 FAIL được giữ; sau sửa bộ runner15 PASS. Mobile có ảnh RED và GREEN. Backend ECONNREFUSED được phân loại lỗi môi trường khi không có listener; khởi động stack riêng khôi phục GET200. Không nhận lỗi môi trường là lỗi Auth business. [Báo cáo và từng bug](https://github.com/duyxl56785/Project_HK5/blob/2a2c4e4/reports/SOOPI_AUDIT_2026-11-06.md) chứa loại, owner và expected/actual.

## 8 Soopi TV5 QA Tester

Công cụ nằm ở `tools/tv5-qa-tester`, bind127.0.0.1:4318, nhận suite ID qua allowlist, không cho HTTP truyền shell command. Dashboard có tiếng Việt, PASS/FAIL/SKIP/BLOCKED/NOT_RUN/CANCELLED/INTERRUPTED, thời gian/full SHA, diagnostics tách suspected và verified cause, screenshot/raw log, exportHTML/JSON/CSV/ZIP. Windows cancel dùng taskkill chỉ cây PID vừa spawn. Evidence có thư mục run riêng và SHA256, không sửa raw log để làm xanh. Smoke cuối source6418: WEBSITE4 +QA-UI3 PASS; Run All Safe riêng316 unit PASS; ZIP16 entry hash khớp. Không gọi316 là số test release.

## 9 Hướng dẫn demo

Website và tester là hai tiến trình riêng. Dựng stack dữ liệu giả theo [RUN_LOCAL](../RUN_LOCAL.md), chọn Compose project riêng, kiểm port/volume trước chạy. M01 Finance policy MD01–MD11 được duyệt cho demo local/bản nộp nhưng `HK5_FINANCE_POLICY_APPROVED` vẫn mặc định OFF; chỉ TV2 mới opt-in trong `.env.demo` theo phạm vi M01. Inventory/C2 cũng mặc định OFF cho tới khi có quyết định runtime riêng. Không sao chép lệnh opt-in thành quyền chạy. Với #179: vào tools/tv5-qa-tester, npm ci, npm run build, npm run dev; mở127.0.0.1:4318. WEBSITE-SMOKE cần website localhost5173 đã chạy. Không dùng down-v, force reset secret hoặc tái sử dụng volume nhóm để chữa lỗi kết nối. Xem [README tool tại PR179](https://github.com/duyxl56785/Project_HK5/blob/2a2c4e4/tools/tv5-qa-tester/README.md).

## 10 Tự đánh giá phần TV5

Đóng góp có thể kiểm chứng của em là nối yêu cầu nghiệp vụ với regression và evidence, phát hiện sai lệch mà CI tổng chưa chứng minh, và bàn giao đúng owner. Điểm cần hoàn thiện là integration Seller Return/restock, hai fixture UNKNOWN, ảnh nghiệm thu cuối và đối chiếu số liệu trên report/deck sau UAT. Em giữ các kết quả PARTIAL/BLOCKED công khai thay vì ghi toàn bộ hệ thống PASS. Chưa có rubric để quy đổi phần đóng góp thành điểm số; phần này không tự chấm điểm hoặc ký thay người duyệt.

## 11 Các trường còn chờ final UAT

| Trường bản nộp | Điều kiện điền |
|---|---|
| Final run SHA và CI URLs | Frozen SHA `eaf3bf270255b80db4525f836bfae7e495dc8651`; Frontend/E2E CI [44746995567](https://github.com/duyxl56785/Project_HK5/actions/runs/44746995567); Backend readiness [44493061575](https://github.com/duyxl56785/Project_HK5/actions/runs/44493061575). Final UAT receipt [PR #221](https://github.com/duyxl56785/Project_HK5/pull/221), result [#158](https://github.com/duyxl56785/Project_HK5/issues/158#issuecomment-7075353935). TV1 clean-clone trên máy độc lập khác vẫn chưa có; chỉ có clone độc lập trên cùng máy TV1, xem PR #226. |
| Ngày/môi trường/actor/seed | Receipt của project cô lập thực chạy, không lấy từ rehearsal |
| Tổng test nghiệm thu | Chỉ một release run với denominator và skip/block giải thích |
| Kết quả UNKNOWN | Actual immutable tuple/waiver, provider COMMIT/stock receipt, runner/stop và quyền chạy từng ca |
| Ảnh B.1–B.5 cuối | Chụp màn hình thật gắn case/run/SHA, che credential/PII |
| Kết luận và chữ ký | TV5/owners xác nhận sau evidence; không suy từ20PG |

## 12 Đối chiếu 23 slide hiện có

Đã đọc XML toàn bộ 23 slide của deck Soopi cung cấp ngoài repo, không suy layout từ text. Deck đang mô tả đề tài/kế hoạch/kiến trúc/UI, chưa chứa một phần nghiệm thu TV5 hoàn chỉnh. Bản nháp TV5 cập nhật tại `reports/submission/Soopi_TV5_notes_DRAFT_2026-11-14.pptx` có lời trình bày TV5; 23 slide đã được render, nhưng chưa được người nộp mở trong PowerPoint để kiểm font/notes. Đây chưa phải deck cuối.

| Slide | Nội dung TV5 chuẩn bị để đưa vào lời trình bày hoặc slide khi tổng hợp |
|---|---|
| 8 F15/F16 | Đánh giá đã mua; Admin moderation; Finance snapshot5%; giới hạn production/House và Return guard như mục2–3 |
| 10 Tổ chức nhóm | TV5 Nguyễn Minh Duy: Review/Finance/QA/evidence; cập nhật TV2 nhận Auth/Gateway từ01/11, giữ lịch sửTV1 riêng |
| 11 Quy trình | Evidence phải khớp SHA và scope;20PG không phải finalUAT; không tự merge |
| 15 Tuần2 | Contract integration/Store isolation và bug ownership; tách unit/mock/live |
| 16 Tuần3 | Main618f9ea Return guard20PG PASS tại thời điểm chạy; UNKNOWN blocked; Soopi tự động thu diagnostics/ảnh/logs. Không thay mốc chạy bằng main mới |
| 20–22 UI thật/responsive | Chỉ dùng ảnh thật theo case/SHA; UI demo không thay bảng nghiệm thu; không gắn ảnh smoke cũ cho main mới |
| 23 Demo/hỏi đáp | Mở website và QA tester; trình bày lỗi đã sửa và backlog; chưa công bố finalUAT hoặc Finance production |

Các số thị trường ở slide4–5 là nội dung nguồn lịch sử, phiên này không xác minh web nên không cập nhật/tuyên bố còn đúng. Không sửa nội dung owner khác hoặc tự thêm số liệu.

[Phiếu chụp B.1–B.5](TV5_APPENDIX_B_CAPTURE_SHEET.md) nêu caption, actor/Store, oracle và SHA256 cần có cho từng ảnh. Phiếu này **không** phải ảnh đã chụp; cả năm vị trí final tiếp tục NOT_RUN. [Lời trình bày TV5](TV5_DECK_SPEAKER_NOTES.md) đã được đưa vào bản nháp PPTX nêu trên; deck nguồn ngoài repository vẫn giữ nguyên. Nội dung report/deck đã soạn vẫn cần owner kiểm bản hiển thị và bổ sung final UAT receipt trước khi nộp.

### Formal review links đã công bố

- [PR182 COMMENTED tại c187e5b](https://github.com/duyxl56785/Project_HK5/pull/182#pullrequestreview-5811031843)
- [PR183 APPROVED tại c7defdc](https://github.com/duyxl56785/Project_HK5/pull/183#pullrequestreview-5811019093)
- [PR185 COMMENTED tại e0eb9aa](https://github.com/duyxl56785/Project_HK5/pull/185#pullrequestreview-5811007513)
