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

Câu người dùng và câu bot ─► logs/transcript-<session>.jsonl
```

- **Domain:** hỏi đáp quy chế học vụ của Trường Đại học Khoa học và Công nghệ Hà Nội (USTH).
- **Người dùng mục tiêu:** sinh viên đại học của USTH.
- **Phạm vi trả lời:** thời gian đào tạo và tín chỉ, năm B0, chuẩn ngoại ngữ, đăng ký và rút học phần, thang điểm,
  học lại, cảnh báo và buộc thôi học, bảo lưu, chuyển ngành, thực tập, tốt nghiệp. Câu hỏi khác bị từ chối.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `language=vi` | Mặc định của lab, hỗ trợ tiếng Việt, dùng chung key OpenAI |
| LLM | OpenAI `gpt-4.1` | `temperature=0.3`, `max_tokens=300` | Đúng 6/6 câu khi tuning, so với 5/6 của các cấu hình khác |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `voice=marin`, `speed=1.0` | Đọc tiếng Việt, chỉnh được giọng và cách đọc qua instructions |
| VAD / turn-taking | Silero VAD + smart-turn của Pipecat | `stop_secs=0.2`, `confidence=0.7`, cho phép ngắt lời | 0.6 s chậm hơn mà không cải thiện số lần cắt lời (cả hai đều 0) |
| Knowledge base | 16 mục, biên soạn từ quy chế đào tạo USTH (`knowledge/faq.md`) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | `voice-agent eval` đạt 90%; ngưỡng 0.2 nằm trong khoảng tốt nhất đã thử |

## 3. Grounding và an toàn

- **System prompt** (`src/voice_agent/prompts.py`): trả lời bằng tiếng Việt, không markdown, tối đa 3 câu ngắn,
  không bịa thông tin, hỏi lại một câu khi không nghe rõ hoặc câu hỏi mơ hồ.
- **Gọi tool:** mọi câu hỏi kiến thức phải gọi `search_knowledge` trước; chào hỏi, cảm ơn, tạm biệt thì không cần.
- **`found=false`:** xảy ra khi không mục nào đạt `KB_MIN_SCORE`. Kết quả không kèm dữ liệu, bot nói chưa có
  thông tin trong tài liệu và gợi ý hỏi chủ đề khác.
- **Giới hạn:** việc chỉ dùng thông tin từ tool do prompt yêu cầu, code không kiểm tra lại câu trả lời.
- **Log:** transcript chỉ ghi thời gian, mã phiên, vai trò, văn bản và cờ ngắt lời; không ghi audio hay API key.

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
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Đạt: 4/4 (`transcript-921019f6`) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Một phần: có lượt bot hỏi lại, có lượt chỉ nói chưa có thông tin |
| Người dùng ngắt lời | Bot dừng nói và nghe câu mới | Đạt: `transcript-28ece38b` ghi `interrupted=true` |
| Provider lỗi 401/429/timeout | Ghi lỗi ra log; người dùng kiểm tra key hoặc hạn mức rồi chạy lại | Chưa kiểm tra; `bot.py` không có xử lý riêng |
| Người dùng im lặng lâu | Bot chờ, không tự bịa câu hỏi | Chưa kiểm tra; `bot.py` không cấu hình lời nhắc |

## 6. Reproducibility

- **Phần mềm:** Python 3.13.7, `pipecat-ai` 1.18.0, Windows 11 Home.
- **Model:** `gpt-4o-transcribe` (STT), `gpt-4.1` (LLM), `gpt-realtime-2.1-mini` (TTS).
- **Lệnh chạy:** `voice-agent check --online`, `voice-agent eval`, `voice-agent run`, rồi mở
  <http://localhost:7860/client>.
- **Phần cứng khi đo:** AMD Ryzen 7 H 255, RAM khoảng 23 GB khả dụng. Tốc độ mạng không được ghi lại.
- **Cách đo latency:** bấm giờ thủ công.
