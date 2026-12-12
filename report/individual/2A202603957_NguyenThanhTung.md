# Báo cáo cá nhân · Day26 Release gate — Nguyễn Thanh Tùng-2A202603957

> Lưu tên file khi nộp: `2A202603957_NguyenThanhTung.md`  
> Mọi nhận định phải dẫn bằng chứng của chính bạn: trace id, version/digest, metric trong report, dòng audit. Không đưa key hay dữ liệu cá nhân thật vào báo cáo.

## 1. Thông tin

- Họ tên: Nguyễn Thanh Tùng
- MSSV (trùng `student.yaml`): 2A202603957
- Email: thtung13102004@gmail.com
- Link repository: https://github.com/wewewewe07/K5-Track2-DAY26-NguyenThanhTung-2A202603957-LLMOps-AgentOps-Release-Observability
- Dataset version (in ra khi chạy `eval`): `ds-d6446c2fe3`
- Hệ điều hành / Python: Windows / Python 3.13.7

## 2. CP1 — Trace agent ADK

- Trace Example 1 (span tool), Example 2 (tên/tag/metadata), Example 3 (span từng agent), Example 4 (score), mỗi trace ghi trace id + ảnh hoặc link:
  - Example 1 (span tool `say_hello`): `3b797ee7c0900335b6409beaf945ca4d` — ảnh: `submission/evidence/cp1-trace-example1.png`
  - Example 2 (tên `hello-agent-request`, tag, metadata): `2e35287ba87d15c2c9c092ae2bdfb2eb` — ảnh: `submission/evidence/cp1-trace-named.png`
  - Example 3 (`research-pipeline`, span từng agent + 231 tokens): `4549cf2cfd5267ada2b2e60da57094cf` — ảnh: `submission/evidence/cp1-trace-pipeline.png`
  - Example 4 (`adk-request`, score `user-feedback = 1.00`): `64a3ddf7f8a0d48ba6f9e5fc14783764` — ảnh: `submission/evidence/cp1-trace-score.png`
- Vì sao Example 2 phải dùng `run_async()`: `runner.run()` chạy vòng lặp event trong thread/event-loop tách biệt nên không kế thừa OpenTelemetry context từ `with propagate_attributes(...)`; `runner.run_async()` chạy trực tiếp trong cùng async context nên span con nhận được `trace_name`, `tags`, `metadata`.

## 3. CP2 — Release unit và baseline

- Digest của v1: `sha256:417e8368e80dc27a` (version `v1`, label Langfuse `v1-417e8368`)
- Trường nào nằm trong digest, trường nào không, vì sao: `PINNED_FIELDS = ("model", "params", "prompt", "tools")` nằm trong digest vì đây là các trường quyết định trực tiếp hành vi của trợ lý. Các trường mô tả (`name`, `description`, `commit_message`) không nằm trong digest để tránh đổi hash khi chỉ sửa mô tả.
- Metric baseline v1 (score và từng field, json_valid, tool_error, p95, cost) — từ `submission/reports/eval-v1-417e8368.json`:
  - `score`: `75.0%` (`0.75`)
  - `category_acc`: `100.0%` | `priority_acc`: `45.0%` | `escalate_acc`: `80.0%`
  - `json_valid_rate`: `100.0%`
  - `tool_error_rate`: `0.0%`
  - `p95_latency_ms`: `1073.5 ms`
  - `cost_per_item_usd`: `$0.000064`
- Field yếu nhất và 2 trace minh họa (trace id + ticket id + output sai ở đâu):
  - Field yếu nhất: `priority` (`45.0%`). Ảnh lọc theo version: `submission/evidence/cp2-langfuse-filter-v1.png`.
  - Trace 1: `789f3b62e7c6c7095fa55b8baa7068f8` (ticket `T002`) — gán sai `priority` (`P3` thay vì `P2`).
  - Trace 2: `9ece382c050137d245f14bc8a34de7e0` (ticket `T016`) — gán sai cả `priority` và `escalate`.
- Điều gì xảy ra khi sửa `v1.yaml` sau khi đã đăng ký, và vì sao như vậy là đúng: CLI báo lỗi digest không khớp với `registry.json` và chặn chạy — đúng vì version đã đăng ký phải bất biến để rollback khôi phục chính xác bản đã chạy.

## 4. CP3 — Eval gate

- Lần INCONCLUSIVE:
  - Lệnh: `python src/run.py eval --bundle release/bundles/v1.yaml --limit 10` (rồi chạy gate so với baseline `n=20`).
  - Kết quả: `GATE (gate-v1): INCONCLUSIVE` (exit code `2`). Log: `submission/evidence/cp3-gate-inconclusive.txt`.
  - Lý do: candidate `n=10 < min_samples=15`.
- Lần thử với bundle `scratch/`:
  - Lệnh / cấu hình: chạy với `scratch/v1-temp.yaml` (`temperature: 0.9`), khiến score tụt từ `75.0%` xuống `66.7%` (`cat 90.0%`, `pri 40.0%`, `esc 70.0%`).
  - Kết quả: `GATE (gate-v1): FAIL`. Log: `submission/evidence/cp3-gate-scratch.txt`.
  - Check nào hỏng/đạt: hỏng `score_drop = 0.0833 > 0.02` (4 check còn lại OK).
- INCONCLUSIVE khác FAIL thế nào, vì sao không được coi là PASS: `FAIL` là đủ bằng chứng nhưng có ít nhất một check vi phạm ngưỡng; `INCONCLUSIVE` là chưa đủ bằng chứng (`n < 15` hoặc `judge_coverage < 0.9`) nên không kết luận được chất lượng — tuyệt đối không được coi là `PASS` để tránh lọt bản lỗi khi thiếu dữ liệu.
- Vì sao `score_drop` so với baseline: Để bắt được trường hợp tụt chất lượng tương đối so với bản đang chạy production (tụt vài điểm phần trăm dù vẫn nằm trên ngưỡng tuyệt đối).

## 5. CP4 — Candidate và phát hành

- Bạn sửa gì trong `v2.yaml`, nhắm vào điểm yếu nào ở CP2: Trong `v2.yaml` (`sha256:15c11cf43b6c1426`), giữ `model: logix-mini`, giảm `temperature: 0.2 -> 0.1`, bổ sung luật phân loại `P1/P2/P3`, luật `escalate` và ví dụ minh họa trong prompt để khắc phục hai field yếu ở CP2 là `priority` (`45.0%`) và `escalate` (`80.0%`).
- Metric v1 → v2 (từ `rel-b2a39c45ff`):

| Metric | v1 | v2 |
|---|---|---|
| score | 75.0% | 93.3% |
| category / priority / escalate | 100.0% / 45.0% / 80.0% | 100.0% / 85.0% / 95.0% |
| p95 latency | 1073.5 ms | 1120.7 ms |
| cost / item | $0.000064 | $0.000081 |

- Đánh đổi cost/latency so với giới hạn trong policy: `p95_latency_ratio = 1.0440` (tăng ~4.4%, dưới ngưỡng `1.3`), `cost_ratio = 1.2656` (tăng ~26.6%, dưới ngưỡng `2.0`). Mức tăng nằm trong giới hạn cho phép so với mức cải thiện chất lượng lớn.
- Release `paused` (judge-timeout) và `promoted`:
  - `paused`: `rel-1d5a27bdb7` — evidence: `submission/reports/rel-1d5a27bdb7-gate.json`
  - `promoted`: `rel-b2a39c45ff` — evidence: `submission/reports/rel-b2a39c45ff-gate.json`
- Link PR có check `eval-gate` xanh: [Link PR](https://github.com/wewewewe07/K5-Track2-DAY26-NguyenThanhTung-2A202603957-LLMOps-AgentOps-Release-Observability/pull/1) (ảnh: `submission/evidence/cp4-pr-green.png`)
- So sánh trace v1 và v2 trên cùng một ticket (`T002`):
  - v1 (`789f3b62e7c6c7095fa55b8baa7068f8`): `priority: "P3"` (sai)
  - v2 (`48643c5f0228d54c5dda76ca6589e19e`): `priority: "P2"` (đúng)
  - Ảnh: `submission/evidence/cp4-trace-v1-vs-v2.png`

## 6. CP5 — Báo cáo sự cố hotfix

- **Timeline** (giờ, sự kiện, release id — UTC từ `audit_log.jsonl`, GMT+7 = +7h):
  - `09:52:50Z` (`16:52:50 GMT+7`): `rel-e0bf3f26b4` — `v3-hotfix` (`sha256:c5de344120acb03b`) bị gate đánh giá `FAIL` -> `blocked`.
  - `10:12:50Z` (`17:12:50 GMT+7`): `rel-e6c1315772` — thực hiện `override-promoted` lên `v3` (`emergency-promotion-v1`, ticket `INC-001`, lý do `"Sales yeu cau len gap"`).
  - `10:12:56Z` (`17:12:56 GMT+7`): `rel-2b7bf42571` — phát hiện regression chi phí/độ trễ sau `eval --label production`, thực hiện `rolled-back` về `v2` (ticket `INC-001`).
- **Thay đổi trong hotfix** (`diff` với v2): Đổi `model` từ `logix-mini` sang `logix-pro`.
- **Nguyên nhân gốc** và chuỗi bằng chứng:
  - Trường bị đổi: `model` (`logix-mini` -> `logix-pro`). Dù chất lượng cao (`score = 95.0%`, `json_valid_rate = 100%`, `tool_error_rate = 0%`), model lớn làm chi phí và độ trễ tăng vọt.
  - Biểu hiện trong trace:
    - Ticket `T002`: `2d7a64930f420928f551e328ef32c057` — latency `1903.6 ms`, cost `$0.0013725` (ảnh: `submission/evidence/cp5-trace-hotfix-1.png`).
    - Ticket `T010`: `86fd05891b6fbe34d440372676f9b482` — latency `1975.9 ms`, cost `$0.00137` (ảnh: `submission/evidence/cp5-trace-hotfix-2.png`).
  - Check gate hỏng (`rel-e0bf3f26b4-gate.json`):
    - `p95_latency_ratio = 1.7568 > 1.3` (`1968.9 ms` vs `1120.7 ms`)
    - `cost_ratio = 16.7284 > 2.0` (`$0.001355` vs `$0.000081` — đắt gấp `16.7` lần)
- **Nếu policy chỉ có ngưỡng tuyệt đối**, lỗi này có bị bắt không? (dẫn số): Không, vì `json_valid_rate = 1.0 >= 0.95`, `tool_error_rate = 0.0 <= 0.05` và `score = 0.95` cao hơn cả `v2` (`0.9333`). Chỉ các check tương đối so với baseline (`p95_latency_ratio`, `cost_ratio`) mới bắt được.
- **Override:** Mã `emergency-promotion-v1`, reason `"Sales yeu cau len gap"`, ticket `INC-001`. Override nên được kiểm soát bằng người duyệt độc lập (two-person approval), bắt buộc gắn ticket sự cố hợp lệ, giới hạn thời gian hiệu lực (TTL) và tự động cảnh báo/rollback nếu vượt ngưỡng chi phí/độ trễ trên production.
- **Rollback:**
  - Lệnh: `python src/run.py rollback --to-version 2 --reason "Phat hien regression sau override" --ticket INC-001`
  - Thời gian thực hiện: chưa tới 1 giây (chỉ dời nhãn `production` trong `registry.json` về `v2`).
  - Vì sao nhanh hơn rollback code: không phải build, đóng gói hay deploy lại toàn bộ dịch vụ/mã nguồn.
- **Phòng ngừa:** Yêu cầu chạy Canary hoặc auto-rollback sau khi Overide
- Link PR có check `eval-gate` đỏ: [Link PR](https://github.com/wewewewe07/K5-Track2-DAY26-NguyenThanhTung-2A202603957-LLMOps-AgentOps-Release-Observability/pull/2) (ảnh: `submission/evidence/cp5-pr-red.png`)

## 7. Bonus (bỏ trống nếu không làm)

- B1 — Canary:
- B2 — Drift:

## 8. Khó khăn và cách xử lý

- **Lỗi 429 `RESOURCE_EXHAUSTED` ở CP1:** Khi chạy `python src/part1_adk_tracing.py` với `gemini-3.6-flash`, Example 1–3 chạy xong thì Example 4 bị chặn do vượt giới hạn 5 requests/phút của Free Tier (`GenerateRequestsPerMinutePerProjectPerModel-FreeTier`). Cách xử lý: Đổi `GEMINI_MODEL` trong `.env` sang `gemini-3.5-flash-lite` và chạy lại thành công đủ 4 example. *(Lưu ý: nếu đính kèm log thực tế, chỉ giữ thông báo lỗi/mã trạng thái và tuyệt đối che API key/thông tin nhạy cảm).*
- **Ghi đè report baseline ở CP3:** Chạy `eval --bundle release/bundles/v1.yaml --limit 10` làm ghi đè file `submission/reports/eval-v1-417e8368.json`. Cách xử lý: Chuyển file `n=10` sang `scratch/eval-v1-limit10.json` và chạy lại `python src/run.py eval --label production` để khôi phục baseline `n=20`.
- **Tối ưu `v2.yaml` ở CP4:** Bản thử đầu tiên dù `PASS` gate nhưng `priority_acc` vẫn dậm chân ở `45.0%` (`score` `75.0%`) do format `P1 (khẩn cấp):` và tách dòng `escalate`. Cách xử lý: Viết rõ `P1: ...`, `P2: ...`, `P3: ...`, gộp điều kiện `escalate` với `nếu` trên cùng 1 dòng và thêm `Ví dụ:`, giúp `priority_acc` tăng từ `45.0%` lên `85.0%` và `score` đạt `93.3%`.

## 9. Tự đánh giá

- Điểm tự chấm theo `RUBRIC.md` (C1–C6, bonus):
  - C1 (CP1): `10/10`
  - C2 (CP2): `15/15`
  - C3 (CP3): `25/25`
  - C4 (CP4): `20/20`
  - C5 (CP5): `20/20`
  - C6 (Báo cáo & nộp bài): `10/10`
  - Tổng điểm chính: `100/100` (Bonus B1, B2: `0/10` — không làm)
- Điều bạn học được nhiều nhất: Hiểu cách đóng gói `prompt` + `model` + `params` + `tool` thành release unit bất biến có digest; phân biệt `INCONCLUSIVE` với `PASS`/`FAIL`; thiết kế eval gate so sánh tương đối với baseline để bắt regression về chi phí/độ trễ (như vụ `v3-hotfix` tăng cost `16.7` lần); và rollback tức thì bằng cách dời nhãn `production`.

## 10. Tài liệu tham khảo

- Tài liệu đã dùng: Slide bài giảng Day26 (LLMOps & AgentOps); các file hướng dẫn trong repo (`README.md`, `CHECKPOINTS.md`, `RULES.md`, `RUBRIC.md`, `SUBMISSION.md`); Langfuse Cookbook *"Observability for Google ADK"*.
- Công cụ AI đã dùng, dùng cho phần nào: Antigravity (Gemini) — hỗ trợ hướng dẫn quy trình CP0–CP5, giải thích lỗi, tổng hợp thông tin.