# Cấu trúc Script và Kiểm tra Transcript

MoMo L&D Academy — Customer Intelligence Office  
Phiên bản: 1.2, mapped to Workflow V2

## Mục đích

File này là source of truth cho:

- Bước 1 — Kiểm tra transcript
- Bước 3 — Viết script

Workflow chính chỉ điều phối bước. File này định nghĩa cách làm chi tiết cho transcript audit và script writing. Nếu workflow và file này khác nhau ở rule chi tiết cho audit hoặc viết script, ưu tiên file này.

## Phạm vi sử dụng

Dùng ở Bước 1 để:

- chuẩn hóa thuật ngữ
- nhận diện lỗi transcription theo đúng context
- tránh sửa transcript theo cảm tính
- giữ đúng giọng nói gốc khi chưa có lý do rõ ràng để chỉnh
- ghi brand/tone implication cho sản phẩm cuối, không rewrite transcript theo brand ngay

Dùng ở Bước 3 để:

- viết script theo đúng cấu trúc
- giữ đúng tone
- giữ đúng mức độ đơn giản cho non-researcher
- dùng đúng format script 2 cột
- chuẩn hóa cách gắn nhãn ví dụ MoMo/CIO
- loại bỏ các dấu hiệu ngôn ngữ giống AI

## Nguyên tắc ưu tiên

Khi có xung đột, ưu tiên theo thứ tự sau:

1. Đúng learning objective
2. Đúng meaning gốc của transcript
3. Đúng context nội bộ MoMo/CIO
4. Dễ hiểu với non-researcher
5. Tự nhiên khi đọc thành tiếng
6. Đúng tone

Không hy sinh độ rõ ràng chỉ để câu chữ nghe hay hơn.

## Phần A — Glossary

### A1. Thuật ngữ vận hành chính

| Thuật ngữ | Nghĩa chuẩn | Cách dùng |
|---|---|---|
| Transcript | Bản chép lời gốc từ webinar / training / video | Không sửa trực tiếp file gốc |
| Working copy | Bản sao làm việc của transcript sau khi user duyệt lỗi được sửa | Chỉ chỉnh trên bản sao |
| Segment | (Hệ cũ) đơn vị video nhỏ nhất trong output | Thuật ngữ video-script. Trong taxonomy mới map vào **Unit** (khối deliver); xem note bên dưới |
| Module | Nhóm nhiều lesson cùng một chủ đề lớn | 4–6 module/course (xem WORKFLOW_V2_SIMPLIFIED §0.5) |
| Lesson | Đơn vị mang learning objective | Đúng 1 objective/lesson; chứa ≥2 unit |
| Unit | Khối deliver kiến thức trong lesson | Nơi chọn format; không mang objective riêng |
| Learning objective | Điều người học làm được sau khi học xong | Phải đo được; objective sống ở cấp **Lesson**, không ở video/unit |

> **Note taxonomy:** File này là resource cho audit transcript video-script, nên vẫn dùng nhiều thuật ngữ video. Theo chuẩn mới (Phương án A): "1 video = 1 segment = 1 objective" của hệ cũ nay tách thành **Unit** (mang video/format) đặt dưới **Lesson** (mang objective). Khi audit phục vụ taxonomy mới, map "segment" → "unit" và đặt objective ở lesson.
| Bloom's level | Cấp độ nhận thức của objective | Remember -> Understand -> Apply -> Analyze -> Evaluate -> Create |
| Hook | Phần mở đầu gây chú ý | Phải nằm trong 30 giây đầu |
| WIIFM | "What's In It For Me?" — người học được gì sau video | Phải rõ trong 30 giây đầu |
| Delivery | Phần triển khai nội dung chính | Tối đa 3 điểm chính |
| Pattern interrupt | Điểm ngắt nhịp để kéo sự chú ý quay lại | Text pop, câu hỏi tu từ, zoom, shift visual |
| Interactive pause | Khoảng dừng để người học nghĩ / trả lời / tự check | Không chỉ là im lặng vô nghĩa |
| CTA | Call to Action — hành động cụ thể sau video | Phải làm được ngay |
| Storyboard | Tài liệu map lời thoại sang scene hình ảnh | Dùng ở Bước 4 |
| Canva slide script | Tài liệu sản xuất cuối để dựng video trong Canva | Dùng ở Bước 5 |
| Script 2 cột | Format script gồm cột Audio và cột Visual | Bắt buộc ở Bước 3 |
| Visual spec | Chỉ dẫn visual đủ rõ để production team làm tiếp | Phải có layout + content + timing |
| Transcript Brief | Bộ input bắt buộc trước khi chạy workflow | Topic, audience, objective, Bloom's target, constraints |
| Session log | File ghi toàn bộ quyết định và checkpoint của một phiên | Dùng để resume |

### A2. Thuật ngữ nội dung học tập

| Thuật ngữ | Nghĩa chuẩn | Ghi chú |
|---|---|---|
| Concept | Một ý hoặc đơn vị kiến thức người học có thể học riêng | Dùng ở Bước 2 khi extract |
| Sub-skill | Kỹ năng nhỏ nằm trong một concept lớn hơn | Nếu có quá nhiều sub-skill, nên tách video |
| Topic index | Bản đồ topic toàn transcript | Dùng khi transcript dài |
| Recompose | Ghép lại các phần đã chunk để dựng map toàn khóa | Bắt buộc nếu transcript dài |
| Summary video | Video tóm tắt module | 1–2 phút nếu có |
| Quiz | Câu hỏi kiểm tra học tập | Phải match Bloom's level của objective |
| Example bank | Danh sách ví dụ nội bộ đã được xác nhận | Nếu có thì ưu tiên dùng hơn tự giả định |

### A3. Trạng thái ví dụ MoMo/CIO

Mọi ví dụ nội bộ trong script phải được gắn một trạng thái rõ ràng.

| Nhãn | Khi nào dùng | Cách hiểu |
|---|---|---|
| VERIFIED | Ví dụ có thật trong transcript hoặc đã được user / SME xác nhận | Có thể dùng như fact |
| ADAPTED | Ví dụ được diễn giải lại từ transcript cho dễ hiểu hơn nhưng không đổi meaning | Không thêm fact mới |
| ASSUMED / CHỜ XÁC NHẬN | Transcript không có ví dụ phù hợp, agent phải đề xuất ví dụ minh họa | Không được trình bày như fact đã xảy ra thật |

Rule cứng:

- Không được bịa ví dụ nội bộ rồi viết như sự thật đã được xác nhận.
- Nếu chưa chắc, dùng `ASSUMED / CHỜ XÁC NHẬN`.
- Nếu ví dụ có thể làm lệch meaning, phải hỏi user xác nhận.

### A4. Quy tắc chuẩn hóa thuật ngữ khi audit transcript

Khi gặp từ / cụm từ trong transcript, xử lý theo thứ tự sau:

1. Nếu là tên riêng / tên team / tên tool / tên framework quen thuộc trong context, ưu tiên chuẩn hóa theo glossary này.
2. Nếu nghe như lỗi transcription nhưng chưa chắc, giữ nguyên và gắn cảnh báo.
3. Nếu có nhiều cách viết một thuật ngữ, chọn 1 cách viết thống nhất trong working copy.
4. Nếu transcript dùng tiếng Việt + thuật ngữ tiếng Anh, giữ thuật ngữ tiếng Anh khi đó là cách dùng tự nhiên của team.
5. Không sửa theo hướng văn vẻ hơn nếu làm mất meaning gốc.

### A5. Danh sách thuật ngữ nên thống nhất cách viết

Dùng đúng và nhất quán các cách viết sau:

- MoMo
- CIO
- MoMo/CIO
- Gen Z
- non-researcher
- Bloom's
- WIIFM
- HSDEC
- Canva
- ElevenLabs
- storyboard
- segment
- module
- learning objective
- interactive pause
- pattern interrupt

Nếu team có thêm tên tool, tên team, tên initiative nội bộ, bổ sung vào glossary này thay vì để agent tự đoán.

## Phần B — Transcript Audit Rules

### B1. Mục tiêu của audit

Audit transcript để:

- hiểu nội dung thật sự đang có
- phát hiện lỗi từ / lỗi nghe / lỗi context
- dựng sơ đồ cấu trúc nội dung tự nhiên
- chuẩn bị cho việc tách segment sau này
- ghi chú brand/tone implication cho sản phẩm cuối

Audit không phải là rewrite transcript thành văn bản đẹp.

### B2. Khi nào được đề xuất sửa transcript

Chỉ đề xuất sửa khi có ít nhất 1 lý do sau:

- từ không tồn tại
- nghe sai rõ ràng so với context
- ngữ pháp lệch đến mức làm sai meaning
- cùng một thuật ngữ bị viết không nhất quán
- câu bị cắt hoặc cụt làm người đọc không hiểu

### B3. Khi nào không nên sửa

Không nên sửa nếu:

- câu chỉ mang tính khẩu ngữ tự nhiên
- người nói lặp từ nhưng vẫn hiểu được
- người nói dùng phrasing đời thường, không phải lỗi
- agent chỉ thấy có thể viết hay hơn
- câu chưa đúng brand tone nhưng vẫn là transcript gốc

Ở Bước 1, ưu tiên giữ meaning và giọng gốc, không polish quá tay.

### B4. Mức độ tin cậy khi audit

| Mức | Khi nào dùng |
|---|---|
| CAO | Gần như chắc chắn là lỗi transcription hoặc lỗi context |
| TRUNG BÌNH | Khá có khả năng sai nhưng còn 1–2 khả năng khác |
| THẤP | Chỉ nghi ngờ, chưa đủ căn cứ để sửa |

Rule: Nếu là `TRUNG BÌNH` hoặc `THẤP`, user phải có cơ hội duyệt trước khi agent áp dụng vào working copy.

### B5. Output bắt buộc của audit report

Audit report phải có 4 phần:

1. Nhật ký lỗi transcription
2. Sơ đồ cấu trúc nội dung
3. Ghi chú pattern
4. Đánh giá chất lượng

Không bỏ qua phần nào.

## Phần C — Tone Of Voice Requirements

Phần này map nguyên tắc anti-AI writing sang ngữ cảnh viết script nội bộ cho MoMo/CIO.

Tone mặc định cho script:

- gần gũi
- rõ ràng
- nhanh gọn
- tôn trọng người nghe
- không lên lớp
- không quá corporate
- không quá trẻ trâu
- nghe như một người thật đang nói với một đồng nghiệp thật

### C1. Người nghe mục tiêu

Viết như đang giải thích cho một đồng nghiệp trẻ, bận, thông minh nhưng không chuyên về research.

Mục tiêu:

- nghe vào hiểu ngay
- nhớ được ý chính
- áp dụng được vào công việc

### C2. Triết lý giọng văn

Một script tốt phải tạo cảm giác:

- không phải văn bản được máy tạo ra
- không phải bài giảng formal
- không phải nội dung quảng cáo bóng bẩy
- là lời giải thích rõ, chắc, có năng lượng

Người nghe nên có cảm giác:

- người này hiểu mình đang vướng gì
- ý này rõ
- nghe xong làm được ngay

### C3. Nên dùng

- Đàm thoại, như đang nói với một người
- Câu ngắn, nhịp nhanh
- `Bạn` là đại từ mặc định
- Có thể dùng `mình` hoặc `team mình` khi tự nhiên
- Thừa nhận chỗ khó, ví dụ `Chỗ này hơi tricky`
- Dùng ví dụ gần việc thật
- Tiếng Việt tự nhiên + thuật ngữ tiếng Anh khi cần
- Nói thẳng luận điểm
- Cụ thể hóa ý bằng ví dụ, dữ liệu, tình huống, tên gọi rõ ràng

### C4. Không dùng

- `Xin chào mọi người, hôm nay chúng ta sẽ...`
- câu dài nhiều mệnh đề phụ
- passive voice kiểu `cần được thực hiện`
- jargon chưa giải thích
- tone giảng bài / thầy-trò
- kết bài kiểu `Chúc bạn học tốt!`
- liệt kê hơn 3 ý liên tiếp mà không có ví dụ hoặc chuyển nhịp
- corporate filler như `nhằm mục đích`, `mang tính chiến lược`, `trong bối cảnh hiện nay`
- câu nghe an toàn nhưng rỗng nghĩa
- mở bài hoặc kết bài sáo mòn

### C5. Quy tắc viết để nghe như người thật

1. Truyền năng lượng: viết như cuộc trò chuyện, bỏ ngôn ngữ công sở sáo rỗng.
2. Ngắn gọn là bắt buộc: mỗi từ phải có lý do để tồn tại.
3. Viết cho một người: hình dung một đồng nghiệp cụ thể đang vướng gì.
4. Cụ thể thay vì mơ hồ: dùng số, ví dụ, tình huống, tên cụ thể khi có thể.
5. Đơn giản nhưng không nhạt: rõ, gọn, có nhịp, không phẳng và vô hồn.

### C6. Dấu hiệu AI cần tránh

Tránh các pattern:

- `X không chỉ là Y - nó còn là Z`
- `X không chỉ xoay quanh Y, mà còn về Z`
- `Vấn đề không phải là X, mà là Y`
- `Sự thật là...`
- `Thực tế là...`
- `Hãy ngẫm về điều đó`
- `Giờ đây hơn bao giờ hết...`
- `Phần tuyệt vời nhất là...`
- `Vấn đề là thế này...`
- `Thành thật mà nói...`
- `Đến cuối cùng thì...`
- câu ngắn cụt lủn để tạo kịch tính giả
- lạm dụng `chỉ`, `thực ra`, `thực sự`
- hedge như `có thể`, `có lẽ`, `dường như` khi đã đủ căn cứ
- câu bị động
- sáo ngữ doanh nghiệp
- ngôn ngữ mơ hồ
- quá nhiều từ nối
- câu quá dài hoặc quá phức tạp

### C7. Guardrail cho humor và meme

Mặc định rất tiết chế. Được dùng khi thỏa đồng thời:

- không làm lệch meaning
- không làm giảm tính chuyên nghiệp
- không phụ thuộc trend ngắn hạn
- bỏ đi vẫn không làm bài yếu đi

Ưu tiên humor nhẹ bằng phrasing, relatable pain, câu nhận xét tự nhiên. Không ưu tiên slang quá đà, meme cụ thể, joke làm nội dung nhanh dated.

### C8. Guardrail cho tiếng Anh

- Giữ thuật ngữ tiếng Anh nếu đó là cách dùng tự nhiên trong team.
- Không code-switch quá dày.
- Nếu thuật ngữ khó, giải thích ngắn ở lần đầu xuất hiện.
- Có thể giữ các từ như `insight`, `survey`, `storyboard`, `CTA`, `framework`.

### C9. Cách kiểm tra tone trước khi chốt script

Trước khi chốt, tự hỏi:

- Nghe có giống cách một người thật đang nói không?
- Có câu nào quá an toàn, nghe như mẫu AI không?
- Có từ nào mình sẽ không nói ngoài đời với đồng nghiệp không?
- Có câu nào vòng vo trong khi có thể nói thẳng hơn không?
- Có chỗ nào hedge dù mình khá chắc không?
- Có chỗ nào corporate hơn mức cần thiết không?
- Có câu nào quá đẹp nhưng không giúp người nghe hiểu hơn không?

Nếu câu trả lời là có, phải sửa lại.

### C10. Checklist quét dấu hiệu AI

Trước khi chốt bản cuối, rà lại:

- [ ] Cấu trúc `không chỉ là X - còn là Y`
- [ ] `Vấn đề không phải là X, mà là Y`
- [ ] `Sự thật là...`
- [ ] `Thực tế là...`
- [ ] `Phần tuyệt vời nhất là...`
- [ ] `Vấn đề là thế này...`
- [ ] `Hãy ngẫm về điều đó`
- [ ] Lạm dụng `chỉ`
- [ ] Lạm dụng `thực ra / thực sự`
- [ ] Quá nhiều hedge
- [ ] Câu bị động
- [ ] Sáo ngữ doanh nghiệp
- [ ] Ngôn ngữ mơ hồ
- [ ] Quá nhiều từ nối
- [ ] Câu quá dài hoặc quá phức tạp

Nếu còn xuất hiện nhiều, chưa được chốt script.

## Phần D — Compulsory Requirements Cho Script

| Nguyên tắc | Yêu cầu | Cách kiểm tra |
|---|---|---|
| 1 video = 1 objective | Mỗi video chỉ deliver đúng 1 learning objective | Nếu >1 objective, phải tách |
| WIIFM trong 30s đầu | 30 giây đầu trả lời người học sẽ làm được gì | Đọc đoạn đầu, objective phải rõ |
| Hard cap 5 phút | Tối đa 5 phút ở 140 từ/phút | Tính word count và reading time |
| Ví dụ từ context công ty | Có ít nhất 1 ví dụ MoMo/CIO | Kiểm tra example status |
| CTA có hành động | Cuối video có hành động cụ thể | CTA có động từ hành động + bối cảnh thời gian |
| Summary mỗi module | Sau mỗi module có summary + quiz nếu workflow yêu cầu | Kiểm tra ở cấp module |

## Phần E — Framework HSDEC

Mọi script phải theo cấu trúc HSDEC.

| Stage | Timing | Yêu cầu |
|---|---|---|
| H — Hook | 0:00–0:30 | Mở bằng câu hỏi, nỗi đau, tình huống gần gũi, hoặc sự thật gây chú ý; không mở bằng lời chào xã giao |
| S — Setup / WIIFM | 0:30–0:50 | Nói rõ sau video người học làm được gì; objective đo được, gắn việc thật |
| D — Delivery | 0:50–khoảng 4:00 | Tối đa 3 điểm chính; có pattern interrupt; có interactive pause nếu phù hợp |
| E — Example | Xen kẽ Delivery | Ít nhất 1 ví dụ MoMo/CIO; ưu tiên VERIFIED > ADAPTED > ASSUMED |
| C — CTA / Close | Phần cuối | 1 hành động cụ thể làm ngay sau video; không kết bằng lời chúc xã giao |

## Phần F — Format Script 2 Cột

Mỗi segment phải có 1 file script riêng.

Header bắt buộc:

```md
---
SEGMENT [NN]: [Tiêu đề]
Bloom's level: [level]
Learning objective: [một câu đo được]
Thời lượng ước tính: [X phút Y giây]
Word count: [N]
Reading time @ 140 wpm: [X phút Y giây]
Example status: [VERIFIED / ADAPTED / ASSUMED — cần xác nhận]
---
```

Body bắt buộc dùng format 2 cột:

| Audio / VoiCIOver | Visual Direction |
|---|---|
| Lời thoại đúng để đọc | Chỉ dẫn visual đủ để production team dựng tiếp |

Yêu cầu cho cột Audio:

- viết để nói
- câu ngắn
- không quá dày chữ
- mỗi đoạn mang 1 ý rõ
- giữ nhịp tự nhiên ở 140 từ/phút
- qua bộ lọc Tone of Voice trước khi chốt

Yêu cầu cho cột Visual:

- Layout: dạng scene / placement / emphasis
- Content: text, icon, image, chart, callout
- Timing / motion: scene dài bao lâu, animation hoặc pattern interrupt gì

Không để `TBD`, `thêm visual gì đó`, hoặc `làm đẹp thêm`.

## Phần G — Rule Lỗi Nhỏ Vs Lỗi Lớn

### G1. Lỗi nhỏ — agent được tự sửa sau khi có working copy

- chính tả
- lặp từ
- câu chưa mượt
- wording tối nghĩa nhưng không đổi meaning
- nối câu cho tự nhiên hơn
- chuẩn hóa thuật ngữ theo glossary
- thay thế phrasing lộ AI bằng câu tự nhiên hơn nhưng không đổi meaning

### G2. Lỗi lớn — agent phải hỏi xác nhận

- đổi learning objective
- đổi Bloom's level
- thêm hoặc bỏ một ý chính
- đổi meaning của transcript
- đổi meaning của ví dụ nội bộ
- nhập / tách segment đã duyệt
- thay đổi cấu trúc module

## Phần H — Self-Check Trước Khi Chốt Script

- [ ] Đúng 1 learning objective
- [ ] Đúng Bloom's level
- [ ] Rõ WIIFM trong 30 giây đầu
- [ ] Không vượt hard cap 5 phút
- [ ] Reading time tính theo 140 wpm
- [ ] Tối đa 3 điểm chính
- [ ] Có ít nhất 1 ví dụ MoMo/CIO
- [ ] Ví dụ đã gắn nhãn VERIFIED / ADAPTED / ASSUMED
- [ ] Có CTA cụ thể
- [ ] Audio viết tự nhiên để nói
- [ ] Visual direction không để trống
- [ ] Các thuật ngữ đã thống nhất với glossary
- [ ] Đã quét các dấu hiệu AI ở Phần C10

## Phần I — Ghi Chú Bảo Trì File

Nếu sau này team có thêm tên tool nội bộ, tên team, tên initiative, brand term, thuật ngữ research chuyên ngành, hoặc từ thường bị transcript nghe sai, hãy bổ sung vào Glossary trước.

Nếu muốn tinh chỉnh phong cách ngôn ngữ, sửa ở Phần C — Tone Of Voice Requirements, không nhét thêm một tone guide song song trong workflow.

## Trạng thái file

Trạng thái hiện tại: READY TO USE  
Mục đích: dùng làm file được mention ở Bước 1 và Bước 3 của Workflow V2.
