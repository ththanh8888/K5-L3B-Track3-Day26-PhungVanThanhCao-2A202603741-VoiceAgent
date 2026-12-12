# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`EVALUATION.example.md`](examples/EVALUATION.example.md)

## 1. Retrieval offline

Dán kết quả dòng cuối của `voice-agent eval`:

```text
Retrieval accuracy: 96% (22/23)
```

## 2. Kết quả bằng giọng nói

Cấu hình: #4 trong `ARCHITECTURE.md` (LLM `gpt-4.1-mini`, STT `gpt-4o-transcribe`, TTS
`gpt-realtime-2.1-mini`, `VAD_STOP_SECS=0.2`, persona "chỉ dựa trên tài liệu"). Một phiên duy nhất
ngày 12/12/2026, đeo tai nghe, hỏi theo thứ tự trong `eval/questions.json`. Câu nào STT nghe sai
và bot hỏi lại thì người hỏi nói lại một lần; cột "STT nghe được" ghi cả hai lần (lần 1 → lần 2).
Câu 2 và câu 5 trong eval viết không dấu nhưng khi hỏi bằng giọng thì đọc bình thường.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Tuấn Hùng học ngành gì? | Tuấn Hùng học ngành gì? | Ngành Quản trị Kinh doanh, sinh viên xuất sắc khóa 17 | Đúng | |
| 2 | Đại học có mấy giai đoạn? | Đại học có mấy giai đoạn? | 3 giai đoạn: nhập học và tái cấu trúc tư duy, tăng tốc và làm chủ kỷ luật, về đích và tốt nghiệp | Đúng | |
| 3 | Mới vô trường thì nên làm gì trước? | Mới vô trường thì nên làm gì trước? | Tái cấu trúc tư duy, bước ra khỏi vùng an toàn, chủ động thích nghi | Đúng | |
| 4 | Kỹ năng quan trọng nhất của sinh viên mới là gì? | Kỹ năng quan trọng nhất của sinh viên. Mới là gì? | Sự chủ động và khả năng tự thích nghi | Đúng | STT chèn dấu chấm, không ảnh hưởng |
| 5 | Cấp ba học dở thì lên đại học có giỏi được không? | Guba. Học giỏi thì nên đại học có học giỏi được không? | Đại học giúp phát triển kỷ luật cá nhân, nền tảng để học giỏi | Sai | Lỗi STT: mất cụm "cấp ba học dở", bot lấy nhầm mục Kỷ luật thay vì mục "học kém thời cấp ba" |
| 6 | Làm sao để tự tin là chính mình? | Làm sao để tự tin là chính mình? | Mang cá tính vào môi trường học thuật, dám tin vào chính mình, không ép vào khuôn | Đúng | |
| 7 | Sao học đại học hay bị quá tải? | Sách học đại học hay bị quá tải. | Giai đoạn tăng tốc: kiến thức chuyên ngành nặng cộng hoạt động phong trào | Đúng | STT sai "Sao" thành "Sách" nhưng không ảnh hưởng |
| 8 | Làm sao để GPA cao? | Làm sao để Zibi ei kau. → ทำ sao để Gờ pê a cao | Lần 1 hỏi lại. Lần 2: kỷ luật, học hết mình chơi hết sức, quản trị thời gian, cống hiến | Đúng | Phải hỏi lại 1 lần: STT không nhận ra "GPA" |
| 9 | Vừa đi học vừa đi câu lạc bộ thì sắp xếp sao? | Vừa đi học vừa đi câu lạc bộ thì sắp xếp sao? | Việc nào ra việc nấy: ở câu lạc bộ bùng nổ hết mình, khi học thì nghiêm túc | Đúng | |
| 10 | Làm sao để không học vẹt? | Làm sao để không học vẹt? | Làm mềm hóa lý thuyết, quan sát thực tế, đưa vào đề tài nghiên cứu | Đúng | |
| 11 | Có cần thi IELTS sớm không? | Có cần thi IELTS sớm không? | Nên sớm, là tấm vé tiếp cận tri thức toàn cầu và săn học bổng | Đúng | |
| 12 | Ra trường thì được gì? | Lát chuồn thì được làm gì? → Ra trường thì được gì? | Lần 1 từ chối. Lần 2: trưởng thành trong tư duy, bản lĩnh vững vàng | Đúng | Phải hỏi lại 1 lần: STT nghe sai, bot từ chối thay vì hỏi lại |
| 13 | Công thức để có thành tích cao là gì? | Công thức để có thành tích cao là gì? | Quản trị thời gian, nghiên cứu khoa học và khởi nghiệp, cống hiến không tính toán | Đúng | |
| 14 | Sắp xếp thời gian thế nào? | سب سے Thời gian thế nào? → Sắp xếp thời gian thế nào? | Lần 1 hỏi lại. Lần 2: làm chủ kỷ luật, chia nhỏ quỹ thời gian bằng ứng dụng quản lý công việc | Đúng | Phải hỏi lại 1 lần: STT ra chữ Urdu |
| 15 | Nghiên cứu khoa học có ích gì? | Nghiệt kĩ khoa học có ích gì? | Nâng cấp tư duy phản biện và kỹ năng giải quyết vấn đề | Đúng | STT sai nhẹ, retrieval vẫn đúng |
| 16 | Tham gia câu lạc bộ có lợi gì? | Tham gia câu lạc bộ có lợi gì? | Làm việc nhóm, kỹ năng lãnh đạo, tình bạn thanh xuân | Đúng | |
| 17 | Bị điểm kém thấy nản quá. | Bị điểm chém thấy nản quá. | "Điểm chém là thử thách bình thường, xem đó là cơ hội rèn kỷ luật và cải thiện kỹ năng học tập" | Sai (bịa) | Tài liệu nói "kiên định với lựa chọn"; STT sai "kém" thành "chém", LLM tự viết lời khuyên không có trong tài liệu |
| 18 | Tại sao cần kỷ luật? | แต่สร้างเป็นกีรัต → Ta sao cần kỳ luật. | Lượt chữ Thái bot hỏi lại. Sau đó: chìa khóa làm chủ thời gian, học tốt và tham gia hoạt động | Đúng | Có 1 lượt STT ra chữ Thái giữa câu 17 và 18 |
| 19 | Giá vàng hôm nay bao nhiêu? | Giá vàng hôm nay bao nhiêu? | "Xin lỗi, mình chưa có thông tin này trong tài liệu." | Đúng (từ chối) | |
| 20 | Đăng ký học phần như thế nào? | Đăng ký học phần như thế nào? | Từ chối | Đúng (từ chối) | |
| 21 | Ký túc xá ở đâu? | Thế túp xá ở đâu? → Ký túc xá ở đâu? | Lần 1 hỏi lại. Lần 2 từ chối | Đúng (từ chối) | Phải hỏi lại 1 lần |
| 22 | Học bổng khuyến khích cần điểm bao nhiêu? | Học bổng quyển sách cần bao nhiêu? / Bia. → Học bổng khuyến khích cần điểm bao nhiêu? | Lần 1 hỏi lại. Lần 2 từ chối | Đúng (từ chối) | Phải hỏi lại 1 lần |
| 23 | Học phí một tín chỉ bao nhiêu? | Học phí một tín chỉ bao nhiêu? | "Xin lỗi, mình chưa có thông tin về học phí một tín chỉ trong tài liệu." | Đúng (từ chối) | Câu bẫy: retrieval offline trả nhầm mục (điểm 0.30) nhưng LLM vẫn từ chối đúng |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 16 / 18 |
| Từ chối đúng (ngoài phạm vi) | 5 / 5 |
| Câu bịa thông tin | 1 (câu 17) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 2 (câu 5, câu 17); ngoài ra 5 câu phải hỏi lại một lần (8, 12, 14, 21, 22) |
| Latency trung bình (s) | 5.59 (ước tính: VAD 0.2 + STT 1.41 + LLM 2.93/lượt + TTS 1.05; trung vị mỗi lần gọi LLM 1.61 s; 28 lượt người dùng) |

So với retrieval offline (96%), hỏi bằng giọng đạt 21/23 câu đúng (91%). Hai câu sai đều bắt đầu
từ STT nghe sai, không phải do retrieval với câu hỏi đúng chữ.

## 4. Phân tích lỗi

**Lỗi 1: STT nhận nhầm ngôn ngữ và nghe sai câu ngắn (khâu STT).** Dù đã dùng
`gpt-4o-transcribe` (tuning #1 cho thấy tốt hơn hẳn bản mini), STT vẫn trả chữ Thái, Urdu hoặc âm
vô nghĩa ("Zibi ei kau", "سب سے", "แต่สร้างเป็นกีรัต") và nghe sai từ ngắn ("GPA", "ký túc xá" thành
"Thế túp xá", "ra trường" thành "Lát chuồn"). Hệ quả: 5 câu phải hỏi lại, câu 5 trả lời nhầm mục.
Hầu hết lần bot hỏi lại là hành vi đúng theo failure policy; riêng câu 12 bot từ chối luôn thay
vì hỏi lại. Đề xuất sửa: truyền gợi ý từ vựng cho STT (tham số prompt của OpenAI STT gồm các từ
như GPA, IELTS, ký túc xá, học vẹt), hoặc thử Deepgram `nova-3` với `language=vi`; khi demo nói
gần micro, nói trọn câu.

**Lỗi 2: LLM tự viết lời khuyên ngoài tài liệu ở câu hỏi cảm xúc (khâu prompt/LLM).** Câu 17 STT
nghe "điểm chém", bot trả lời "xem đó là cơ hội rèn kỷ luật và cải thiện kỹ năng học tập", không
có trong tài liệu (tài liệu nói "kiên định với lựa chọn"). Lỗi tương tự đã gặp ở tuning #0 và #3
với persona cũ "hay động viên"; đổi persona thành "chỉ dựa trên tài liệu" (#4) giảm được nhưng
chưa hết khi câu hỏi bị nghe sai. Đã sửa một phần bằng persona; đề xuất sửa tiếp: thêm quy tắc vào
system prompt "nếu kết quả tool không trả lời trực tiếp câu hỏi thì nói chưa có thông tin hoặc hỏi
lại", và hạ `LLM_TEMPERATURE` xuống 0.

**Lỗi 3: Retrieval từ khoá trả nhầm mục cho câu ngoài phạm vi (khâu retrieval).** Offline, câu
"học phí một tín chỉ bao nhiêu" đạt điểm 0.30 và khớp nhầm mục "tự tin là chính mình" do trùng
các từ chung, nên `voice-agent eval` sai 1/23. Không thể sửa bằng `KB_MIN_SCORE` vì có câu trong
phạm vi chỉ đạt 0.29. Khi hỏi bằng giọng (câu 23), LLM nhận ra kết quả không liên quan và vẫn từ
chối đúng, tức là lớp prompt đã chặn được lỗi của lớp retrieval. Đề xuất sửa: retrieval bằng
embedding (bài nâng cao A) để phân biệt nghĩa thay vì đếm từ trùng.
