# Sprint 2 — Query thật, đăng ký nguồn và SQL execution guard

[Mục lục, khởi chạy và quy tắc bàn giao](README.md) · [Sprint 1](sprint-01-foundation-security.md) · [Backlog Excel](../reports/2026-11-05/Text_to_SQL_Backlog_8_Tuan.xlsx)

**Đầu ra bắt buộc:** người dùng chọn dataset đã cấp quyền, gửi câu hỏi, nhận kết quả/SQL thật từ một trong ba engine và xem lại snapshot/history. Admin đăng ký nguồn hiện có qua registry/discovery tổng quát. Candidate SQL phải qua planning/guard, kiểm quyền/deadline và reader chỉ đọc; câu không an toàn không được tới executor.

Phạm vi đúng Excel: **US-2.1, US-2.2, US-2.3; 9 tasks; FE15h + BE16h + AI/Data15h = 46h** ước lượng trên code hiện có. Đầu vào là contract và ba engine/OIDC của Sprint1. Ngày1 đối chiếu contract và luồng đã có; ngày2–3 FE/BE/AI làm song song; ngày4 matrix ba engine và negative cases; ngày5 demo/evidence/fix. Không chờ FE/Python xong mới làm Java.

## US-2.1 — Hỏi dữ liệu, xem SQL và kết quả thật

| Task | Owner / giờ | Phải bàn giao | Đường dẫn triển khai và kiểm tra |
|---|---|---|---|
| T-2.1.1 | FE /5h | Question workspace, gợi ý theo dataset, submit/clear, sáu result tabs, format/copy SQL; đủ loading/empty/error | [QueryPage](../../frontend/src/pages/QueryPage.tsx), [ResultPage](../../frontend/src/pages/ResultPage.tsx), [queryApi](../../frontend/src/api/queryApi.ts), [ResultTable](../../frontend/src/components/ResultTable.tsx), [SQL formatting](../../frontend/src/lib/sqlDisplay.ts), [application tests](../../frontend/src/app/application.test.tsx) |
| T-2.1.2 | BE /5h | Query orchestration, persist trạng thái/result/history, bounded snapshot/deadline và error/correlation | [QueryService](../../backend/src/main/java/dev/nla/QueryService.java), [QueryController](../../backend/src/main/java/dev/nla/QueryController.java), [QueryDeadline](../../backend/src/main/java/dev/nla/QueryDeadline.java), [Store](../../backend/src/main/java/dev/nla/Store.java), [ResultPresentation](../../backend/src/main/java/dev/nla/ResultPresentation.java) |
| T-2.1.3 | AI /5h | Cùng protocol cho deterministic/provider; exact curated examples không là AI; không fake fallback khi provider lỗi | [app.py](../../ai-service/app.py), [tests](../../ai-service/test_app.py), [model mode contract](../contracts/model-providers.md), [schema relevance](../../ai-service/schema_relevance.py) |

Contract và UI chuẩn: [Public Query/history](../contracts/public-api.md), [domain/result](../contracts/domain.md), [errors](../contracts/errors.md), [Java–Python](../contracts/java-python.md), [ảnh02 workspace](../../images/02-query-workspace.png), [ảnh03 overview](../../images/03-query-overview.png), [ảnh07 SQL](../../images/07-query-sql.png), [ảnh09 dữ liệu](../../images/09-query-data.png).

**AC phải kiểm được:**

- React chỉ gọi Java. Request chọn ID đúng warehouse/dataset; Java xác nhận dataset thuộc warehouse, trạng thái và quyền trước khi lấy context.
- Hỏi thành công trả kết quả từ database; render 0 dòng/1 giá trị/nhiều cột, NULL và decimal/BIGINT đúng precision. Không bơm fixture vào runtime hoặc tự gắn biểu đồ nghiệp vụ không có trong data.
- Sáu tab Overview/Data/Visualization/SQL/Explanation/Technical lấy cùng Query snapshot. SQL hiển thị phải có nhãn candidate/đã thực thi theo trạng thái, không gọi SQL bị guard từ chối là đã chạy thành công.
- Giữ model, mode, engine, versions, source tables, assumptions, timing/correlation đúng query đã lưu. Đổi profile sau đó không sửa lịch sử cũ.
- Đổi warehouse/dataset trong lúc request chậm không ghi stale response vào context mới. Submit lặp/cancel/timeout/provider unavailable có state rõ, không silently fallback offline.
- Suggestions thay theo schema/semantic/curated examples của dataset; nhãn provenance đúng. [DatasetSuggestionService](../../backend/src/main/java/dev/nla/DatasetSuggestionService.java) là **rule-based Java**, không phải Wren hay AI tự hiểu domain.
- Giao diện theo ảnh tham chiếu từ đầu; error/loading/controls/accessibility/VI–EN của phần đã nhận được nghiệm thu cùng chức năng. Không dùng số unit tests để claim pixel-perfect hoặc ngôn ngữ hoàn tất.

**Các API phải nối** — base `http://127.0.0.1:8085/api/v1`, auth theo contract:

| API | Kết quả bắt buộc |
|---|---|
| `POST /query` | Query terminal hoặc sanitized error có queryId nếu đã tạo resource; không execution SQL browser gửi tùy ý |
| `GET /query/{queryId}` | Query/model/mode/versions/result đầu snapshot đã lưu |
| `GET /query/{queryId}/result` | Paging/filter/sort trên cùng snapshot; không gọi lại model/warehouse query |
| `GET /query/history` | Lịch sử authorized, cả lỗi và thành công, filters/pagination |
| `GET /query/{queryId}/export.csv` | Snapshot bounded, số liệu đúng precision, xử lý string formula injection |
| `GET /datasets/{datasetId}/question-suggestions` | Gợi ý/provenance của dataset đang chọn, không data mẫu hardcode |

Các endpoint là yêu cầu hiện có, không phải link anonymous đọc thẳng bằng browser. `queryId`/`datasetId` được server tạo.

## US-2.2 — Đăng ký nguồn hiện có, discovery và allowlist

| Task | Owner / giờ | Phải bàn giao | Đường dẫn triển khai và kiểm tra |
|---|---|---|---|
| T-2.2.1 | FE /5h | Wizard dễ hiểu, test connection→discover→chọn bảng/dataset; error tại đúng bước và context reset | [source wizard](../../frontend/src/pages/IngestionSourceWizard.tsx), [source registry](../../frontend/src/pages/IngestionSourceRegistry.tsx), [Warehouses](../../frontend/src/pages/WarehousesPage.tsx), [warehouseApi](../../frontend/src/api/warehouseApi.ts), [datasetApi](../../frontend/src/api/datasetApi.ts), [wizard tests](../../frontend/src/pages/IngestionSourceWizard.test.tsx) |
| T-2.2.2 | BE /5h | Generic registry persistence, test/discovery jobs, schema/table allowlist và grants | [RegistryController](../../backend/src/main/java/dev/nla/RegistryController.java), [CatalogService](../../backend/src/main/java/dev/nla/CatalogService.java), [Store](../../backend/src/main/java/dev/nla/Store.java), [discovery tests](../../backend/src/test/java/dev/nla/IngestionSourceDiscoveryTest.java) |
| T-2.2.3 | AI/Data /5h | Canonical type/key mappings ba engine; fixture chỉ kiểm thử; tách provisioning sample khỏi user registry | [registration fixture](../../data/scripts/source_registration_fixture.py), [source guide](../ingestion-guide.md), [source inventory](../data-sources.md), [metadata adapter base](../../backend/src/main/java/dev/nla/warehouse/JdbcWarehouseAdapter.java) |

**AC phải kiểm được:**

- Đăng ký database **đã tồn tại** qua app, không thêm `data/<database>` folder hoặc sửa code cho từng khách hàng. Source có thể cùng engine nhưng khác database/schema/domain.
- Ba bước phải cho biết sắp làm gì, kết nối có thành công không, discovery thấy gì và chọn bảng nào. Không buộc nhập technical JSON cho trường hợp thông thường đã có control.
- Namespace/schema/case/PK/FK/type lấy metadata thật; số bảng discovery và số bảng được chọn cho dataset phải được phân biệt.
- Dataset allowlist chỉ gồm bảng được chọn; câu hỏi/catalog không thấy bảng ngoài scope. Tên resource có thể trùng; nhận diện bằng ID, không lấy option đầu chỉ vì cùng tên.
- Reader credential không trả lại UI hoặc vào prompt. Đăng ký/test/discover không tự seed, tự cấp DB admin hoặc execute file `.sql` của người dùng.
- Connection lỗi/timeout/invalid schema/disabled resource báo đúng và không lưu dataset như đã ACTIVE khi chưa hợp lệ. Refresh/restart vẫn giữ registry và metadata đã lưu theo policy.

**Các API phải nối:** `POST/GET/PATCH /warehouses`, `POST /warehouses/{id}/test`, `POST /warehouses/{id}/discover`, `GET /warehouses/{id}/discoveries/{runId}`, `POST/GET/PATCH /datasets`, `GET /datasets/{id}/catalog`, `GET /datasets/{id}/tables`. Phương thức và safe fields cụ thể ở [public contract](../contracts/public-api.md), không tự đổi DTO cho vừa UI.

Đây là **đăng ký nguồn/đưa metadata vào app**, khác **nạp file/dữ liệu vào database**. Full SQL Import, bulk upload và bốn lớp ingestion được chia task ở các sprint khác trong Excel nhưng vẫn là scope bắt buộc toàn dự án. Không gọi source registration là đã hoàn thành ingestion toàn bộ.

## US-2.3 — Native planning, SQL guard và read-only execution

| Task | Owner / giờ | Phải bàn giao | Đường dẫn triển khai và kiểm tra |
|---|---|---|---|
| T-2.3.1 | FE /5h | Validation/execution error phân biệt rõ; SQL candidate và SQL thực thi đúng nhãn/status; retry không tạo kết quả giả | [ResultPage](../../frontend/src/pages/ResultPage.tsx), [API errors](../../frontend/src/api/client.ts), [UI regression tests](../../frontend/src/app/application.test.tsx), [error contract](../contracts/errors.md) |
| T-2.3.2 | BE /6h | Recursive AST guard, allowlist/function policy, reauthorization/deadline, read-only executor và resource bounds | [SqlGuard](../../backend/src/main/java/dev/nla/SqlGuard.java), [QueryService](../../backend/src/main/java/dev/nla/QueryService.java), [DataToolRuntimeClient](../../backend/src/main/java/dev/nla/warehouse/DataToolRuntimeClient.java), [SqlGuardTest](../../backend/src/test/java/dev/nla/SqlGuardTest.java), [QueryRuntimeSecurityTest](../../backend/src/test/java/dev/nla/QueryRuntimeSecurityTest.java) |
| T-2.3.3 | AI /5h | Bind authorized identifiers, native plan/rewrite, read-only AST và lineage trước/sau; reject ambiguity | [semantic_planner.py](../../ai-service/semantic_planner.py), [fork nla_planning.py](../../vendor/upstream/semantic-engine/wren/src/wren/nla_planning.py), [planner tests](../../ai-service/test_semantic_planner.py), [compaction tests](../../ai-service/test_sql_compaction.py) |

Đường chạy phải giải thích và kiểm chứng:

```text
React → Java authorize + context → Python Candidate
 → Java gọi private Wren planner → SQL planned + lineage
 → Java AST guard + reauthorization + deadline
 → private native executor → read-only warehouse
 → persisted result/history → React
```

`WrenEngine.plan_for_dataset` là điểm app bổ sung vào fork, gọi SDK `dry_plan`/native core thật; không tự execute query. [Planner contract](../contracts/semantic-planner.md) và [source-fork report](../source-fork-runtime-usage.md) chỉ rõ phần gốc/phần mở rộng. Go executor dùng source factories/pools của **MCP Toolbox for Databases**, nhưng auth/bounds/read-only HTTP adapter là code ứng dụng. Không gọi mọi bước này là một lần “AI generate SQL” và không nhận toàn bộ implementation kế thừa làm đóng góp tự viết.

**AC phải kiểm được:**

- Một SELECT hoặc read-only CTE hợp lệ mới được xét; recursive traversal không bỏ qua subquery/CTE/alias/quoted names.
- DML/DDL/multi-statement, `SELECT INTO`, `CALL/EXEC`, filesystem/network/export/dangerous functions và bảng/cột ngoài dataset bị chặn theo policy. Lệnh unsafe không tới native executor, kể cả planner trả SQL khác candidate.
- Lineage sau rewrite không mở rộng physical sources vượt allowlist; SQL compacted vẫn kiểm source set. Java độc lập guard SQL cuối, không chỉ tin Python hoặc parser SDK.
- Credentials reader ở cấp DB không có quyền ghi. Kiểm permission độc lập với AST test, trên cả ba engine; không giảm policy để làm query demo chạy.
- Row/byte/statement/total deadline theo cấu hình và contract thật; UI `truncated` đúng. Query kiểm lại grant/dataset/connection sau inference dài trước execution.
- Cancel/interruption/timeout lỗi có trạng thái an toàn, không retry query warehouse hoặc chuyển mode model âm thầm. History không ghi SUCCESS nếu execution chưa thành công.
- Test có malformed candidate, invalid metrics/chart refs, provider down và post-planner unsafe SQL. Không dùng regex/keyword đơn thuần làm security boundary.

**Giới hạn cần nói rõ:** planning/guard/read-only chứng minh các policy có kiểm thử, **không chứng minh đúng nghiệp vụ**. SQL top-N có thể chạy SUCCESS mà trả thừa cột/sai grain; đó vẫn là FAIL intent, không được sửa oracle cho khớp. Lượt05/11 hiện có complex1/6PASS và không bị xóa khỏi report.

## Checklist kiểm thử trước review

Môi trường developer giống [Sprint1](sprint-01-foundation-security.md#lệnh-kiểm-tra-và-điều-kiện-môi-trường); mọi block chạy từ repository root và dùng `.local/` của đúng checkout quản lý stack:

```bash
npm --prefix frontend test -- --maxWorkers=2 src/app/application.test.tsx src/api/client.test.ts src/pages/IngestionSourceWizard.test.tsx src/components/ResultTable.test.tsx src/lib/sqlDisplay.test.ts
npm --prefix frontend run build
```

```bash
ai-service/.venv/bin/python -m pytest -q ai-service/test_app.py ai-service/test_semantic_planner.py ai-service/test_sql_compaction.py ai-service/test_candidate_validation.py
python3 infra/upstream/verify.py
```

```bash
python3 infra/local/test_backend.py -Dtest=SqlGuardTest,QueryRuntimeSecurityTest,QueryDeadlineTest,QueryInterruptionTest,QueryAdmissionExecutionTest,SemanticPlannerClientTest,ResultPresentationTest,DatasetSuggestionTest,IngestionSourceDiscoveryTest,LiveWarehouseTest,AdapterContainerTest
python3 infra/local/compose.py verify
```

FE tests có fixtures/MSW, Python có provider transport doubles, Java runtime-security unit test có mock executor; các lượt này chỉ chứng minh policy/caller trong phạm vi test. Testcontainers/runtime reader, query API và recorded UI phải kiểm riêng. Không gọi full suites đã PASS nếu chỉ chạy danh sách focused trên.

Nếu đã cài model local và profile default đúng Ollama, có thể chạy matrix COUNT/paraphrase và typo qua model thật:

```bash
python3 infra/local/readiness-ai-runtime.py --engine POSTGRESQL --engine MYSQL --engine SQL_SERVER --case album-count-paraphrase-vi --case album-count-typo-ascii --output .local/compose-app/sprint-02-ollama-report.json
```

Runner dùng registry/credential riêng tư trên máy, kiểm default local provider trước khi gọi, không seed thêm examples hoặc đổi settings; query history mới vẫn được tạo. `--output` phải là file mới cho mỗi lượt nếu cần giữ evidence, không ghi đè FAIL cũ. Corpus expectation và case IDs ở [readiness-corpus](../../ai-service/evaluation/readiness-corpus.json). COUNT chỉ là smoke, không accuracy cho mọi câu hỏi; online không được thử trong lượt local.

## Kịch bản demo bắt buộc cuối Sprint 2

| Mã | Thao tác | Kết quả phải thấy / evidence |
|---|---|---|
| S2-A | Login ADMIN, chọn lần lượt PG/MySQL/SQL Server, chạy ví dụ được khai báo `How many tracks are in the catalog?` ở DETERMINISTIC | Cả ba trả3503 thật, SQL quote/namespace đúng, ghi rõ không AI; result/history/queryId theo từng engine |
| S2-B | Chọn Ollama API, hỏi COUNT Album bằng câu diễn đạt khác | Model qwen3:4b thật,347album, candidate/planned/executed metadata; lỗi model nếu xảy ra vẫn giữ FAIL riêng |
| S2-C | Mở Data/SQL/Explanation/Technical rồi History và mở lại query | Cùng persisted snapshot/mode/versions; đọc trang hoặc mở lại không gọi lại model |
| S2-D | Tạo kết nối QA tới database đã có, test/discover, chọn subset bảng và tạo dataset | Metadata/schema/type/count đúng; không sửa code/thêm folder nguồn; allowlist không lộ bảng còn lại |
| S2-E | Đổi dataset khi query/API đang chậm, thử tên dataset trùng và catalog empty | Context/identity đúng, không stale data hoặc fixture fallback; disable/empty state rõ |
| S2-F | Unsafe candidate/post-planner SQL, write privilege và unauthorized user | Parser/unit + live DB/security evidence cho cả ba engine, không executor call cho unsafe request |
| S2-G | Empty result, decimal/BIGINT/null/long string, timeout/provider failure | UI không tràn/che dữ liệu; precision đúng; safe error/correlation, không fake SUCCESS |

Mọi browser thao tác phải có video. [readiness-browser.mjs](../../infra/local/readiness-browser.mjs) có `recordVideo` và kiểm nhiều route; nếu dùng phải chuẩn bị dependencies, valid QA service identity và ít nhất một successful query, đọc scope trước. [compose-browser.mjs](../../infra/local/compose-browser.mjs) là runner deterministic ba engine nhưng **chưa bật recording**; riêng runner đó không đáp ứng yêu cầu video. Dùng recorded context/manual recording và giữ secrets ngoài khung hình, không bỏ yêu cầu quay chỉ vì test PASS.

## Link màn hình và ví dụ kết quả hiện có

- [Workspace](http://127.0.0.1:4173/query), [Warehouses](http://127.0.0.1:4173/warehouses), [Source registration trong Ingestion](http://127.0.0.1:4173/ingestion), [Catalog tables](http://127.0.0.1:4173/catalog/tables), [History](http://127.0.0.1:4173/history).
- **Chỉ trên máy QA hiện tại ngày05/11**, đã có query `qry-ce007d14-f9e9-4f34-83d8-68fe5dc3327f`: [Overview](http://127.0.0.1:4173/query/qry-ce007d14-f9e9-4f34-83d8-68fe5dc3327f/overview), [Data](http://127.0.0.1:4173/query/qry-ce007d14-f9e9-4f34-83d8-68fe5dc3327f/data), [SQL](http://127.0.0.1:4173/query/qry-ce007d14-f9e9-4f34-83d8-68fe5dc3327f/sql), [Explanation](http://127.0.0.1:4173/query/qry-ce007d14-f9e9-4f34-83d8-68fe5dc3327f/explanation), [Technical](http://127.0.0.1:4173/query/qry-ce007d14-f9e9-4f34-83d8-68fe5dc3327f/technical). Cần login/quyền. Máy clone mới phải tạo query và dùng ID của chính nó; không nhúng ID này vào ứng dụng.

## Link GitHub trực tiếp tại baseline

- [QueryPage](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/frontend/src/pages/QueryPage.tsx), [ResultPage](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/frontend/src/pages/ResultPage.tsx), [source wizard](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/frontend/src/pages/IngestionSourceWizard.tsx).
- [QueryService](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/backend/src/main/java/dev/nla/QueryService.java), [SqlGuard](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/backend/src/main/java/dev/nla/SqlGuard.java), [registry](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/backend/src/main/java/dev/nla/RegistryController.java).
- [Python planner adapter](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/ai-service/semantic_planner.py), [Wren fork planning](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/vendor/upstream/semantic-engine/wren/src/wren/nla_planning.py), [native source factories caller](https://github.com/toannnnq1424/text-to-sql/blob/b4732f15deaef7aad7a76c0b606597b35ffcd808/data-tool-runtime/sources.go).

## Trạng thái và những việc không được báo nhầm

[Runtime report05/11](../reports/2026-11-05/runtime-verification.json) ghi COUNT6/6PASS, riêng join/top-N1/6PASS/5FAIL và recorded OIDC→Ollama→PG→UI347. Nó không thay nghiệm thu source wizard/negative security/VI–EN/full UI mới. Các gate trên chưa được chạy lại chỉ vì tài liệu này được tạo.

Sprint2 không được báo “AI tự do đã chính xác”, “full ingestion đã xong”, “đã dùng mọi connector Wren/MCP”, “production security hoàn chỉnh” hoặc “UI song ngữ hoàn tất” dựa vào smoke. Phần bắt buộc chưa đạt giữ FAIL/BLOCKED/NOT RUN trong [biên bản](README.md#biên-bản-phải-nộp-cuối-mỗi-sprint); phải xử lý trong scope đã nhận, không chuyển thành future work để gắn DONE.
