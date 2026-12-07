# LAB 21 · Báo cáo (1 trang)

Nhóm: Đặng Đức Minh (2A202603886) · Máy: Colab L4 (bf16) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DangDucMinh-2A202603886-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1EeBM2jFk7XdG-I1Pr0QGhrQubW31hSi-?usp=sharing · Công cụ AI đã dùng: Google Antigravity

## 1 · Mask audit
Chỉ phần quyết định cuối của mỗi lượt assistant (`<tool_call>…</tool_call><|im_end|>`, `37 / 1194` token trên mẫu `A-0002` bước 3/4 và `34,400 / 1,118,648` token = `3.08%` trên toàn bộ tập train) được tính loss. Toàn bộ system prompt, câu hỏi người dùng, các lượt lịch sử và kết quả tool (`<tool_response>`) đều bị mask (`-100`) vì tool result là phản hồi từ môi trường; tính loss lên chúng sẽ dạy model tự bịa kết quả tool, còn mode `everything` (`1194` token) ép model học cả context tĩnh lẫn các lượt giữa có template `<think>` lệch với lúc inference.

## 2 · Train
Config: LoRA `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, `effective_batch=8`, `dropout=0.05`, `max_length=1536`, `seed=21` · rows: 1,040 (từ 727 trajectory PASS sau khử trùng, split theo `task_id`) · thời gian: 5.5 phút (331.1 giây, 130 bước, 10,092,544 trainable params / 606,142,464 total params).
Training loss giảm đều từ `0.6819` (step 5) xuống `0.0056` (step 130), cho thấy adapter khớp tốt với phân phối token quyết định trên tập train, nhưng loss thấp không chứng minh model làm đúng quy trình nhiều bước trên dữ liệu unseen nên chỉ có kết quả đánh giá dev ở bước 3 mới kết luận được.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (0.2667) | 13245 |
| adapted | zero | 0.98 (0.9833) | 3415 |
| regression: contract còn lại | base → adapted | 0.17 (0.1667) → 0.42 (0.4167) | |

Kết luận: Train LoRA SFT thắng áp đảo prompt tốt nhất của base (`few`, vì `zero` chỉ đạt `0.08` pass^k) trên contract `tool`: `pass^k` tăng từ `0.27` lên `0.98` (`pass^1`: `0.30` → `0.9944`, chỉ 1/180 lượt sai ở `A-0346`) đồng thời giảm `tokens / solved` gần 3.9 lần (`13245` → `3415`) do không cần nhét 4 ví dụ vào prompt (`1919` → `1056` prompt tok/call) và tỷ lệ pass rất cao. Trên contract không được train (`sql`, prompt `few`), adapter không bị suy giảm mà còn tăng từ `0.17` lên `0.42` (`+0.25`), chủ yếu nhờ khả năng tuân thủ format ```` ```sql``` ```` tăng từ `0.73` (base sai format 48 lượt) lên `1.00`.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, 30 task đầu) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Trên 30 task dev đầu (`k = 3`, `same_task_ids = true`), cả 3 bản GGUF (`f16`, `Q8_0`, `Q4_K_M`) đều giữ nguyên `pass^k = 1.00` (`pass^1 = 1.00`, `format = 1.00`) không mất điểm so với trước export, trong khi `Q4_K_M` giảm dung lượng từ `1198.2 MB` xuống `396.7 MB`. File GGUF có mang theo chat template (`template_in_gguf = true`) và server chạy với `chat_template_kwargs` (`enable_thinking=false`) khớp với lúc đánh giá HF.

## 5 · Điều chúng tôi chưa chắc
Phép đo chỉ chạy trên 60 dev task mỗi contract (và slice 30 task ở bước 4) với `k = 3`, `temperature = 0.7`, một seed train (`21`) và một cấu hình LoRA cố định; chưa thử `--many` cho base hay `--no-template-kwargs` khi export. Ngoài ra dữ liệu LogiX-VN là synthetic theo các mẫu câu cố định, nên điểm `0.98` trên dev không đảm bảo model tổng quát tốt với các yêu cầu ngoài phân phối hoặc các truy vấn SQL phức tạp (ở regression SQL, adapted vẫn sai nội dung kết quả ở 55% lượt chạy).
