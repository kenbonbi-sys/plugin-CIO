# Transcript Audit Report

| Field | Value |
|---|---|
| Run ID |  |
| Session name |  |
| Transcript source |  |
| Audit date |  |
| Auditor |  |
| Script structure resource checked | `workflow/resources/script-structure-and-audit.md` |
| Brand guideline checked | `workflow/resources/brand-guideline-v2.md` |
| Working copy status | Not created until user approves fixes |

## PHẦN 1 — NHẬT KÝ LỖI TRANSCRIPTION

Chỉ liệt kê lỗi transcription nghi ngờ. Không ghi style preference hoặc brand-tone mismatch ở phần này nếu transcript vẫn giữ đúng lời nói gốc.

| ID | Văn bản gốc | Sửa đề xuất | Độ tin cậy | Lý do |
|---|---|---|---|---|
|  |  |  | CAO / TRUNG BÌNH / THẤP | Từ không tồn tại / không khớp ngữ cảnh / nghe nhầm / không nhất quán ngữ pháp |

Nếu không có lỗi: `Không phát hiện lỗi transcription.`

## PHẦN 2 — SƠ ĐỒ CẤU TRÚC NỘI DUNG

| Chủ đề | Tóm tắt | Vị trí | Bloom's level ước tính |
|---|---|---|---|
| Chủ đề 1:  |  | Khoảng đoạn hoặc timestamp bắt đầu/kết thúc | Remember / Understand / Apply / Analyze / Evaluate / Create |

## PHẦN 3 — GHI CHÚ PATTERN

### Từ/cụm từ cửa miệng dùng nhiều

- 

### Ý tưởng hoặc ví dụ bị lặp ở nhiều phần

- 

### Đoạn lạc đề hoặc không liên quan đến learning objective

- 

### Đoạn chưa đầy đủ hoặc bị cắt ngang

- 

### Điểm nghỉ tự nhiên khi người nói chuyển chủ đề

- 

### Brand/tone mapping for final product

- Naming and brand terms:
- Audience fit:
- Tone implications:
- Persona/mentor implications:
- Items needing user/SME confirmation:

## PHẦN 4 — ĐÁNH GIÁ CHẤT LƯỢNG

| Field | Value |
|---|---|
| Chất lượng tổng thể | Sạch / Lỗi vừa / Nhiều lỗi |
| Công sức xử lý ước tính | Thấp / Trung bình / Cao |
| Đoạn cần xem video gốc để làm rõ | Không có / danh sách |
| Đoạn chưa đầy đủ hoặc bị cắt | Không có / danh sách |

## CHECKPOINT 1

Đây là Báo Cáo Kiểm Tra Transcript cho `[tên-phiên]`. Mình tìm thấy `[X]` lỗi transcription nghi ngờ và `[Y]` phần nội dung lớn.

Trước khi sang Bước 2, bạn cho mình biết:

1. Bạn duyệt sửa lỗi nào? Có thể trả lời `Duyệt hết CAO`, liệt kê mục từ chối, hoặc đề xuất sửa khác.
2. Sơ đồ cấu trúc có đúng không? Phần nào cần gộp, tách, sắp xếp lại?
3. Có phần nào biết trước không cần đưa vào video?

Mình sẽ không sang Bước 2 cho đến khi bạn xác nhận.

## Pre-Step-2 Glossary Recheck

Trước khi sang Bước 2, rà lại `workflow/resources/script-structure-and-audit.md` để xác nhận:

- mọi thuật ngữ chuyên môn đã được hiểu đúng theo context
- các tên riêng, tên team, tên công cụ, tên framework được viết nhất quán
- các lỗi transcription được sửa không làm lệch meaning gốc

Nếu có từ hoặc cụm từ không chắc nghĩa, giữ nguyên và đánh dấu để user xác nhận, thay vì tự suy đoán.

## Session Log Requirement

Ghi quyết định vào `runs/[tên-phiên]/session-log.md`, mục `## Bước 1`.

Chỉ áp dụng sửa lỗi được duyệt vào `runs/[tên-phiên]/01-audit/working-transcript.md`. Không chỉnh sửa file gốc trong `transcripts/`.
