# LAB 21 · Báo cáo

**Người thực hiện:** Nguyễn Hữu Tiến · **Lớp:** L3A · **MSSV:** 2A202603598
**Repo:** `K5-L3A-Track3-Day21-NguyenHuuTien-2A202603598-LoRASFT`
**Đường:** LogiX · **Model:** `Qwen/Qwen3-0.6B` · **Máy:** Google Colab Tesla T4
**Adapter:** live, tự train · **Công cụ AI đã dùng:** ChatGPT/Codex để rà soát repo, hướng dẫn chạy và soạn báo cáo từ kết quả thực nghiệm.
**Link adapter/GGUF:** [Google Drive · lab21-final](https://drive.google.com/drive/folders/16XpZx3RXQikUWHCfX48QQeNQ2zwljLwH?usp=drive_link) (gồm `n21-lora` và ba file GGUF).

## 1 · Mask audit

Ở row A-0002, chỉ quyết định assistant cuối `<tool_call>…</tool_call><|im_end|>` mang loss: 37/1194 token, tức 3,1%. Tool result là quan sát do môi trường trả về, nên giữ làm ngữ cảnh nhưng không dạy model tự sinh nó. Prompt inference là prefix của row training; chi tiết và nhận xét ở `submission/mask_audit.md`.

## 2 · Dữ liệu và train

Pipeline lọc trajectory theo verdict PASS (1058 → 782), khử trùng (→ 727), tách một quyết định thành một row, và chỉ lấy task thuộc train split. Train contract A (`tool`) trên 1040 rows; supervised share 3,1%. Cấu hình: LoRA r=16, α=32, all-linear, lr=2e-4, 1 epoch, batch 1; 10.092.544 tham số trainable; thời gian khoảng 10,3 phút trên T4. Loss train cuối 0,05701 chỉ cho biết mức khớp dữ liệu train; kết luận chất lượng dựa vào dev task ở mục 3.

## 3 · Base vs adapted trên cùng 20 dev task/contract, k = 3

| Run | Prompt | pass^3 | Token / task giải được |
|---|---|---:|---:|
| Base tốt nhất | few | 0,35 | 10.898 |
| Adapted | zero | 0,95 | 3.069 |
| Regression SQL: base → adapted | few → few | 0,15 → 0,10 | 1.679 → 2.032 |

Base cũng được thử zero-shot (pass^3 = 0,15); few-shot mạnh hơn nên được chọn làm baseline. Theo `compare.json`, pass^3 của base là `0.35` và adapted là `0.95`. Adapter tăng 0,60 điểm trên tool task và giảm token/task giải được. Trên contract SQL không train, pass^3 giảm 0,05; đây là regression cần báo cáo, dù mẫu 20 task còn nhỏ. Số liệu gốc và các lượt chạy nằm trong `results/`.

## 4 · Export và chạy lại cùng 20 dev tool task

| File | MB | pass^3 |
|---|---:|---:|
| HF trước export | — | 0,95 |
| `n21-f16.gguf` | 1198,2 | 0,95 |
| `n21-Q8_0.gguf` | 639,4 | 0,95 |
| `n21-Q4_K_M.gguf` | 396,7 | 0,95 |

Cả ba bản GGUF giữ nguyên pass^3 trên cùng task IDs. `results/export.json` xác nhận chat template nằm trong GGUF và template kwargs được gửi khi chấm. Kết quả này chỉ chứng minh round trip trên dev slice đã đo, chưa bảo đảm mọi prompt khác đều giữ chất lượng.

## 5 · Giới hạn

Phép so sánh dùng 20 task mỗi contract, k=3, một cấu hình train và một lần chạy trên Colab T4. Vì mẫu nhỏ, mức giảm SQL cần được kiểm tra thêm trước khi kết luận về regression tổng quát. Người thực hiện cần đọc lại nhận xét mask audit cùng kết luận để bảo đảm phản ánh hiểu biết của mình.
