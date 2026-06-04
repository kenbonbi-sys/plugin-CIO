# Module Split & Structure Eval — cơ chế tự ra Số Module / Số Lesson / Bloom / Unit

Mục đích: từ **1 cleaned transcript (1 module cũ)**, chạy một quy trình **có quy tắc & audit được** để ra cây **Module → Lesson → Unit** + Bloom + terminal ★, thay vì quyết cảm tính.

Output bắt buộc mỗi lần chạy: (a) cây Module/Lesson/Unit, (b) **bảng eval C1–C7 tick pass/fail**, (c) **rationale 1 dòng/module** (vì sao cắt ở đây).

---

## QUY TRÌNH 6 BƯỚC (chạy theo thứ tự)

### B1 — Trích objective + tag Bloom
Quét script, liệt kê mọi "thứ học viên phải nắm/làm được". Mỗi cái viết thành 1 câu **"Learner [verb] X"** rồi gán Bloom theo **§Bloom rubric** (theo *động từ*, không theo độ khó cảm tính).

### B2 — Cắt Lesson  (1 objective = 1 lesson)
- **Quy tắc:** 1 lesson = **đúng 1 key message / 1 objective**.
- **Tín hiệu cắt** (tách lesson mới): mỗi ý chính giảng viên liệt kê · mỗi khái niệm / công cụ / bước / công thức riêng.
- **Tín hiệu gộp:** 2 ý là 2 mặt của *cùng 1 thông điệp* → 1 lesson (vd "ưu điểm & trade-off" = 1 lesson; "market vs competitor scope" = 1 lesson "phân biệt 2 scope").

### B3 — Gom Lesson → Module  (ngưỡng cụ thể)
- **Tín hiệu ranh giới module** (cắt module mới khi gặp 1 trong số):
  - Giảng viên đổi **cụm chủ đề lớn** (markers: *"thứ nhất/hai/ba…"* cấp chủ đề, *"phần tiếp theo"*, *"ok giờ qua…"*, một danh từ chủ đề mới: scope / nguồn lực / quy trình / công cụ…).
  - Đổi **mục đích** (từ "hiểu khái niệm" sang "làm/quyết định").
- **Ngưỡng số lượng:** 1 module = **2–6 lesson**. Gom lesson cho tới khi đổi cụm chủ đề HOẶC chạm 6 lesson → cắt module mới.
- **Chặn cực đoan:** module 1 lesson mà dính chặt cụm kế → gộp; module >6 lesson → tách đôi theo ý nghĩa.

### B4 — Gán terminal ★
- Mỗi module: lesson **Apply tích hợp/cao nhất** = ★ (objective đầu ra: "học xong module làm được gì").
- Module **toàn Understand** (module nền) → **không có ★**.
- Mỗi module **tối đa 1 ★**.

### B5 — Phân Unit + chọn format
- Mỗi lesson **≥2 Unit**: 1 *dạy (introductory)* + 1 *củng cố (reinforce)*.
- Chọn format theo **§Format map** (Bloom × loại nội dung).

### B6 — Đóng Course (4–6 module) + tách
- Đếm module của dòng → chia course **4–6 module/course**, cắt ở ranh giới chủ đề tự nhiên.
- Vượt 6 → tách course (Desk 1 / Desk 2…).

---

## § BLOOM RUBRIC (gán theo động từ + tín hiệu)

| Bloom | Khi nào gán | Động từ / tín hiệu trong script |
|---|---|---|
| **Remember** `[R]` | Chỉ cần nhớ/liệt kê, không giải thích | "kể tên", "liệt kê", danh sách thuật ngữ |
| **Understand** `[U]` | Giải thích / phân biệt / nhận biết khái niệm — **chưa** áp dụng vào ca mới | "là gì", "đặc điểm", "phân loại", "phân biệt A vs B", "vì sao quan trọng" |
| **Apply** `[A]` | Làm / quyết định / tính / thực hiện trong **tình huống cụ thể** | "chọn…", "khi nào dùng", "tính", "viết", "thiết kế", "xử lý", "áp dụng công thức", "thực hành" |
| **Analyze+** `[An]` | So sánh sâu nhiều chiều / đánh giá / phản biện (hiếm ở nội dung này) | "đánh giá", "so sánh tại sao", "phê bình" |

> Quy tắc vàng: nếu objective **dừng ở "hiểu"** → `[U]`; nếu objective **đòi học viên ra quyết định/làm được trong 1 ca** → `[A]`.

---

## § NGƯỠNG SỐ LƯỢNG (để "tự ra số")

| Đại lượng | Ngưỡng |
|---|---|
| Lesson / module | **2–6** (lý tưởng 2–4) |
| Module / course | **4–6** (vượt → tách course) |
| Unit / lesson | **≥2** (1 dạy + 1 củng cố) |
| Module / 1 script | tỉ lệ độ dài: overview ngắn ~2–3 · bài kỹ năng dài ~3–5 |

---

## § FORMAT MAP (Bloom × loại nội dung → format Unit)

| | Unit dạy (introductory) | Unit củng cố (reinforce) |
|---|---|---|
| **[U] khái niệm/lý thuyết** | Reading | Quiz |
| **[U] phân loại/đối chiếu** | Reading | Matching |
| **[A] quyết định/chọn** | Reading | Scenario quiz |
| **[A] quy trình nhiều bước có hậu quả** | Reading | Branching scenario |
| **[A] hành vi/workflow "phải thấy"** | Short video | Scenario |
| **[A] tạo sản phẩm (viết DG, bảng hỏi…)** | Reading (mẫu) | Branching / bài tập thực hành |

> Video là **ngoại lệ** (chỉ khi phải THẤY hành vi/workflow), không phải default.

---

## § CRITERIA TỰ-CHECK (tick pass/fail mỗi lần chạy)

| # | Tiêu chí |
|---|---|
| C1 | Mỗi module = 1 cụm chủ đề mạch lạc, đủ ngắn để follow (2–6 lesson) |
| C2 | Mỗi lesson đúng 1 key message/objective |
| C3 | Bloom mỗi lesson gán theo động từ (rubric), không cảm tính |
| C4 | Mỗi module ≤1 terminal ★; module nền có thể không ★ |
| C5 | Mỗi lesson ≥2 Unit (dạy + củng cố) + format theo Format map |
| C6 | Không module/lesson trùng nội dung |
| C7 | Course 4–6 module; vượt → tách course |

---

## § RATIONALE bắt buộc
Mỗi module ghi **1 dòng**: *"Cắt module ở đây vì [tín hiệu ranh giới B3]; terminal ★ = [lesson] vì [đầu ra]."* → đây là phần "rationale + criteria" để SME audit.

---

## § WORKED TRACE (minh họa cơ chế ra số — Desk 1.1.1 "Tổng quan")

- **B1** objective rút được: (1) DR là gì `[U]`, (2) 3 phase áp dụng `[U]`, (3) khi nào dùng vs quali/quanti `[A]`, (4) 2 scope `[U]`, (5) ưu điểm & trade-off `[U]`, (6) 4 bước quy trình `[U]`, (7) 2 bước trọng yếu `[U]`.
- **B2** → 7 lesson.
- **B3** ranh giới: 4R-bản-chất (1,2,3) | scope+nguồn-lực (4,5) | quy-trình (6,7) → **3 module** (markers: "research scope", "research resource", "quy trình của desk research").
- **B4** ★: M1→L3 (Apply: chọn khi nào dùng) · M2, M3 toàn `[U]` → không ★.
- **B5** units: L `[U]`→Reading+Quiz/Matching; L3 `[A]`→Reading+Scenario.
- **Kết quả: 3 module / 7 lesson** — khớp với cây đã chốt. ✅ deterministic.

---
Trạng thái: ✅ active. Đây là cơ chế chuẩn cho mọi script (Desk/Quali/Quanti/UI).
