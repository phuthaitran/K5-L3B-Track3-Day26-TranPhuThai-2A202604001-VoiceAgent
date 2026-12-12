# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

TODO: domain đã chọn, người dùng mục tiêu, phạm vi câu hỏi agent được trả lời.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | TODO | TODO | TODO |
| LLM | TODO | TODO | TODO |
| TTS | TODO | TODO | TODO |
| VAD / turn-taking | TODO | TODO | TODO |
| Knowledge base | TODO (số mục, nguồn) | `KB_TOP_K`, `KB_MIN_SCORE` | TODO |

## 3. Grounding và an toàn

TODO: system prompt bắt buộc điều gì; khi nào gọi tool; xử lý `found=false`; cách tránh
LLM trả lời ngoài tài liệu; thông tin nào không ghi vào log.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`) | 4,37 | 0 | 5/6 | Không cắt lời. Sai câu 1: báo không tìm thấy số tín chỉ tối đa dù tài liệu có. |
| 1 | VAD_STOP_SECS=0.6 | 4,85 | 0 | 5/6 | Chậm hơn 0,48 s; không cải thiện về cắt lời hay độ đúng. Vẫn sai câu 1. |
| 2 | LLM_MODEL=gpt-4.1 | 4,27 | 0 | 6/6 | Trả lời đúng cả 6 câu, gồm câu 1; latency tương đương baseline (thấp hơn 0,10 s). |
| 3 | KB_TOP_K=1 | 4,45 | 0 | 5/6 | Latency gần như baseline (+0,08 s); vẫn sai câu 1, giảm ngữ cảnh không có lợi rõ rệt. |

Kết luận cấu hình chốt và trade-off: Chọn `LLM_MODEL=gpt-4.1`, giữ `VAD_STOP_SECS=0.2` và `KB_TOP_K=3`.

- Đây là cấu hình duy nhất trả lời đúng 6/6 câu (các cấu hình còn lại 5/6), không bị cắt lời, latency 4,27 s so với baseline 4,37 s. 
- Trade-off: `gpt-4.1` tốn chi phí token cao hơn `gpt-4.1-mini`. Giới hạn của phép đo: mỗi cấu hình chạy một lượt 6 câu, latency bấm giờ thủ công, nên chênh lệch 0,1 s không đủ để kết luận `gpt-4.1` nhanh hơn.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | TODO |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | TODO |
| Người dùng ngắt lời | TODO | TODO |
| Provider lỗi 401/429/timeout | TODO | TODO |
| Người dùng im lặng lâu | TODO | TODO |

## 6. Reproducibility

TODO: phiên bản Python, `pipecat-ai`, model, lệnh chạy, phần cứng/mạng khi đo latency.
