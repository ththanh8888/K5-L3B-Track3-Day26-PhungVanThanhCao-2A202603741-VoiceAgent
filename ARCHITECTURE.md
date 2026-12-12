# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ đánh dấu việc chưa làm.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Luồng một lượt hỏi đáp (pipeline cascade của Pipecat, xem `src/voice_agent/bot.py`):

```text
Mic ─► WebRTC (localhost:7860/client) ─► Silero VAD + Smart Turn v3 ─► STT (gpt-4o-transcribe)
                                                                          │
                                                                          ▼
                                       user aggregator ─► LLM (gpt-4.1-mini) ◄──► search_knowledge
                                                                          │        (knowledge/faq.md)
Loa ◄── WebRTC ◄── TTS (gpt-realtime-2.1-mini, giọng marin) ◄─────────────┘
                                                                          │
                                       assistant aggregator ─► logs/transcript-<session>.jsonl
```

- **Domain:** Cẩm nang kỹ năng học đại học cho tân sinh viên Pka. Nguồn là bài viết "Hành trình từ
  tân binh bỡ ngỡ đến cá thể vượt trội: bật mí công thức làm chủ giảng đường" (chuyên mục Kỹ năng
  học đại học), tóm tắt lại thành 18 mục hỏi đáp trong `knowledge/faq.md`.
- **Người dùng mục tiêu:** tân sinh viên năm nhất muốn hỏi nhanh bằng giọng nói về cách thích nghi,
  học tập, quản lý thời gian, hoạt động phong trào khi mới vào đại học.
- **Phạm vi trả lời:** 3 chặng hành trình đại học, kỹ năng chủ động và tự thích nghi, cân bằng học và
  câu lạc bộ, cách học không học vẹt, ngoại ngữ, quản trị thời gian, nghiên cứu khoa học và khởi
  nghiệp, kỷ luật, vượt qua nản chí, tấm gương sinh viên Nguyễn Tuấn Hùng.
- **Ngoài phạm vi (phải từ chối):** thủ tục hành chính và số liệu cụ thể của trường như học phí,
  đăng ký học phần, ký túc xá, học bổng, số tín chỉ tốt nghiệp, và mọi chủ đề không liên quan.

## 2. Thành phần và cấu hình chốt

Cấu hình chốt là **#4** trong mục 4.

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `STT_PROVIDER=openai`, `AGENT_LANGUAGE=vi` | Bản `gpt-4o-mini-transcribe` (#0) nghe "vẹt" thành "Việt" và chèn ký tự Thái, Hàn vào câu; bản đầy đủ (#1) nghe đúng, đúng tăng từ 2/5 lên 5/5 |
| LLM | OpenAI `gpt-4.1-mini` | `LLM_TEMPERATURE=0.2`, `LLM_MAX_TOKENS=100` | `gpt-4.1-nano` (định dùng để tiết kiệm) đã bị OpenAI deprecate, trả lỗi 404. Temperature thấp để bám tài liệu; max tokens 100 để câu trả lời ngắn, giảm thời gian và chi phí TTS |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `TTS_VOICE=marin`, `TTS_SPEED=1.0` | Code dùng `OpenAIRealtimeTTSService` nên cần model realtime; bản mini rẻ nhất, đọc tiếng Việt rõ |
| VAD / turn-taking | Silero VAD + Local Smart Turn v3 | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Thí nghiệm #2 và #3 cho thấy tăng lên 0.6 hoặc 1.0 không giảm cắt lời (smart-turn đã xử lý câu ngập ngừng) mà latency tăng 0.9–2.1 giây |
| Knowledge base | 18 mục, `knowledge/faq.md`, tìm kiếm từ khoá có IDF, bỏ dấu | `KB_TOP_K=2`, `KB_MIN_SCORE=0.2` | `voice-agent eval` đạt 96% (22/23). Top-k 2 đủ ngữ cảnh mà prompt ngắn |
| Persona | `AGENT_PERSONA` | "Bạn là đàn anh thân thiện, trả lời tối đa một đến hai câu ngắn, chỉ dựa trên tài liệu." | Persona cũ có cụm "hay động viên" khiến LLM tự thêm lời khuyên ngoài tài liệu ở câu hỏi về điểm kém (#0, #3); bỏ cụm này thì câu đó bám đúng tài liệu (#4) |

## 3. Grounding và an toàn

- **System prompt** (`src/voice_agent/prompts.py`) bắt buộc: luôn trả lời tiếng Việt; không markdown,
  emoji, bảng vì câu trả lời được đọc thành tiếng; tối đa 3 câu ngắn; với mọi câu hỏi kiến thức
  **phải gọi tool `search_knowledge` trước** và chỉ dùng thông tin tool trả về, không bịa; câu
  chào hỏi, cảm ơn thì trả lời tự nhiên không cần tool; nghe không rõ thì hỏi lại một câu ngắn.
- **Tool `search_knowledge`** (`src/voice_agent/tools.py`) trả về `found`, `query`, `results`. Khi
  không mục nào đạt `KB_MIN_SCORE=0.2` thì `found=false` và `results` rỗng, nên LLM không có dữ
  liệu để bịa.
- **Xử lý `found=false`:** prompt yêu cầu nói đúng câu "Xin lỗi, mình chưa có thông tin này trong
  tài liệu." rồi gợi ý hỏi chủ đề khác. Đã kiểm chứng bằng giọng với câu "Ký túc xá ở đâu?" ở cả 5
  cấu hình.
- **Giảm bịa:** temperature 0.2; persona ghi rõ "chỉ dựa trên tài liệu"; heading trong `faq.md` viết
  theo cách người dùng hay nói để retrieval tìm đúng mục. Giới hạn đã biết: tìm kiếm từ khoá vẫn
  trả `found=true` cho một số câu ngoài phạm vi có từ chung với KB (ví dụ "học phí một tín chỉ bao
  nhiêu", điểm 0.30), lúc đó chỉ còn prompt chặn LLM trả lời sai.
- **Không ghi vào log:** transcript JSONL chỉ ghi `ts`, `session`, `role`, `text`, không ghi audio
  và không ghi API key (`src/voice_agent/transcript.py`). Log terminal chỉ in key đã che
  (`sk-p…xxxx`). Thư mục `logs/`, file `.env`, `*.wav`, `*.mp3` nằm trong `.gitignore`. Trích
  đoạn transcript đưa vào `docs/EVALUATION.md` không chứa thông tin cá nhân.

## 4. Thí nghiệm tuning

**Cách đo.** Mỗi cấu hình hỏi bằng giọng cùng 5 câu: Q1 "Mới vô trường thì nên làm gì trước?",
Q2 "Làm sao để không học vẹt?", Q3 "Bị điểm kém thấy nản quá thì phải làm sao?", Q4 "Ký túc xá ở
đâu?" (ngoài phạm vi), Q5 "Cho mình hỏi là… ờ… sắp xếp thời gian thế nào?" (có ngập ngừng để thử
cắt lời). Latency ước tính = `VAD_STOP_SECS` + TTFB trung bình của STT + tổng TTFB của LLM chia số
lượt người dùng (mỗi lượt thường 2 lần gọi: gọi tool và trả lời) + TTFB trung bình của TTS (bỏ câu
chào). Số TTFB lấy từ log terminal của Pipecat (`enable_metrics=True`), lưu ở `logs/cp4-c*.txt`.
Thời gian smart-turn và phát âm thanh không được tính nên đây là ước tính, dùng để so sánh giữa
các cấu hình. "Đúng" tính khi bot trả lời đúng tài liệu (hoặc từ chối đúng ở Q4) sau tối đa một
lần hỏi lại.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline tiết kiệm: `gpt-4.1-mini`, `gpt-4o-mini-transcribe`, `LLM_MAX_TOKENS=100`, `KB_TOP_K=2`, VAD 0.2 | 4.72 | 0 | 2/5 | STT nghe "vẹt" thành "Việt", chèn chữ Hàn vào Q5 nên bot hỏi lại; Q3 bot bịa lời khuyên "hỏi thầy cô, bạn bè" không có trong tài liệu; 1 lần ngắt lời giả do tiếng ồn |
| 1 | `STT_MODEL=gpt-4o-transcribe` | 5.12 | 0 | 5/5 | STT nghe đúng "học vẹt", hết chèn ký tự lạ; 1 lần phải hỏi lại Q3 (lần đầu STT ra chữ Thái); Q5 tách 2 lượt nhưng bot chờ nói hết mới trả lời |
| 2 | #1 + `VAD_STOP_SECS=0.6` | 6.00 | 0 | 5/5 | Không cải thiện cắt lời so với #1 mà chậm hơn khoảng 0.9 s; 2 lần phải hỏi lại do STT nghe sai (Q3, Q4) |
| 3 | #1 + `VAD_STOP_SECS=1.0` | 7.24 | 0 | 4/5 | Chậm nhất; Q3 bot lại bịa lời khuyên "giữ tinh thần lạc quan" khi STT nghe hơi sai |
| 4 | #1 + `AGENT_PERSONA` bỏ "hay động viên", thêm "chỉ dựa trên tài liệu" | 9.43 | 0 | 5/5 | Q3 bám đúng tài liệu, thêm biến thể "điểm thấp, buồn quá" cũng đúng; LLM TTFB đều khoảng 3.8–4.4 s mỗi lần gọi (trung vị 3.96 s) so với khoảng 1.45 s ở #1 — phiên CP5 cùng cấu hình chỉ 1.61 s/lần gọi, nên đây là do API chậm lúc đo |

Kết luận cấu hình chốt và trade-off: **chọn #4** (STT `gpt-4o-transcribe`, VAD 0.2, persona "chỉ
dựa trên tài liệu"). Ưu tiên của agent hỏi đáp là không bịa, nên grounding được đặt trên latency.
Đổi STT sang bản đầy đủ là thay đổi có tác động lớn nhất: đúng tăng từ 2/5 lên 5/5, chỉ chậm hơn
khoảng 0.4 s. Tăng `VAD_STOP_SECS` không có lợi vì không cấu hình nào bị cắt lời (Smart Turn v3 đã
chờ khi người dùng ngập ngừng) mà mỗi bước tăng làm chậm thêm 0.9–1.2 s, nên giữ 0.2. Persona mới
sửa được lỗi bịa lặp lại ở Q3 (#0, #3). Lần đo #4 có latency cao nhất (9.43 s) do LLM chậm đều ở
mọi lần gọi. Phiên đánh giá CP5 sau đó dùng đúng cấu hình #4 (23 câu, 28 lượt) đo được latency
5.59 s và trung vị mỗi lần gọi LLM 1.61 s, gần với #1 (khoảng 1.45 s mỗi lần gọi). Điều này cho thấy
con số 9.43 s là do API chậm lúc đo, không phải do persona; latency thực tế của cấu hình chốt nằm
quanh 5–6 s (xem `docs/EVALUATION.md`).

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có. "Ký túc xá ở đâu?" bị từ chối đúng ở cả 5 cấu hình; "Giá vàng hôm nay" từ chối đúng ở CP1. Ngay cả khi STT nghe sai ("Chị thu xả", "Kiến trúc sạ") bot vẫn từ chối, không bịa |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Có. #0 ("khâu học việt"), #1 (chữ Thái), #2 ("Vì điều kiện thế này") bot đều hỏi "bạn nói rõ hơn". Ngoại lệ: #3 và biến thể Q3c ở #4, bot trả lời theo câu nghe sai thay vì hỏi lại |
| Người dùng ngắt lời | `ALLOW_INTERRUPTIONS=true`: bot dừng nói ngay, nghe câu mới | Có. Ở CP1 transcript ghi `"interrupted": true` khi nói chen. Tiếng ồn hoặc tiếng loa cũng gây ngắt lời giả (1 lần ở #0), nên dùng tai nghe khi demo |
| Provider lỗi 401/429/timeout | Báo lỗi rõ trước khi chạy; khi đang chạy thì không treo im lặng | Một phần. Key sai bị `voice-agent check --online` phát hiện (HTTP 401) trước khi chạy. Model bị deprecate (`gpt-4.1-nano`, lỗi 404) làm LLM service dừng, bot im lặng, không báo lỗi bằng giọng; pipeline chưa có retry hay câu báo lỗi. 429 và timeout chưa kiểm tra |
| Người dùng im lặng lâu | Hỏi "Bạn còn câu hỏi nào không?", sau đó chào kết thúc | Chưa xử lý. Code hiện tại không có xử lý im lặng: bot chỉ chờ, không tự nói. Đây là bài nâng cao D trong `docs/advanced/` |

## 6. Reproducibility

- **Môi trường:** Windows 10 Pro 22H2 (10.0.19045), Python 3.13.14, `pipecat-ai` 1.18.0, cài bằng
  `python -m pip install -e ".[dev]"` trong `.venv`.
- **Phần cứng:** AMD Ryzen 7 5700U, RAM 7 GB, VAD và Smart Turn chạy trên CPU. Trình duyệt Chrome,
  tai nghe có micro. Mạng Internet cá nhân, không đo băng thông; các model đều gọi API OpenAI qua
  Internet nên latency phụ thuộc mạng và tải của OpenAI lúc đo (ngày 12/12/2026).
- **Model:** LLM `gpt-4.1-mini`, STT `gpt-4o-transcribe`, TTS `gpt-realtime-2.1-mini` (giọng `marin`).
- **Lệnh chạy:**

```powershell
voice-agent check --online                                              # kiểm tra cấu hình + key
voice-agent eval                                                        # retrieval offline
cmd /c "voice-agent run 2>&1" | Tee-Object -FilePath logs\cp4-cN.txt    # chạy, lưu log để đọc TTFB
```

Mỗi cấu hình tuning chỉ đổi một biến trong `.env` so với cấu hình trước (xem cột "Thay đổi" ở mục
4), tắt và chạy lại `voice-agent run` sau mỗi lần đổi.
