# Giao việc và nghiệm thu Sprint 1–2

Đối chiếu ngày **05/11/2026** với [backlog 8 tuần](../reports/2026-11-05/Text_to_SQL_Backlog_8_Tuan.xlsx), application baseline `b4732f15deaef7aad7a76c0b606597b35ffcd808`. Đây là tài liệu xác định **phải hoàn thành gì và nghiệm thu bằng cách nào**, không phải biên bản xác nhận vừa chạy lại mọi kiểm thử.

| Tài liệu giao việc | User stories / tasks | Đầu ra cuối sprint | Giờ ước lượng FE / BE / AI–Data |
|---|---|---|---|
| [Sprint 1: Contract, database, OIDC và quyền](sprint-01-foundation-security.md) | US-1.1…1.3; 9 tasks | Ba service chung contract; ba DB Chinook thật; shell/selector và login/resource authorization hoạt động | 15 / 15 / 15 = 45h |
| [Sprint 2: Query, registry và SQL guard](sprint-02-query-registry-guard.md) | US-2.1…2.3; 9 tasks | Query/result/history thật trên ba engine; đăng ký nguồn tổng quát; SQL bị kiểm duyệt trước execution | 15 / 16 / 15 = 46h |

Tuần là lịch tương đối, không phải lịch sử thực hiện hoặc phiên bản sản phẩm. Giờ kế thừa Excel là ước lượng rà soát/củng cố **trên code hiện có**, không phải cam kết viết mới toàn bộ trong 91h. Phần lớn code đã có; nhận task phải kiểm tra, giữ phần đúng và hoàn thiện gap, không xóa để dựng skeleton lại. Scope toàn dự án vẫn theo [scope](../scope.md), [implementation rules](../implementation-rules.md) và [acceptance](../acceptance.md).

## Đọc trước khi nhận việc

- Chung: [AGENTS](../../AGENTS.md), [README](../../README.md), [architecture](../architecture.md), [contracts index](../contracts/README.md), [development plan](../development-plan.md), [security](../security.md), [task template](../task-template.md).
- FE: [role](../roles/fe.md), [prompt nguồn](../prompts/01-frontend.txt), [UI reference](../ui-reference.md), [hướng dẫn frontend](../../frontend/AGENTS.md).
- BE: [role](../roles/be.md), [prompt nguồn](../prompts/02-backend.txt), [hướng dẫn backend](../../backend/AGENTS.md), [infra](../../infra/AGENTS.md).
- AI/Data: [role](../roles/ai-data.md), [prompt nguồn](../prompts/03-ai-data.txt), [hướng dẫn AI](../../ai-service/AGENTS.md), [data](../../data/AGENTS.md), [nguồn dữ liệu](../data-sources.md).

Đọc prompt nguồn để hiểu yêu cầu, áp dụng các điều chỉnh đã chốt; không lấy prompt làm task phát sinh ngoài scope sprint. Contract thay đổi phải cập nhật đồng thời consumers/fixtures, không tự tạo bản riêng cho từng role.

## Các đường dẫn mở ứng dụng

Các link này chỉ dùng sau khi stack đã chạy trên **máy đang mở trình duyệt**, có phiên OIDC và quyền phù hợp:

| Đích | Link trực tiếp | Dùng trong sprint |
|---|---|---|
| Trang chủ, shell và hai selector | [Trang chủ](http://127.0.0.1:4173/) | 1 |
| Quản lý warehouse | [Warehouses](http://127.0.0.1:4173/warehouses) | 1–2 |
| Query workspace | [Truy vấn](http://127.0.0.1:4173/query) | 2 |
| Lịch sử đã lưu | [History](http://127.0.0.1:4173/history) | 2 |
| Physical catalog | [Bảng](http://127.0.0.1:4173/catalog/tables) | 1–2 |
| Gợi ý/ví dụ theo dataset | [Ví dụ](http://127.0.0.1:4173/catalog/examples) | 2 |
| Điểm vào source wizard | [Nạp dữ liệu](http://127.0.0.1:4173/ingestion) | 2: đăng ký nguồn, không phải nghiệm thu bulk ingestion |
| Cấu hình hiện tại | [Settings](http://127.0.0.1:4173/settings) | Xem metadata; full model administration thuộc sprint sau trong backlog |
| Keycloak | [IdP](http://127.0.0.1:8180/) | 1: ứng dụng tự redirect qua login, không cần tự tạo user trong admin console |

API Java: `http://127.0.0.1:8085/api/v1`. Link API không tự gắn bearer token; mở URL bị 401 không tự chứng minh lỗi backend. Không tạo link có token/key/password trong query string. Không mở trực tiếp Python hoặc database cho browser.

## Chuẩn bị máy và chạy stack

Đường chạy local đã kiểm chứng: macOS/Docker Desktop, Git, Python ≥3.11, Docker Compose ≥2.30. Full application chạy trong containers; host Java/Node chỉ cần khi tự chạy tests/build ngoài Docker. Windows/Linux/native ARM cần kiểm riêng host mapping Ollama và image `linux/amd64`; không mặc định đã pass.

Từ bản clone mới, đứng ở repository root:

```bash
git clone https://github.com/toannnnq1424/text-to-sql.git
cd text-to-sql
python3 infra/local/compose.py up
python3 infra/local/compose.py status
```

Lệnh `up` trên clone mới tự tạo cấu hình riêng, provision sample pin/checksum, tạo IdP, build app và register sources. Không chạy `configure` trước khi clone mới có cấu hình database. Không cần copy `.local/` của tác giả. Nếu đã có stack/dữ liệu đang dùng, đọc [runbook Docker](../docker-local.md) trước khi provision; không xóa volumes để vượt lỗi.

Nếu dùng Ollama, cài/mở [ứng dụng Ollama](https://ollama.com/download), rồi **trước lệnh `compose.py up`**:

```bash
ollama pull qwen3:4b
ollama pull embeddinggemma:300m
python3 infra/local/ollama.py activate
```

Chi tiết: [Ollama local](../ollama-local.md). DETERMINISTIC không cần Ollama, không là bằng chứng gọi AI. Không yêu cầu key online cho nghiệm thu local này; không gọi key online hiện có nếu chưa được giao.

Đăng nhập `nla-admin` bằng tài khoản riêng trong `.local/oidc/accounts.json` của checkout quản lý stack. Registry IDs ở `.local/compose-app/registry.json`; không copy ID của máy khác vào app. Dùng fixture/tài khoản thử trong môi trường QA cô lập cho negative tests và không quay plaintext secrets.

## Nguồn tái sử dụng phải ghi trong bàn giao

Đề án dùng **Wren Engine** (`Canner/wren-engine`) như SDK planning từ source fork và native `wren-core-py` wheel đã pin; dùng **MCP Toolbox for Databases** (`googleapis/mcp-toolbox`) như module source factories/pools trong executor Go riêng. Không tự xây lại hoặc mô tả các implementation kế thừa như thành quả tự viết.

Mỗi sprint report chỉ rõ phần kit đã được gọi trong scope sprint, phần app viết thêm và phần chưa kích hoạt; dẫn [bản đồ caller](../source-fork-runtime-usage.md), [snapshot identity](../integrations/reviewed-snapshots.json) và [patch manifest](../integrations/full-source-patches.json). Source nằm trong repo không đồng nghĩa chạy toàn bộ sản phẩm Wren/MCP hoặc đã hỗ trợ mọi connector. Mở rộng nghiên cứu phải có baseline/case tái hiện/phép đo; không quy lỗi model/app thành giới hạn upstream.

## Biên bản phải nộp cuối mỗi sprint

Lưu báo cáo Markdown theo sprint, kèm:

1. Commit/SHA, môi trường, phiên bản images/model và role/resource grants dùng thử.
2. Từng task và AC: PASS / FAIL / BLOCKED / NOT RUN, lệnh hoặc thao tác, evidence, giới hạn.
3. Test unit/contract, DB integration và UI thật tách riêng; fixture/MSW không là evidence tích hợp.
4. Screenshot/video UI có dữ liệu thật, timecodes và API/query IDs đã khử thông tin nhạy cảm. Mọi thao tác browser do agent thực hiện phải được quay video theo yêu cầu người dùng. Runner cũ không có `recordVideo` không tự đáp ứng mục này.
5. Kiểm ngôn ngữ: VI/EN là lựa chọn hiện có; report riêng catalog/call sites, layout/tương tác và chất lượng dịch. Mới dịch navigation chưa phải toàn UI song ngữ; không đánh dấu PASS nếu chưa đủ. Bản dịch còn thiếu là gap phải xử lý trong phần UI đã nhận, không đẩy đến nghiệm thu cuối.
6. Thông tin reuse/đóng góp như mục trên, việc còn thiếu và cập nhật [work log](../work-log.md). Sau commit/push đối chiếu SHA local/remote.

Các document Sprint 1–2 là checklist giao việc. Chỉ sửa tài liệu trong lượt soạn này; không tự chạy lại security mutations, provision hoặc các test làm đổi IdP/registry/warehouse. Evidence cũ được tham chiếu phải ghi đúng ngày và phạm vi.
