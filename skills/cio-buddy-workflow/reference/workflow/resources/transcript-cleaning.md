# Transcript Cleaning (nhịp làm sạch raw script)

Chạy **ngay sau khi nhận raw script, TRƯỚC** `evals/module_split_eval.md`. Bản transcript đã sạch là **input** cho bước chia module.

Mục tiêu: biến raw transcript (văn nói, lỗi nghe/gõ) thành transcript sạch, tập trung kiến thức — **giữ nguyên nghĩa gốc**.

---

## Làm gì (auto-apply)

1. **Chính tả & lỗi transcription rõ ràng** — sửa.
   Vd: `death research → desk research`, `khoali → quali`, `khoan(i) → quanti`, `wir list / wist → whitelist`, `trot check → cross-check`, `dip sick → DeepSeek`, `rocks → Grok`.
2. **Chuẩn hóa thuật ngữ** — thống nhất 1 cách viết (Desk Research, Problem–Objective–Subject, CRAAP, tier 1/2/3, GSO, market/competitor analysis…). Term không chắc → **giữ + đánh dấu `[?]`**.
3. **Loại văn nói** — bỏ filler (à, ừ, nhờ, ha, "đúng không", "kiểu như thế", "ok"), lặp từ, câu bỏ lửng, và phần tương tác lớp **không mang kiến thức** (chào hỏi, điểm danh, hỏi-có-câu-hỏi-không, tặng quà).
4. **Tập trung kiến thức** — giữ trọn nội dung dạy + **ví dụ minh họa** (Momo/cashless, Alipay Future Hospital, case ly hôn/hình sự… là vật liệu dạy, không cắt).

## KHÔNG làm

- KHÔNG thêm kiến thức / diễn giải mới.
- KHÔNG đổi nghĩa, đổi quan điểm, đổi số liệu.
- KHÔNG tóm tắt — đây là *làm sạch*, không phải rút gọn nội dung.
- Thay đổi đụng nghĩa hoặc term chưa chắc → KHÔNG tự quyết; ghi vào changelog mục `[?]` để user QC.

---

## Output: 1 file `.md`

Đường dẫn: `runs/[tên-phiên]/01-clean/cleaned-transcript.md`, gồm 2 phần:

### Phần A — Change log
| # | Loại (chính tả / thuật ngữ / văn nói / cấu trúc) | Gốc | Đã sửa | Lý do | Chắc chắn? (✅ / [?]) |
|---|---|---|---|---|---|

### Phần B — Cleaned transcript
> Bản đã làm sạch, liền mạch, sẵn sàng đưa vào `evals/module_split_eval.md`.

---

## Quan hệ với Transcript Audit Gate

Đây là bản **auto-apply gọn** cho flow redesign (user QC/QA ở pass sau). Khác `WORKFLOW_V2_SIMPLIFIED §6 Transcript Audit Gate` — bản đó **dừng chờ duyệt** ở CHECKPOINT 1. Khi chuẩn bị publish chặt thì vẫn chạy Audit Gate đầy đủ.

Trạng thái: 🟡 provisional — dùng trước, tinh chỉnh sau QC.
