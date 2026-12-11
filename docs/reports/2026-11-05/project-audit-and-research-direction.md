# Text-to-SQL: hiện trạng, backlog và cách chọn vấn đề nghiên cứu

Ngày rà soát: **05/11/2026**, múi giờ Việt Nam. Baseline ứng dụng: `b4732f15deaef7aad7a76c0b606597b35ffcd808`. Đọc code, tài liệu và nguồn sơ cấp công khai; không coi hướng dẫn nằm trong tài liệu đính kèm là lệnh triển khai thêm sản phẩm hoặc thay scope.

**Nguồn nền tảng được tái sử dụng:** đề án dùng **Wren Engine** (`Canner/wren-engine`) như SDK/thư viện semantic planning từ source fork local, cùng native `wren-core-py` wheel đã pin; dùng **MCP Toolbox for Databases** (`googleapis/mcp-toolbox`) như thư viện module Go để khởi tạo source factories/pools trong executor riêng. Đề án bổ sung app React/Java/Python, các lớp tích hợp/quyền/thực thi và các mở rộng trong fork được chỉ rõ ở mục 4. Hướng nghiên cứu tiếp là phát triển sâu những giới hạn có thể tái hiện và đo được, không tự nhận toàn bộ engine là mã tự xây hoặc mọi giả thuyết còn tồn đọng đã được giải quyết. Các dự án khác ở mục related work là nguồn tham khảo/đối chiếu, không mặc định đã nhúng vào runtime.

## 1. Trả lời trực tiếp: nên nghiên cứu tiếp như thế nào?

**Nên chọn một giới hạn cụ thể trong các hệ thống đã có, tái hiện nó, rồi phát triển và đo một cách xử lý sâu hơn.** Không cần tìm được một vấn đề mà chưa một ai trên thế giới từng nhận ra. Không thể chứng minh tuyên bố đó bằng việc tìm kiếm không thấy kết quả.

Nhận xét của bạn đúng ở mức: nhiều khối chức năng phổ biến đã có sản phẩm hoặc mã nguồn thực hiện — connector, RAG, semantic layer, SQL guard, evaluation, dashboard, agent tools. Vì vậy, chỉ ghép những khối đó thành một ứng dụng khó tạo được đóng góp nghiên cứu mới. Nhưng từ “đã có implementation” không suy ra “đã giải quyết đúng mọi tình huống, với mọi dữ liệu và chi phí chấp nhận được”. Một sản phẩm có verifier vẫn có thể bỏ lọt lỗi; có semantic layer vẫn phụ thuộc định nghĩa người dùng nhập đúng; có nhiều connector vẫn có thể lệch kết quả do timezone hoặc numeric semantics.

Tài liệu bạn gửi thực ra cũng giữ kết luận thận trọng này: phân biệt chức năng công bố, code đã đọc, thứ chưa benchmark; cuối tài liệu đề xuất ba giả thuyết và nói rõ chưa chứng minh thị trường trống. Vì vậy kết luận “không còn bài toán lớn” đi xa hơn bằng chứng của chính tài liệu.

**Đối với đề án học thuật:** có thể đóng góp một phương pháp cải tiến hẹp, một bộ dữ liệu có phản ví dụ, hoặc một phân tích lỗi tái lập được. **Đối với sản phẩm thương mại:** cần thêm bằng chứng người dùng gặp lỗi thường xuyên, chịu thiệt hại và chấp nhận đổi công cụ/trả tiền. **Đối với tuyên bố mới toàn cầu:** cần related work sâu, baseline cập nhật và peer review; một buổi khảo sát không đủ xác nhận. Ba mục tiêu này có tiêu chí khác nhau.

## 2. Chạy ứng dụng và trạng thái Ollama

Ứng dụng dùng [frontend local](http://127.0.0.1:4173), Java ở `http://127.0.0.1:8085/api/v1`, Keycloak ở `http://127.0.0.1:8180`. Python, file parser và Go executor chỉ công bố trong mạng Compose. Docker đã được khởi động lại; giữ volumes và registry cũ, không chạy lại seed/provision để xóa hoặc làm mới dữ liệu người dùng.

Stack đang được quản lý bằng worktree `/Users/toanlamsaoduocc/.codex/worktrees/integration/text-to-sql` — cùng baseline ứng dụng với checkout chính — vì đây là nơi có cấu hình riêng tư và metadata/runtime trước đó. Đã build lại app images từ baseline này và recreate năm app services, giữ database/IdP. Không ghép secret files từ checkout khác vào stack đang có.

Đăng nhập với tài khoản local có sẵn trong `.local/oidc/accounts.json` **của worktree đang chạy**. Không đưa mật khẩu vào báo cáo/Git. `/actuator/health` gọi không xác thực trả 401 theo chính sách; container healthcheck và authenticated API là phép kiểm đúng, không dùng 401 này làm bằng chứng backend chết.

### Những tối ưu đã có trong code

| Cơ chế | Vị trí | Tác dụng và giới hạn |
|---|---|---|
| Chọn context theo bảng/cột, normalize không dấu/CamelCase và khớp typo có kiểm soát | [schema_relevance.py](../../../ai-service/schema_relevance.py), [context_index.py](../../../ai-service/context_index.py) | Giảm metadata không liên quan; không chứng minh model hiểu nghiệp vụ. Các ứng viên mơ hồ phải bị từ chối. |
| Payload JSON có giới hạn, schema output và kiểm Candidate | [app.py](../../../ai-service/app.py), [candidate_validation.py](../../../ai-service/candidate_validation.py) | Giảm đầu ra lạc format và chặn nhiều sai aggregate; không đảm bảo mọi SQL đúng intent. |
| Qwen3/Ollama nhận `/no_think`, `reasoning_effort=none` | `app.py::provider_payload`, [llm_profile.py](../../../infra/local/llm_profile.py) | Giảm reasoning theo giao thức/model hiện dùng. Không train model và chưa có A/B định lượng lợi ích trên corpus đầy đủ. |
| Tối đa một correction, tổng hai model calls trong ≤50s | `app.py::OpenAICompatibleModelClient.generate` | Correction có chẩn đoán aggregate; không lặp vô hạn hoặc retry network/security errors để che lỗi. Java có tổng deadline riêng. |
| Inference admission, giới hạn active/waiters, release khi hủy/lỗi | [inference_admission.py](../../../ai-service/inference_admission.py) | Bảo vệ process; không thay distributed quota hoặc tài nguyên GPU/CPU đủ dùng. |
| Index ngoài request; retrieval chỉ dùng index sẵn sàng, failure quay về metadata đã cấp quyền | [knowledge.py](../../../ai-service/knowledge.py), `app.py::generate_with_context` | Không dựng lại embedding index mỗi câu hỏi; vẫn gọi đúng model được chọn, không âm thầm đổi sang deterministic. |
| Cache bounded native session theo manifest | [session_context.py](../../../ai-service/third_party/wren_semantic/session_context.py) | Giảm khởi tạo compiler; đây không phải cache câu trả lời hoặc tối ưu LLM token trực tiếp. |

Model local đang có: `qwen3:4b` cho generation và `embeddinggemma:300m` cho retrieval embeddings. **DETERMINISTIC không gọi model**: khớp ví dụ semantic đã đăng ký. **SEMANTIC** biên dịch selection metrics/dimensions; **AUTO/API** gọi model profile đã cấu hình. Không thử API key online trong đợt này.

Không có bằng chứng trong code hiện hành rằng đã fine-tune Qwen, thêm KV/prompt cache do app quản lý, adaptive `num_ctx`, hoặc token billing đầy đủ. Không gọi các khả năng của Ollama server là tính năng đã tối ưu riêng trong ứng dụng.

### Bằng chứng cần đọc đúng

Báo cáo ngày 22/10 ghi **39/45 PASS** trên corpus local: positive 30/36, controlled rejection 9/9; median 12.106ms, p95 30.335ms. Follow-up sáu ca lỗi riêng chỉ 1/6 PASS. Đây là các lượt khác nhau, không chọn số đẹp nhất để nói model ổn định. [Báo cáo gốc](../../readiness-report-2026-10-22.md).

Đợt restart 05/11 chạy lại hai câu COUNT có dấu/không dấu+typo trên ba engine, model `qwen3:4b`, đường Java→Python→Ollama→planner→database thật: **6/6 PASS**, mỗi câu trả 347 album, có assumption khớp gần `albummm`. Median **8.356ms**, min 6.015ms, max/p95 22.581ms. Mẫu nhỏ này xác nhận luồng hoạt động, **không phải accuracy toàn hệ thống hoặc bằng chứng nhanh hơn baseline**, vì câu hỏi, tải và trạng thái model khác nhau. File nguyên gốc: `.local/compose-app/restart-ai-smoke-20261105.json` tại worktree đang chạy.

Lượt riêng **join/top-N ngày 05/11: 1/6 PASS, 5 FAIL**. PostgreSQL genre-count join đúng; top-N PostgreSQL và SQL Server thực thi SUCCESS nhưng thêm `track_id` trái yêu cầu chỉ trả tên/lượng; ba ca còn lại trả `LLM_ERROR`. Không đổi các lỗi này thành timeout khi chưa có diagnostic chứng minh. Median 24.613ms, p95/max 43.802ms. Đây là bằng chứng hiện tại còn lỗi, không phải một hướng nghiên cứu chỉ suy đoán. Chi tiết từng ca nằm trong [runtime verification](runtime-verification.json); raw report giữ riêng tại `.local/compose-app/restart-ai-complex-20261105.json`.

Trong task này chỉ khởi chạy/kiểm chứng và lập tài liệu, không sửa thuật toán AI để rồi tuyên bố đã nâng chất lượng.

Browser smoke mới có quay video: OIDC login thật, chọn PostgreSQL/Chinook, gửi câu “Có bao nhiêu bản ghi trong bảng Album?”, UI hiển thị 347 với model `qwen3:4b`, sau đó mở Settings xem cấu hình model. PASS, không có browser error; đã xem ảnh result/Settings. Video/report ở `.local/compose-app/startup-browser-20261105-visual/` của worktree đang chạy; đường dẫn file video cụ thể có trong `runtime-verification.json`. Không dùng lượt nhỏ này thay full UI QA, và không che lần harness đọc sai khóa role ở lượt đầu (report cũ giữ riêng).

## 3. Backlog tám tuần được lập như thế nào?

[Excel backlog](Text_to_SQL_Backlog_8_Tuan.xlsx) giữ ba sheet của mẫu: capacity, 24 user stories và 72 tasks. Sáu epic được sửa theo capability thật của repo, gồm phần mẫu chưa nêu đủ: login/OIDC, generic registry, SQL Import, bulk file ingestion, bốn lớp, transformations, quality, model admin, Wren/native executor, knowledge và operational acceptance.

Tài liệu giao việc chi tiết: [mục lục Sprint 1–2](../../sprints/README.md), [Sprint 1](../../sprints/sprint-01-foundation-security.md), [Sprint 2](../../sprints/sprint-02-query-registry-guard.md). Giữ nguyên mã US/task và giờ của Excel, bổ sung acceptance và đường dẫn để thực hiện/review.

| Tuần | Trọng tâm |
|---|---|
| 1 | Contract, nguồn ba engine và OIDC/resource authorization |
| 2 | Query/result thật, registry/discovery và execution guard |
| 3 | Catalog, semantic editor và quản trị model/key |
| 4 | Wren planning, knowledge retrieval và chart/snapshot |
| 5 | SQL Import và bulk upload qua raw/staging/warehouse/mart |
| 6 | DB→DB transformations, quality và AdventureWorksDW projection |
| 7 | Ollama correctness, evaluation độc lập, UI/usability |
| 8 | Tải/recovery/security, reproducible deployment và bàn giao |

Ba adapter thuộc tuần 1 cùng nhau; không mô tả MySQL/SQL Server như phần mở rộng có thể bỏ sau khi demo PostgreSQL. Sau baseline, công việc FE/BE/AI chạy song song theo từng tuần. Đây là lịch tổ chức công việc, không chia sản phẩm thành các phiên bản rút gọn.

Giữ khung mẫu 3 US/tuần, 9 tasks/tuần, mỗi task một owner, mỗi US ≤16h, task ≤6h. Tổng 365 giờ và 403 giờ chưa phân bổ được tính bằng công thức từ WBS. **Các giờ là ước lượng để rà soát/củng cố trên code hiện có, không phải lịch sử thời gian thực hiện, không phải cam kết một nhóm fresher xây toàn bộ nền tảng từ số 0 trong 365 giờ.** Công việc production fault injection hoặc nghiên cứu mới cần được phân rã/ước lượng lại sau spike; quỹ chưa phân bổ không tự chứng minh đủ capacity cho chúng.

Giờ actual/ngày hoàn tất để trống vì không có timesheet đáng tin. “ĐÃ KIỂM CHỨNG” nghĩa task có evidence trong baseline/tài liệu tests cũ; không có nghĩa mọi acceptance được chạy lại ngày 05/11. “MỘT PHẦN” giữ các thiếu sót hiện tại: online chưa chạy, complex SQL chưa ổn định, full localization/visual/usability, backup/restore và production soak. Có 10 US còn ít nhất một task một phần; không dùng tỷ lệ số US để suy ra phần trăm hoàn thiện sản phẩm.

Một gap cụ thể về ngôn ngữ: [providers.tsx](../../../frontend/src/app/providers.tsx) có VI/EN và bảng dịch một phần qua `t(...)`, nhưng [SettingsPage.tsx](../../../frontend/src/pages/SettingsPage.tsx) cùng nhiều màn còn chuỗi tiếng Việt trực tiếp. Vì vậy lựa chọn English cho điều hướng chưa phải UI song ngữ hoàn chỉnh; chưa kiểm toàn catalog, chất lượng dịch người bản ngữ hoặc mọi bố cục ngôn ngữ. Task tài liệu này không thay UI và không tự mở rộng triển khai localization.

## 4. Chỉ đúng code đang dùng Wren Engine

### Điểm nhập SDK và lệnh gọi

Trong [ai-service/semantic_planner.py](../../../ai-service/semantic_planner.py), đây là lời gọi thật:

```python
from wren.engine import WrenEngine

planned = WrenEngine.plan_for_dataset(
    sql=request.sql,
    manifest=request.manifest.model_dump(by_alias=True),
    data_source=data_source,
    session_lease=session_context,
)
```

`plan_for_dataset` là điểm tích hợp **do dự án thêm trong fork**, không phải API upstream nguyên bản. Nó gọi phần implementation ở [nla_planning.py](../../../vendor/upstream/semantic-engine/wren/src/wren/nla_planning.py), dùng `engine.dry_plan(...)` thật; `WrenEngine._plan` của SDK lấy manifest thích hợp, tạo native session và chạy `CTERewriter.rewrite`. Các file gốc quan trọng:

- [engine.py](../../../vendor/upstream/semantic-engine/wren/src/wren/engine.py): `dry_plan`, `_plan`, planning-only boundary.
- [mdl/__init__.py](../../../vendor/upstream/semantic-engine/wren/src/wren/mdl/__init__.py): `get_session_context` nối native `wren-core-py`.
- [cte_rewriter.py](../../../vendor/upstream/semantic-engine/wren/src/wren/mdl/cte_rewriter.py): rewrite mô hình/CTE theo dialect.
- [nla_compaction.py](../../../vendor/upstream/semantic-engine/wren/src/wren/nla_compaction.py): phần app thêm để dọn projection/CTE thừa có kiểm chứng lineage.

Build không chỉ gọi server sản phẩm Wren chạy bên ngoài: [Dockerfile](../../../ai-service/Dockerfile) copy `vendor/upstream/semantic-engine/wren/` rồi `pip install --no-deps /opt/upstream/semantic-sdk`. Python imports package `wren` được cài từ source local này. Tuy nhiên native Rust core hiện dùng **wheel `wren-core-py` đã pin** trong [sdk-requirements.txt](../../../ai-service/sdk-requirements.txt); không được nói toàn bộ Rust core đã được rebuild từ source trong repo.

### Đường chạy qua Java

```text
React gửi câu hỏi
  → Java authorize, lấy physical + semantic context được phép
  → Python chọn context và gọi Ollama/online để tạo Candidate SQL
  → Java nhận candidate và gọi private SemanticPlannerClient
  → Python plan_sql → Wren SDK fork → native session / CTE rewrite
  → fork kiểm lineage + compact wrapper thừa
  → Java kiểm SQL đã rewrite, kiểm lại quyền và deadline
  → native reader executor đọc database
  → lưu snapshot, trả bảng/biểu đồ/SQL thực thi
```

Caller Java: [QueryService.java](../../../backend/src/main/java/dev/nla/QueryService.java), [SemanticPlannerClient.java](../../../backend/src/main/java/dev/nla/SemanticPlannerClient.java), [SqlGuard.java](../../../backend/src/main/java/dev/nla/SqlGuard.java). Planner nhận manifest, không có warehouse credential và không được tự mở connector trong đường này.

**Wren giải quyết gì?** Cung cấp compiler/planner hiểu cấu trúc model và dialect: phân giải tên/model, mở rộng ngữ nghĩa theo manifest, rewrite SQL và cung cấp nền tảng native planning. SDK có thể đưa model vào CTE nên SQL dài hơn; compaction riêng của ứng dụng loại lớp dư trong trường hợp đã xác minh. Chiều dài câu SQL không đo độ đúng, và CTE hợp lý phải được giữ.

**Wren không làm gì thay dự án?** Nó không tự biết “doanh thu thuần” của doanh nghiệp, không train Qwen, không thay OIDC/authorization, không chứng minh câu hỏi và SQL tương đương trong mọi database. Manifest sai về nghiệp vụ vẫn có thể được compiler xử lý hợp lệ. Việc kiểm business meaning và coverage phải có semantic definitions/test oracle đáng tin.

### Các đường dùng kit khác

| Kit/source | Caller thật | Đang dùng / giới hạn |
|---|---|---|
| `wren.memory.WrenMemory` | [knowledge.py](../../../ai-service/knowledge.py) | Index/search schema, metrics và approved examples qua LanceDB; app cung cấp local embedding adapter. |
| `nla_business.py` — phần dự án thêm vào fork | Python business-plan/semantic-assist | Compile structured metrics/dimensions/filter/join; không phải LLM. Ranking/date-role/multi-fact chưa đầy đủ. |
| `nla_transform.py` — phần dự án thêm vào fork | [TransformationPipelineService.java](../../../backend/src/main/java/dev/nla/TransformationPipelineService.java) → Python | Compile phép biến đổi pipeline có giới hạn; Java mới thực thi. |
| Source factories PostgreSQL/MySQL/MSSQL của MCP Toolbox fork | [sources.go](../../../data-tool-runtime/sources.go), local `replace` trong [go.mod](../../../data-tool-runtime/go.mod) | Driver/pool creation cho executor riêng; không chạy toàn bộ MCP tool server. |

Gợi ý câu hỏi ở Home/Query là `DatasetSuggestionService.derive` trong **Java do dự án viết**; endpoint này không gọi Wren hoặc AI. Lấy các cột số/ngày thật rồi ráp câu hỏi theo quy tắc là khả năng đơn giản, không cần một engine hiểu doanh nghiệp. Một gợi ý “tổng MonthNumberOfYear theo ngày” có thể hợp kiểu nhưng vô nghĩa nghiệp vụ; đó là giới hạn cần cải thiện bằng semantic definitions hoặc ranking chất lượng gợi ý, không phải bằng cách gọi nó là AI.

Phân tích caller/provenance đầy đủ có ở [source-fork-runtime-usage.md](../../source-fork-runtime-usage.md). `python3 infra/upstream/verify.py` ngày 05/11 PASS: semantic snapshot 1.233 entries/142.909 code lines, data-tool 2.072 entries/274.208 lines, 9 patch records. Inventory đúng không chứng minh mọi connector/capability được dùng. Không đổi license/notice, không tự cập nhật snapshot theo repository hiện hành trong task này.

## 5. Cần kiểm tra lại gì trong bản nghiên cứu đính kèm?

Không tiếp nhận các số liệu commercial hoặc trạng thái archive/maintenance như sự thật đã benchmark nếu chỉ có một bản tổng thuật. Tài liệu đính kèm không có đầy đủ URL/commit ngay cạnh mọi kết luận; đây là điểm cần hoàn thiện khi đưa vào related work chính thức.

Một số nguồn sơ cấp đã đối chiếu trong đợt này:

| Nguồn | Điều có thể kết luận | Điều chưa kết luận |
|---|---|---|
| [WrenAI repository](https://github.com/Canner/WrenAI) | Repo hiện có `core/`, SDK và governed context architecture. | Không đồng nhất snapshot đã pin của app với main upstream; không suy mọi claim của Wren đã có trong app. |
| [Dex core README](https://github.com/exmergo/dex/blob/main/packages/dex-core/README.md) | Công bố drift theo schema/volume/grain/semantic và reviewable diffs. | Không gọi generic drift detection là đề tài hoàn toàn mới; chưa chạy Dex so sánh thực tế trong phiên này. |
| [mnemiq repository](https://github.com/agenticfabriq/mnemiq) | Có verifier/judge/grader và phân biệt đúng/từ chối/sai. | Không gọi “có semantic verifier” là khác biệt độc quyền; chưa so sánh tỷ lệ lỗi của nó với app này. |
| [nao CLI docs](https://github.com/getnao/nao/blob/main/cli/README.md) | Có test prompts/expected SQL/assertions. | Một golden-query runner không đủ là novelty; chưa chạy nao trên cùng corpus. |
| [Spider 2.0](https://spider2-sql.github.io/) | Benchmark hướng workflow doanh nghiệp, schema lớn và nhiều dialect; bản ICLR2025 chỉ ra khó khăn thực tế. | Không dùng số o1/GPT4o trong bài cũ làm mức SOTA ngày 05/11/2026. |
| [BIRD-CRITIC](https://bird-critic.github.io/) | Có tasks từ lỗi ứng dụng, multi-dialect và tập efficiency. | “SQL debugging/cross-dialect chưa ai làm” là claim không đứng vững. |
| [Zhong et al., EMNLP2020](https://aclanthology.org/2020.emnlp-main.29/) | Đã dùng nhiều database test để xấp xỉ semantic accuracy. | Sinh data phản ví dụ/so kết quả trên nhiều instance tự nó không mới. |

Đây là kiểm tra nguồn và code dự án hiện tại, **chưa là benchmark đối thủ hoặc systematic literature review**. Không suy “chưa thấy trên website” thành “sản phẩm không có”.

## 6. Hướng nên chọn cho chính đề án này

Tên làm việc đề xuất: **“Phát hiện truy vấn phân tích sai ngữ nghĩa bằng hợp đồng metric và dữ liệu phản ví dụ trên PostgreSQL, MySQL, SQL Server.”** Đây là giả thuyết phát triển tiếp, chưa triển khai trong task và chưa được chứng minh có tính mới toàn cầu.

Chọn phạm vi đầu tiên là **join fanout và entity grain/top-N**. Lý do: app có ba engine, semantic model, planner, lineage, evaluator và database runners; corpus của chính app còn lỗi ở nhóm này. Có thể dùng các thành phần hiện có làm baseline và hạ tầng thử nghiệm, dành công sức cho lõi đóng góp thay vì xây thêm một chatbot.

### Ví dụ lỗi nhìn đơn giản nhưng khó bắt bằng cú pháp

Một đơn hàng có `orders.total=100`, hai dòng hàng 40 và 60. Câu hỏi: “Tổng giá trị các đơn có sản phẩm thuộc nhóm X là bao nhiêu?” Nếu cả hai dòng cùng thuộc X:

```sql
SELECT SUM(o.total)
FROM orders o
JOIN order_items i ON i.order_id = o.order_id
WHERE i.category = 'X';
```

SQL hợp lệ, chỉ đọc, đúng bảng/cột, có thể qua cả planner lẫn SQL guard; kết quả là **200**. Đáp án ở grain đơn hàng phải là **100**. Trong câu hỏi đã chốt này, một cách đúng là `EXISTS` hoặc tập order IDs duy nhất trước khi tính tổng; không được mặc định cách sửa đó đúng cho mọi câu hỏi.

Nếu database demo chỉ có một dòng hàng/đơn, câu sai cũng trả đúng 100. Một test execution trên snapshot ấy không phân biệt được hai câu. Dữ liệu phản ví dụ tạo thêm dòng hàng hợp lệ nhưng giữ tổng đơn không đổi sẽ làm lộ lỗi. Phải giữ PK/FK/constraint và business contract, không tạo dữ liệu bất khả thi để “bắt lỗi” một cách giả tạo.

Trường hợp top-N: hai sản phẩm cùng tên, hoặc tổng lượng bằng nhau. `GROUP BY name` có thể gộp hai thực thể khác ID; thêm ID ra kết quả lại có thể vi phạm output mà người dùng yêu cầu. Contract cần ghi entity key, dimension hiển thị, measure, filter, thứ tự và tie rule — không chỉ kiểm SQL có `LIMIT 3`/`TOP 3`.

### Phần cải tiến có thể thử

1. Từ semantic model đã duyệt, tạo **hợp đồng của câu trả lời**: grain, entity key, metric/filter/date role, output columns và ranking. Điều model suy đoán phải cần review hoặc clarification; không biến suy đoán thành ground truth.
2. Phân tích candidate/compiled SQL để lấy những giả định cần chứng minh: join uniqueness, aggregation grain, `COUNT DISTINCT`, NULL behavior, tie ordering.
3. Sinh hoặc chọn các database instance nhỏ thỏa constraint, nhắm đúng giả định: nhiều items cho cùng order, hai entity trùng tên, tie, NULL, kỳ rỗng, ngày ở ranh giới múi giờ.
4. Chạy trên sandbox riêng, không biến đổi warehouse production. Kiểm oracle/invariants và so cross-engine với precision/timezone contract rõ ràng.
5. Trả `VERIFIED_FOR_TESTED_CASES`, `COUNTEREXAMPLE_FOUND` hoặc `UNKNOWN` kèm witness và giới hạn. Không gọi vài lần test PASS là formal proof của mọi SQL.
6. Cho người quản trị xem phản ví dụ, sửa semantic definition hoặc query, lưu thành regression case để lần sau không tái phạm.

Các bước trên có related work gần: TestSuiteEval, mnemiq, Dex, nao và SQL differential/metamorphic testing. Đóng góp phải nằm ở **kết hợp/hệ thuật toán/loại lỗi/điều kiện chưa bao phủ được đo cụ thể**, ví dụ phát hiện grain/top-N sai trên model nhỏ và ba dialect với ngân sách thấp hơn, không ở việc đặt tên một “verifier” mới.

Nếu đối thủ đã làm tốt toàn bộ nhóm join/top-N, chuyển sang một câu hỏi hẹp khác có evidence: metric policy đổi nhưng schema giữ nguyên; date role `ordered_at`/`paid_at`/`refunded_at`; phát hiện semantic contract cũ và khoanh vùng câu trả lời cần tính lại. Hướng temporal semantics có chiều sâu nhưng tốn domain oracle và versioning hơn, không nên làm đồng thời ngay từ đầu.

## 7. Tìm vấn đề còn tồn đọng theo quy trình nào?

### A. Từ khách hàng và workflow thương mại

Chọn một nhóm người dùng và một quyết định: ví dụ analyst bán lẻ đối chiếu doanh thu đơn hàng/hoàn tiền theo tuần. Phỏng vấn 5–8 người **nếu tiếp cận được**, hỏi sự cố gần nhất, dữ liệu/câu hỏi đã dùng, cách phát hiện và công sức sửa. Xin consent và dữ liệu đã khử nhạy cảm; chưa có khách hàng không được ghi như đã phỏng vấn.

Tạo “failure ledger” với các trường: câu hỏi, đúng nghĩa là gì, input/schema/semantic version, SQL/output sai, nguyên nhân, tool/model/version, người xác nhận, tần suất, tác động, workaround, khả năng trả tiền. Một lỗi đau thật được tái hiện đáng giá hơn 20 ý tưởng chatbot chưa kiểm chứng.

Kiểm trade-off thương mại: công cụ có tính năng nhưng setup cần nhiều ngày, domain expert phải sửa mọi metric, dữ liệu không được rời máy, latency quá lâu, chi phí verification quá cao, hoặc cảnh báo sai quá nhiều. Đây có thể là khoảng trống triển khai/phân khúc, dù thuật toán gốc không mới.

### B. Từ paper, repository và limitations

Tìm theo loại lỗi thay vì chỉ tên sản phẩm: `text-to-SQL semantic correctness join fanout`, `top-k entity grain`, `selective prediction risk coverage`, `semantic drift effective date`, `SQL counterexample generation`, `metamorphic testing SQL`, `cross-dialect conformance`. Dùng Scholar/Semantic Scholar, ACL Anthology, VLDB/SIGMOD/ICDE, arXiv; lần citations xuôi/ngược của paper gần nhất. Preprint, paper peer-reviewed và marketing phải gắn nhãn khác nhau.

Đọc Issues/limitations/tests và phần code chạy thực. Một issue có thể đã đóng hoặc chỉ là bug một implementation; kiểm lại version/commit trước khi lấy làm đề tài. Không dùng stars, số connector hoặc số dòng code làm thước đo đã giải quyết bài toán.

Lập ma trận: **loại lỗi × giả định × dữ liệu × engine × language × model × quyền × ngân sách × cách kiểm**. Chỉ nghiên cứu những ô có ý nghĩa cho người dùng, không ghép nhiều điều kiện ngẫu nhiên chỉ để tạo vẻ “chưa ai làm”.

### C. Dùng thí nghiệm để loại ý tưởng yếu

Trước tiên chọn khoảng 12 intent để tìm failure có thể tái hiện. Dùng các baseline thực sự chạy được: prompt+schema đơn giản, app hiện tại dùng Wren, và ít nhất một implementation evaluator/verifier gần nhất. SaaS không có trial hoặc quyền test ghi “chưa tiếp cận”, không ghi là không hỗ trợ.

Cho mọi hệ cùng schema, semantic facts, model và budget khi muốn đo verifier; khi đo toàn sản phẩm thì cho cấu hình theo khuyến nghị nhưng ghi setup/cost khác nhau. Pin commits/model IDs/config; giữ cả timeout, refusal, extra/missing columns và sai số thực; không chỉnh oracle cho khớp output. Giữ domain/intent holdout để tránh chỉ vá theo bộ đề.

Nếu failure có thật và đáng giải quyết, thiết kế nghiên cứu lớn hơn. Ví dụ **20 intent × 3 engine × 4 data variants × 3 repetitions** là 720 SQL executions/mỗi phương án. Nếu generate candidate một lần rồi kiểm trên bốn variants, cần khoảng 180 generation calls, chưa tính judge/correction. Phải ghi tổng request/token/latency và hạn mức trước khi chạy, không nhầm 720 execution với 720 lần inference.

Giữ development set riêng khỏi holdout; so ablation tắt/bật retrieval, native planning, compiler contract và counterexample stage. Không so bản đề xuất dùng model mạnh/context đầy đủ với baseline model yếu/context thiếu rồi quy lợi ích cho thuật toán.

Đo ít nhất:

- Correct answers / tất cả câu hỏi; coverage = số câu được trả / tổng câu hỏi.
- Wrong accepted / số câu đã trả, đồng thời báo Wrong accepted / tổng câu hỏi; so risk tại coverage tương đương để tránh từ chối tất cả rồi báo accuracy cao.
- False rejection, `UNKNOWN` và verification unavailable tách riêng.
- Lỗi phát hiện được theo loại; độ đúng/cost của witness; precision/recall chỉ khi có oracle được duyệt.
- Model/embedding/judge calls, bytes/tokens nếu provider cung cấp, p50/p95 latency, setup và thời gian con người sửa.
- Độ ổn định qua nhiều seed/lượt; confidence intervals cho tỷ lệ, không coi ba engine của cùng intent là ba câu hỏi độc lập.

Chốt trước tiêu chí go/no-go cùng giảng viên: chẳng hạn giảm wrong acceptance tại coverage/budget cố định, thay vì chỉ tăng raw execution accuracy. Các ngưỡng cụ thể phải dựa pilot và thời gian có thật; báo cáo này không bịa một mức tăng 20% đã đạt.

## 8. Quyết định thực tế nên làm ngay

Tôi đề nghị **giữ ứng dụng hiện có làm testbed; dành nhánh nghiên cứu riêng cho grain/top-N correctness**. Không tiếp tục mở hàng chục connector chỉ để khác sản phẩm mẫu. Ba việc đầu là:

1. Chọn một domain thật và viết rõ 10–12 yêu cầu nghiệp vụ có người xác nhận; thu failure ledger từ app và baseline gần nhất.
2. Tạo vài phản ví dụ nhỏ cho mỗi lỗi; công khai cách tái hiện và những ca tool hiện có đã xử lý đúng để tránh cherry-pick.
3. Chỉ sau đó chọn phương pháp nâng cấp, scope và tên đề tài. Nếu không tìm thấy failure sau pilot, đổi giả thuyết hoặc đóng góp dưới dạng replication/benchmark, không cố tuyên bố “chưa ai làm”.

Một cách diễn đạt đóng góp có thể bảo vệ được là: **“Trong các điều kiện A/B/C, cơ chế X giảm lỗi D so với baseline Y với cùng ngân sách Z, được kiểm chứng trên bộ T.”** Chỉ dùng câu đó sau khi có số đo. Đây là cơ sở vững hơn cho cả đề án và ý tưởng thương mại so với cam kết giải quyết trọn Text-to-SQL toàn cầu.
