# Sprint 1 — Contract, ba database và đăng nhập có phân quyền

[Mục lục, khởi chạy và quy tắc bàn giao](README.md) · [Sprint 2](sprint-02-query-registry-guard.md) · [Backlog Excel](../reports/2026-11-05/Text_to_SQL_Backlog_8_Tuan.xlsx)

**Đầu ra bắt buộc:** FE, Java và Python dùng cùng contract; có Chinook thật trên PostgreSQL/MySQL/SQL Server; người dùng đăng nhập OIDC, chọn nguồn theo quyền và nhìn thấy metadata thật. Không cần chờ UI hoặc model hoàn tất mới bắt đầu Java. Không được nghiệm thu bằng shell, adapter rỗng hoặc tài khoản admin hardcode.

Phạm vi đúng Excel: **US-1.1, US-1.2, US-1.3; 9 tasks; FE15h + BE15h + AI/Data15h = 45h** ước lượng trên code sẵn có. Lịch tương đối năm ngày: ngày1 chốt contract/cấu hình; ngày2–3 ba role triển khai/đối chiếu song song; ngày4 kiểm negative/integration/UI; ngày5 review evidence và xử lý lỗi. Đây là lịch phối hợp, không chia phiên bản hoặc cho phép để core TODO.

## US-1.1 — Contract thống nhất giữa ba service

**Mục đích:** một Warehouse/Dataset/Query có cùng ý nghĩa và định dạng trên React, Java, Python.

| Task | Owner / giờ | Phải bàn giao | Đường dẫn triển khai và kiểm tra |
|---|---|---|---|
| T-1.1.1 | FE /5h | API client, runtime Zod validation, route/context; fixture chỉ trong tests | [schema.ts](../../frontend/src/api/schema.ts), [client.ts](../../frontend/src/api/client.ts), [client tests](../../frontend/src/api/client.test.ts), [shared public schema](../contracts/frontend-openapi.json) |
| T-1.1.2 | BE /5h | Public/internal request validation, error mapping, correlation IDs; không nhận/để lộ credential ngoài policy | [QueryController](../../backend/src/main/java/dev/nla/QueryController.java), [AiClient](../../backend/src/main/java/dev/nla/AiClient.java), [Errors](../../backend/src/main/java/dev/nla/Errors.java), [error mapping test](../../backend/src/test/java/dev/nla/AiClientErrorMappingTest.java) |
| T-1.1.3 | AI /5h | Pydantic strict input và tám field Candidate, dialect enum, service auth, controlled errors | [app.py](../../ai-service/app.py), [test_app.py](../../ai-service/test_app.py), [model_provider.py](../../ai-service/model_provider.py) |

Contract phải đọc: [Domain](../contracts/domain.md), [Java→Python](../contracts/java-python.md), [Public API](../contracts/public-api.md), [Errors](../contracts/errors.md), [Semantic context](../contracts/semantic-model.md), [fixtures có giải thích](../contracts/examples/README.md), [AI request đủ context](../contracts/examples/ai-request.json), [AI response](../contracts/examples/ai-response.json).

**AC phải kiểm được:**

- Enum chỉ `POSTGRESQL`, `MYSQL`, `SQL_SERVER`; camelCase giữ nguyên qua wire. Sai dialect/unknown field/nested field không hợp lệ phải bị từ chối rõ.
- Request chứa warehouseId, datasetId, question, sqlDialect và semanticContext; correlation ID header/body theo contract. Context rỗng không được dùng như success sample.
- Candidate đủ sql, explanation, assumptions, selectedMetrics, selectedDimensions, chartRecommendation, confidence, model. Python trả candidate, không tự execute warehouse SQL.
- Decimal/BIGINT/date/null/pagination và error envelope không được đổi riêng trong một service. Frontend nhận payload sai phải báo contract mismatch, không chèn fixture để che lỗi.
- Network sản phẩm chỉ React→Java; không API key, warehouse credential hoặc service token trong bundle, prompt hay báo cáo. Credentials riêng cho provider không trộn vào semanticContext.

**Bằng chứng nộp:** JSON đã khử secrets + log tests của ba consumers; bảng path/status/error thực tế; ghi rõ case nào dùng mocks. Contract review phải có tác động FE/BE/AI, không chỉ một file JSON được tạo ra.

## US-1.2 — Ba engine, dữ liệu thật và shell lấy từ API

| Task | Owner / giờ | Phải bàn giao | Đường dẫn triển khai và kiểm tra |
|---|---|---|---|
| T-1.2.1 | FE /5h | Sidebar/topbar, hai selector Warehouse/Dataset, loading/error/empty/disabled; thông tin từ Java | [Shell](../../frontend/src/components/Shell.tsx), [providers](../../frontend/src/app/providers.tsx), [warehouse selection](../../frontend/src/app/warehouseSelection.ts), [Home](../../frontend/src/pages/HomePage.tsx), [Warehouses](../../frontend/src/pages/WarehousesPage.tsx), [shell/context tests](../../frontend/src/app/application.test.tsx) |
| T-1.2.2 | BE /5h | Metadata store tách warehouse; adapter/dialect thực cho cả ba engine; registry/discovery và safe DTO | [Store](../../backend/src/main/java/dev/nla/Store.java), [metadata migration](../../backend/src/main/resources/db/migration/V1__metadata.sql), [RegistryController](../../backend/src/main/java/dev/nla/RegistryController.java), [adapter interface](../../backend/src/main/java/dev/nla/warehouse/WarehouseAdapter.java), [PG](../../backend/src/main/java/dev/nla/warehouse/PostgreSqlWarehouseAdapter.java), [MySQL](../../backend/src/main/java/dev/nla/warehouse/MySqlWarehouseAdapter.java), [SQL Server](../../backend/src/main/java/dev/nla/warehouse/SqlServerWarehouseAdapter.java) |
| T-1.2.3 | AI/Data /5h | Source pin/checksum/license, provisioning ba bản Chinook tương đương và dedicated readers | [docker_chinook.py](../../data/scripts/docker_chinook.py), [provision_chinook.py](../../data/scripts/provision_chinook.py), [Chinook provenance](../../data/chinook/README.md), [database compose](../../infra/compose.databases.yml), [app launcher](../../infra/local/compose.py) |

UI tham chiếu: [ảnh 01 Home/shell](../../images/01-home.png), [ảnh 02 hai selector/workspace](../../images/02-query-workspace.png), [ảnh 11 selector bổ sung](../../images/11-dataset-selector-alternate.png). Ảnh là chuẩn phong cách; số liệu và tên dataset phải từ API thật. Không cần đổi domain Chinook thành e-commerce để giống chữ trong ảnh.

**AC phải kiểm được:**

- Ba database cùng có **11 bảng** Chinook, **347 album**, **3.503 track**; checksum/source release khớp [provenance](../../data/chinook/README.md). Đây là sample transactional, không gọi là warehouse star schema.
- Adapter thật test được connection/discovery/quoted identifiers/keys/read-only result/limit/timeout; không bỏ MySQL hoặc SQL Server rồi đánh dấu chung PASS.
- Reader không có quyền ghi. Kiểm negative bằng no-op UPDATE trên **sample QA cô lập** phải bị database từ chối; không thử write vào dữ liệu của khách hàng. Negative write grant không chỉ là lời nhắc trong prompt LLM.
- Metadata schema/database riêng; Flyway không chạy trên warehouse nguồn. Reader/import writer/provisioning admin tách biệt.
- UI đổi warehouse thì dataset phải thuộc nguồn đó; response của request cũ không ghi đè context mới. Counts/descriptions/identity không hardcode vào React.
- Sidebar/nav/selector có keyboard/focus/label; kiểm 1440px và 390px, lỗi/không có quyền/không có dữ liệu. VI/EN của phần giao diện nhận làm phải có resource/call-site validation; hiện trạng dịch một phần không đủ nghiệm thu.

**Bằng chứng nộp:** counts/PK/FK và read-only denial của từng engine, ảnh UI với hai dataset khác nhau, API metadata tương ứng, test adapter. [AdapterContainerTest](../../backend/src/test/java/dev/nla/AdapterContainerTest.java) là Testcontainers cô lập; [LiveWarehouseTest](../../backend/src/test/java/dev/nla/LiveWarehouseTest.java) kiểm runtime sample, không thay thế nhau. [Native executor](../../backend/src/main/java/dev/nla/warehouse/DataToolRuntimeClient.java) dùng pool của kit thông qua [sources.go](../../data-tool-runtime/sources.go); phải ghi attribution.

## US-1.3 — OIDC, roles và quyền theo tài nguyên

| Task | Owner / giờ | Phải bàn giao | Đường dẫn triển khai và kiểm tra |
|---|---|---|---|
| T-1.3.1 | FE /5h | Login/logout/expiry/error; thao tác phù hợp quyền; không lưu password/key | [auth.tsx](../../frontend/src/app/auth.tsx), [permissions](../../frontend/src/app/permissions.ts), [auth config tests](../../frontend/src/app/authConfig.test.ts), [permissions tests](../../frontend/src/app/permissions.test.ts), [OIDC browser runner](../../infra/local/oidc-browser.mjs) |
| T-1.3.2 | BE /5h | JWT validation và role/resource gate trước context/AI; secret references phía server | [Security](../../backend/src/main/java/dev/nla/Security.java), [Store](../../backend/src/main/java/dev/nla/Store.java), [OIDC config](../../backend/src/main/resources/application-oidc-local.yml), [RegistryController grants](../../backend/src/main/java/dev/nla/RegistryController.java), [OIDC launcher](../../infra/local/oidc.py) |
| T-1.3.3 | AI /5h | Service token/correlation validation; chỉ nhận context được phép; không credential warehouse/prompt leak | [app.py](../../ai-service/app.py), [test_app.py](../../ai-service/test_app.py), [provider isolation tests](../../ai-service/test_model_provider.py), [model config validation](../../ai-service/model_provider.py) |

Đặc tả: [OIDC local](../oidc-local.md), [security](../security.md), [public role/resource contract](../contracts/public-api.md). Đăng nhập local-admin token chỉ là dev mechanism; không được dùng thay OIDC nghiệm thu.

**AC phải kiểm được:**

- Login thật qua Keycloak authorization-code + PKCE, logout và session expiry; sai password bị từ chối, không tự xây password store.
- Anonymous API được bảo vệ trả 401. VIEWER không có quyền mutation; role có quyền chức năng nhưng thiếu warehouse/dataset grant vẫn bị chặn theo policy 403/404 không lộ resource.
- USER/role không có scope bị chặn trước khi dựng context/gọi model; UI giấu nút không thay server-side gate.
- VIEWER/ANALYST/OPERATOR/ADMIN thực hiện đúng quyền trong contract; token hết hạn/khác issuer/audience hoặc sai service auth không được chấp nhận.
- App không log password, bearer, DB credential hay provider key. Chỉ dùng safe audit/correlation fields; không quay plaintext secret trong video.
- Khởi động lại backend vẫn giữ registry/resource grants; không cần token của maintainer. HTTPS/IdP production và recovery phải được report riêng, không suy từ local HTTP thành production PASS.

## Lệnh kiểm tra và điều kiện môi trường

Các block dưới **chạy từ repository root**, sau khi đã cài dependencies. Full-stack Docker không yêu cầu host Node/Java, nhưng developer tests bên dưới cần Node ≥22.12/npm, Java21/Maven và Python venv. Đặt `JAVA_HOME` tới Java21 đã cài trên host; helper có fallback đường dẫn Homebrew macOS, không phù hợp mọi máy. Java helper dùng `.local/docker.env` của **đúng checkout quản lý stack**, không copy secret từ máy khác.

```bash
npm --prefix frontend ci
npm --prefix frontend test -- --maxWorkers=2 src/api/client.test.ts src/app/authConfig.test.ts src/app/permissions.test.ts src/app/warehouseSelection.test.ts src/app/application.test.tsx
npm --prefix frontend run build
```

```bash
python3 -m venv ai-service/.venv
python3 infra/upstream/install_ai.py
ai-service/.venv/bin/python -m pytest -q ai-service/test_app.py ai-service/test_model_provider.py
```

```bash
python3 infra/local/test_backend.py -Dtest=DialectTest,AdapterContainerTest,LiveWarehouseTest,AiClientErrorMappingTest
python3 infra/upstream/verify.py
```

Không chạy `mvn test` thiếu flags rồi bỏ qua các test có `NLA_TESTCONTAINERS`/`NLA_INTEGRATION` và ghi PASS ba engine. Helper bật chúng; phải đọc report XML xem failures/errors/skips và engine thực đã chạy.

Sau provisioning, kiểm query sample qua Java:

```bash
python3 infra/local/compose.py verify
```

Đây là integration smoke deterministic **dùng thêm đường query của Sprint 2 đã có trong repo**, không thuộc unit contract và không chứng minh gọi model. Nếu tổ chức triển khai theo thứ tự mà chưa có query, nghiệm thu DB/count/permission độc lập ở Sprint 1; không tạo stub query để vượt `verify`.

OIDC browser suite cũ chạy với Compose:

```bash
OIDC_TEST_APP_URL=http://127.0.0.1:4173 OIDC_TEST_API_URL=http://127.0.0.1:8085/api/v1 node infra/local/oidc-browser.mjs
```

Runner này dùng test IdP/resources và có setup/cleanup: chỉ chạy trên local QA, đọc script trước. **Không tự quay video**, cần bổ sung recorded context hoặc quay manual UI theo checklist để đáp ứng yêu cầu video. Test CLI auth không thay evidence tương tác người dùng.

## Review cuối Sprint 1

| Mã | Thao tác/nghiệm thu | Evidence bắt buộc |
|---|---|---|
| S1-A | Ba consumers đọc cùng fixtures, reject payload sai | Logs và safe request/error samples |
| S1-B | PG/MySQL/SQL Server có 11 bảng, counts đúng, reader ghi bị chặn | Báo cáo theo từng engine, source hashes, privilege result |
| S1-C | Đăng nhập ADMIN, chọn warehouse/dataset, đổi context | Recorded UI và API metadata thật |
| S1-D | VIEWER và user thiếu resource grant không vượt quyền | HTTP/UI evidence, assert không gọi model cho request bị chặn |
| S1-E | Logout/expiry/error/restart giữ dữ liệu và quyền đúng | OIDC tests + persistence check |
| S1-F | VI/EN, keyboard, long labels và mobile của phần UI đã nhận | Catalog/call-site check và hình/tương tác riêng; human translation review ghi riêng |

Nộp biên bản theo [mẫu chung](README.md#biên-bản-phải-nộp-cuối-mỗi-sprint). Nếu còn bất kỳ gate bắt buộc chưa đạt, ghi FAIL/BLOCKED/NOT RUN cụ thể, không gắn DONE chỉ vì code tồn tại hoặc Excel có nhãn “ĐÃ KIỂM CHỨNG”.

## Link GitHub trực tiếp tại baseline

Các link sau là code **đã commit** tại `b4732f1`; các thay đổi làm sau phải dẫn SHA/PR mới trong biên bản.

- [FE schema](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/frontend/src/api/schema.ts), [FE auth](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/frontend/src/app/auth.tsx), [shell](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/frontend/src/components/Shell.tsx).
- [Java security](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/backend/src/main/java/dev/nla/Security.java), [registry](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/backend/src/main/java/dev/nla/RegistryController.java), [adapter matrix tests](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/backend/src/test/java/dev/nla/AdapterContainerTest.java).
- [Python strict API](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/ai-service/app.py), [data provisioning](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/data/scripts/docker_chinook.py), [OIDC setup](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/infra/local/oidc.py).

## Trạng thái bằng chứng hiện có

Baseline có code và tests cho các nhóm trên; [report22/10](../readiness-report-2026-10-22.md) và [runtime05/11](../reports/2026-11-05/runtime-verification.json) là nguồn evidence theo ngày. Lượt05/11 chỉ xác nhận stack healthy, OIDC ADMIN/query/Settings và một số query; **chưa chạy lại đầy đủ negative auth, grants, adapter suite, localization hoặc toàn bộ checklist Sprint 1**. Không dùng tài liệu giao việc này làm giấy chứng nhận các gate vừa PASS.
