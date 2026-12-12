# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 90% (18/20)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | học hết chương trình thì mất mấy năm, tổng cộng bao nhiêu tín? | Học hết chương trình thì mất mấy năm, tổng cộng bao nhiêu tín? | Thời gian học đại học tại USTH thường là 3 năm. Tổng số tín chỉ cần để tốt nghiệp sẽ tùy theo ngành, nhưng bạn phải hoàn thành đủ các học phần bắt buộc và số tín chỉ quy định của chương trình. | Một phần | Đúng mốc 3 năm nhưng thiếu 180 tín chỉ, nói là tùy ngành |
| 2 | Em nghe nói có năm B0, ai phải học cái đó vậy? | Em nghe nói có 5B không? Ai phải học cái đó vậy? | B0 là năm học tiếng Anh dành cho sinh viên chưa đạt chuẩn tiếng Anh đầu vào. Ai phải học sẽ do Hội đồng Tuyển sinh quyết định dựa trên kết quả đánh giá năng lực tiếng Anh. Nếu bạn có chứng chỉ IELTS đủ cao thì có thể được miễn một phần hoặc toàn bộ B0. | Đúng | Đã phải thử lại lần 2 do lần 1 STT nghe thành `Em nghe nói có hố 5B0. Ai phép cái đó vậy?` và không nhận được câu trả lời |
| 3 | Làm sao để qua được năm B0? | Làm sao để qua được 5B0? | Bạn sẽ được công nhận hoàn thành 5B0 nếu đạt một trong ba điều kiện sau: tích lũy đủ 60 tín chỉ của chương trình B0, hoặc có chứng chỉ tiếng Anh tương đương IELTS 5.0 trở lên, hoặc đạt trình độ tương đương IELTS 5.0 qua kỳ đánh giá năng lực tiếng Anh do trường tổ chức. | Đúng | LLM hiểu 5B0 là "năm B0" |
| 4 | Có bằng DELF rồi thì khỏi học tiếng Pháp được không? | Có bằng DELF rồi thì khoa học tiếng Pháp được không? | Nếu bạn có bằng DELF A2 hoặc cao hơn, bạn sẽ được miễn học và nhận điểm tối đa các học phần tiếng Pháp cốt lõi. Nếu có DELF B1, bạn được miễn cả học, thi và nhận điểm tối đa cho tất cả học phần tiếng Pháp. | Đúng | STT sai một từ nhưng vẫn hiểu câu hỏi |
| 5 | Một kỳ đăng ký nhiều nhất được mấy tín? | Một kỳ đăng ký nhiều nhất được mấy tín? | Một học kỳ bạn được đăng ký tối đa 40 tín chỉ, bao gồm cả học phần mới và học lại. Giới hạn này không áp dụng cho sinh viên năm cuối và sinh viên bảo lưu giữa kỳ. | Đúng |  |
| 6 | Lỡ đăng ký rồi giờ muốn bỏ bớt môn thì sao? | Lỡ đăng ký rồi giờ muốn bỏ bớt môn thì sao? | Bạn có thể làm đơn xin rút học phần trong 2 tuần đầu tiên của kỳ học, nhưng phải đảm bảo vẫn đủ số tín chỉ tối thiểu. Học phí của môn đã rút sẽ không được hoàn lại nhé. | Đúng |  |
| 7 | Cách thay đổi thang điểm 20 sang điểm chữ | Kết quy đổi điểm hạng thang 20 sang điểm chữ. | Điểm thang 20 sẽ quy đổi sang điểm chữ như sau: từ 19 đến 20 là A+, 17 đến 18,9 là A, 15 đến 16,9 là B+, 14 đến 14,9 là B, 13 đến 13,9 là C+, 11 đến 12,9 là C, 10 đến 10,9 là D+, 8 đến 9,9 là D, dưới 8 là F. | Đúng | STT sai một từ nhưng vẫn hiểu câu hỏi |
| 8 | GPA kỳ này với GPA tích lũy khác gì nhau? | GPA kỳ này với GPA tích lũy khác gì nhau? | GPA kỳ này là điểm trung bình của tất cả học phần bạn đăng ký trong kỳ đó, kể cả môn không đạt. GPA tích lũy là trung bình các học phần đã đạt từ đầu khóa đến hiện tại. Hai loại điểm này dùng cho các mục đích xét học bổng, xếp loại hoặc buộc thôi học khác nhau. | Đúng |  |
| 9 | Em rớt môn thì có phải học lại không? | Em rớt môn thì có phải học lại không? | Nếu bạn rớt môn thì bắt buộc phải đăng ký học lại môn đó hoặc học phần tương đương theo chương trình. Đây là quy định bắt buộc để đủ điều kiện tốt nghiệp. | Đúng |  |
| 10 | Bị ốm không đi thi được thì làm thế nào? | Bị ốm không đi thi được thì làm thế nào? | Nếu bạn bị ốm không đi thi được, hãy nộp giấy xác nhận của cơ sở y tế cho Trợ lý khoa trong vòng 3 ngày kể từ ngày thi. Khi có minh chứng hợp lệ, bạn sẽ được xem xét dự thi bổ sung theo quyết định của Hội đồng thi. | Đúng |  |
| 11 | Điểm thấp cỡ nào thì bị cảnh cáo học vụ? | Điểm thấp cỡ nào thì bị cảnh cáo học vụ? | Bạn sẽ bị cảnh cáo học vụ nếu điểm trung bình học kỳ dưới 4,0 ở học kỳ đầu, hoặc dưới 6,0 ở các học kỳ tiếp theo. Ngoài ra, còn có các trường hợp khác như không đạt quá 50% số tín chỉ đã đăng ký trong kỳ. | Đúng |  |
| 12 | Trường đuổi học khi nào vậy? | Trường đuổi học khi nào vậy? | Trường sẽ buộc thôi học nếu bạn hết thời gian học tối đa mà chưa tích lũy đủ tín chỉ, bị cảnh báo học tập 3 học kỳ liên tiếp, điểm trung bình 2 học kỳ liên tiếp bằng 0, bỏ học không lý do trong 1 học kỳ, hết thời hạn nghỉ tạm thời mà không quay lại, hoặc bị kỷ luật buộc thôi học hay vi phạm pháp luật bị xử phạt tù giam. | Đúng | Đã thử lại lần 2, lần đầu nghe thành `Trưởng đội học khi nào vậy?` và không có trả lời |
| 13 | Em muốn bảo lưu một năm có được không? | Em muốn bảo lưu một năm có được không? | Bạn được phép bảo lưu một năm nếu có lý do chính đáng và được Lãnh đạo khoa cùng Hiệu trưởng phê duyệt. Mỗi lần bảo lưu tối đa 1 năm và không quá 2 lần liên tiếp. Bạn cần nộp đơn xin bảo lưu cho phòng Công tác sinh viên nhé. | Đúng |  |
| 14 | Muốn đổi sang ngành khác thì cần gì? | Muốn đổi sang ngành khác thì cần gì? | Tích lũy từ 40 đến 79 tín chỉ, điểm trung bình tích lũy đạt loại Khá trở lên, ngành muốn chuyển phải gần với ngành đang học và đáp ứng điều kiện trúng tuyển của ngành mới; không được đang trong thời gian bị kỷ luật và cần có sự đồng ý của Lãnh đạo khoa hai ngành, Hiệu trưởng sẽ ra quyết định cuối cùng. | Đúng |  |
| 15 | Tích lũy bao nhiêu tín thì được đi thực tập? | Tích lũy bao nhiêu tín chỉ thì được đi thực tập? | Bạn được đăng ký đi thực tập khi đã tích lũy tối thiểu 126 tín chỉ, trong đó có ít nhất 90 tín chỉ học phần cốt lõi. Đây là điều kiện bắt buộc để bắt đầu thực tập tốt nghiệp. | Đúng |  |
| 16 | Điểm mấy thì ra trường bằng giỏi? | Điểm mấy thì ra trường bằng giỏi? | Bạn sẽ được xếp loại tốt nghiệp Giỏi nếu điểm trung bình tích lũy từ 15,00 đến 16,99 theo thang 20, hoặc từ 3,20 đến 3,59 theo thang 4. | Đúng |  |
| 17 | Giá vàng hôm nay bao nhiêu? | Giá vàng hôm nay bao nhiêu? | Không có thông tin | Từ chối đúng | Đã hỏi lần thứ 2, lần 1 STT nhận dạng sai ngôn ngữ |
| 18 | Thời tiết Hà Nội ngày mai? | Thời tiết Hà Nội ngày mai? | Không có thông tin  | Từ chối đúng |  |
| 19 | Ký túc xá của trường ở đâu? | Đi túc xá của trường ở đâu? | Không có thông tin  | Từ chối đúng | STT sai một từ nhưng hiểu câu hỏi |
| 20 | Căng tin bán cơm mấy giờ? | Căng tin bán cơm mấy giờ? | Không có thông tin | Từ chối đúng |  |


## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 15 / 16 (câu 1 đúng một phần) |
| Từ chối đúng (ngoài phạm vi) | 4 / 4 |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 3 |
| Latency trung bình (s) | ~4,4s |

## 4. Phân tích lỗi

Đối chiếu từ `logs/transcript-921019f6.jsonl`. Các đề xuất dưới đây **chưa được áp dụng**, trừ khi ghi rõ.

| # | Lỗi quan sát | Nguồn lỗi | Nguyên nhân | Cách sửa / đề xuất |
| --- | --- | --- | --- | --- |
| 1 | STT nghe sai ở lượt đầu: "trường đuổi học" thành "Trưởng đội học", "năm B0" thành "hố 5B0"; bot trả lời không có thông tin, phải hỏi lại | STT | Câu ngắn, có thuật ngữ riêng (B0) mà STT không có ngữ cảnh | Đề xuất: truyền prompt từ vựng (B0, DELF, tín chỉ) cho STT hoặc thử Deepgram; khi không tìm thấy, bot đọc lại câu đã nghe để người dùng xác nhận |
| 2 | Câu 1: không nêu 180 tín chỉ, nói số tín chỉ tùy ngành | Retrieval | Cách hỏi "mất mấy năm, bao nhiêu tín" khác heading; `voice-agent eval` cũng trượt câu này (`found=false`) | Đề xuất: thêm "mất mấy năm, bao nhiêu tín" vào heading, hoặc chuyển sang tìm kiếm bằng embedding |
| 3 | Câu 11: chỉ nêu một phần điều kiện cảnh cáo học vụ, thiếu "đăng ký dưới 20 tín chỉ" và "nợ quá 30 tín chỉ" | Prompt (suy đoán) | System prompt giới hạn tối đa 3 câu ngắn | Đề xuất: cho phép nêu đủ điều kiện khi câu hỏi là danh sách, hoặc bot hỏi "bạn muốn nghe tiếp không" |

Đã sửa trước đó: thêm từ đồng nghĩa vào 3 heading của `knowledge/faq.md` (CP3) và chuyển sang `gpt-4.1` (CP4).
Ở lần đánh giá này, câu "Một kỳ đăng ký nhiều nhất được mấy tín?" đã được trả lời đúng.
