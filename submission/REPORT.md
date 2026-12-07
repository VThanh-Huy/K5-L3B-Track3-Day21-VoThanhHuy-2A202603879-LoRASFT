# LAB 21 · Báo cáo cá nhân

Sinh viên: Võ Thanh Huy · MSSV: 2A202603879 · Lớp: L3B.
Máy: Colab Tesla T4 · Precision: fp16.
Đường: LogiX · Model: Qwen/Qwen3-0.6B.
Adapter: live, tự train.
Repo: K5-L3B-Track3-Day21-VoThanhHuy-2A202603879-LoRASFT.
Link adapter: https://drive.google.com/drive/u/1/folders/1ibLtOox55Av6tTVflwmv709nYG0QQgMn
Link GGUF: https://drive.google.com/drive/u/1/folders/1TyUWVpQNpfQgsl7WjzNTx_TrRejsnKXk
Công cụ AI đã dùng: ChatGPT để hướng dẫn thao tác, đọc log.

## 1 · Mask audit

Loss chỉ được tính trên quyết định cuối của assistant và token kết thúc.
Prompt, lịch sử hội thoại và tool result được dùng làm context.
Tool result không mang loss vì đây là quan sát do môi trường trả về;
giám sát phần này có thể khiến model học cách tự tạo observation.
Prompt inference cần là prefix của chuỗi training.

## 2 · Dữ liệu và train

Config: r=16, alpha=32, dropout=0.05, target=all-linear,
learning rate=2e-4, epochs=1, effective batch=8,
max_length=1536, warmup_steps=10, seed=21.
Số dòng train: 1040.
Số tham số train: 10,092,544.
Số step: 130.
Thời gian: 12.14 phút.

Pool gồm 1.058 trajectory; lọc verdict còn 782, khử trùng còn 727
trên cả hai contract. Chỉ contract tool được dùng để train, tạo 1.040 dòng.
Tỷ lệ token được giám sát là 3.08%.
Tách theo task_id để task dev không xuất hiện trong train.
Loss phản ánh mức khớp dữ liệu train; kết luận hiệu quả dựa vào benchmark dev.

## 3 · Base vs adapted

Đánh giá 20 task mỗi contract, k=3.
Base thử zero-shot và few-shot; chọn prompt có pass^k cao nhất.
Các cấu hình trong mỗi contract dùng cùng task IDs.

| Cấu hình | Prompt | pass^k | Tokens/solved |
|---|---|---:|---:|
| Base tốt nhất | few | 0.35 | 10898 |
| Adapted | zero | 0.95 | 3010 |
| Regression SQL: base → adapted | few → few | 0.15 → 0.30 | — |

Adapter đạt pass^3 cao hơn baseline mạnh nhất trên tập task đã đo,
đồng thời dùng ít token hơn trên mỗi lượt giải thành công.
SQL không được train nhưng điểm tăng trong lần đánh giá này;
chưa quan sát thấy suy giảm trên tập SQL đã kiểm tra.
Tokens/solved tính cả token tiêu tốn ở lượt thất bại.

## 4 · Export

| Phiên bản | MB | pass^k |
|---|---:|---:|
| adapted (HF, trước export) | — | 0.95 |
| n21-f16.gguf | 1198.2 | 0.95 |
| n21-Q8_0.gguf | 639.4 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

Các bản được đánh giá trên cùng task IDs.
GGUF có chat template và gửi enable_thinking=false khi chạy.
Bản f16 giữ nguyên pass^3 ở 0.95.
Q8_0 và Q4_K_M đạt 0.90, thấp hơn 5 điểm phần trăm.
Q4_K_M nhỏ nhất trong ba bản, đạt 396.7 MB.

## 5 · Giới hạn

Phép đo chỉ dùng 20 task mỗi contract, 3 lượt mỗi task và một seed train.
Chưa đánh giá toàn bộ dev hoặc nhiều lần train độc lập.
Chênh lệch sau export có thể liên quan đến lượng tử hóa, backend
và tính ngẫu nhiên khi sinh; chưa đủ bằng chứng để quy hết cho lượng tử hóa.
Kết luận chỉ áp dụng cho dữ liệu và cấu hình đã đo.
