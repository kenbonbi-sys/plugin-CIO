# Structure Quality Scorecard (chấm điểm cấu trúc đã tạo)

Dùng SAU khi `module_split_eval.md` đã ra cây Module→Lesson→Unit. Đây là eval **chấm điểm chất lượng** (không phải tạo ra).

**Thang điểm:** `0` = đạt chuẩn · `1` = lệch nhẹ, polish được · `3` = lệch đáng kể, phải sửa · `5` = sai/thiếu hẳn. **Điểm càng THẤP càng tốt.**
**Chấm ở cấp:** mỗi **Module** chấm S1–S6; mỗi **Course** chấm S7–S8.
**Ngưỡng pass:** Module pass khi mọi S ≤ 1 và không có S nào = 5. S=3 → revise; S=5 → blocker.

---

## S1 — Objective alignment: Module → Course
*Mục tiêu module có đóng góp rõ vào mục tiêu course không?*
| Điểm | Mô tả | Ví dụ |
|---|---|---|
| 0 | Terminal ★ của module map trực tiếp vào ≥1 course objective, nhìn thấy ngay | M "Đánh giá nguồn (CRAAP)" → Course "Nguồn & AI" objective "đánh giá nguồn đáng tin" |
| 1 | Liên quan đúng chủ đề nhưng diễn đạt mơ hồ ("giúp hiểu về…") | "Giúp học viên hiểu Desk Research" — chữ "hiểu" mơ hồ |
| 3 | Có vẻ liên quan nhưng không map rõ vào course objective nào | Module "kỹ năng mềm" trong course không có objective soft-skill |
| 5 | Không liên quan, hoặc module không có objective/terminal | Module không có ★ và toàn lesson rời rạc |

## S2 — Bloom không nghịch + leo tới terminal
*Lesson trong module có đi từ thấp → cao, không đòi Apply trước khi Understand nền?*
| Điểm | Mô tả | Ví dụ |
|---|---|---|
| 0 | Understand nền trước → Apply sau; module kết ở terminal ★ Apply hợp lý (hoặc là module nền toàn U có chủ đích) | L1 "DR là gì" [U] → L2 [U] → L3 "chọn khi nào dùng" [A]★ |
| 1 | Đa phần đúng, 1 lesson lệch thứ tự nhẹ, không ảnh hưởng học | 1 lesson [A] đặt hơi sớm nhưng vẫn theo được |
| 3 | Thứ tự xáo trộn: đòi Apply/Create khi chưa có nền Understand | Module mở bằng "viết DG hoàn chỉnh" khi chưa dạy cấu trúc DG |
| 5 | Không có mạch Bloom: tất cả lesson cùng 1 bậc / Bloom gán lung tung | 4 lesson đều "giới thiệu về…", không có terminal |

## S3 — Lesson = 1 objective (atomicity)
*Mỗi lesson chỉ deliver đúng 1 key message?*
| Điểm | Mô tả | Ví dụ |
|---|---|---|
| 0 | Mỗi lesson 1 objective rõ, 1 câu "learner [verb] X" | "Phân biệt market vs competitor scope" |
| 1 | 1 lesson gói 2 ý sát nhau nhưng còn nắm được | "Ưu điểm & trade-off" (2 mặt 1 message — chấp nhận) |
| 3 | 1 lesson nhồi 2–3 objective khác nhau → nên tách | "Concept test + A/B + card sorting" trong 1 lesson |
| 5 | Lesson không có objective, hoặc là bãi nội dung | "Tổng hợp linh tinh về research" |

## S4 — Module size / followable
*Module đủ ngắn để follow (2–6 lesson)?*
| Điểm | Mô tả |
|---|---|
| 0 | 2–4 lesson, một cụm chủ đề mạch lạc |
| 1 | 5–6 lesson nhưng vẫn 1 cụm |
| 3 | >6 lesson hoặc trộn 2 cụm chủ đề → phải tách module |
| 5 | Module = cả script (chưa break) hoặc 1 lesson lẻ vô nghĩa |

## S5 — Unit coverage (dạy + củng cố)
*Mỗi lesson có ≥2 unit: 1 introductory + 1 reinforce?*
| Điểm | Mô tả |
|---|---|
| 0 | Mọi lesson có ≥1 unit dạy + ≥1 unit củng cố |
| 1 | 1–2 lesson thiếu unit củng cố (chỉ dạy) |
| 3 | Nhiều lesson chỉ có 1 unit / thiếu vai dạy hoặc củng cố |
| 5 | Lesson không có unit nào |

## S6 — Format fit
*Format unit hợp Bloom/nội dung; video không bị lạm dụng?*
| Điểm | Mô tả | Ví dụ |
|---|---|---|
| 0 | Format khớp Format-map (U→Quiz/Matching; A→Scenario/Branching; video chỉ khi "phải thấy") | [A] chọn method → Scenario ✓ |
| 1 | Format chấp nhận được nhưng chưa tối ưu | [A] dùng Quiz thay vì Scenario |
| 3 | Format lệch Bloom (Apply mà chỉ Reading + Quiz nhớ) | dạy "viết DG" rồi củng cố bằng quiz trắc nghiệm |
| 5 | Lạm dụng video cho nội dung không cần thấy / format vô nghĩa | mọi unit đều Short video |

## S7 — Course size *(cấp Course)*
| Điểm | Mô tả |
|---|---|
| 0 | 4–6 module |
| 1 | đúng 3 hoặc 7 (lệch nhẹ, cân nhắc gộp/tách) |
| 3 | <3 hoặc 8–9 module |
| 5 | ≥10 module trong 1 course (chưa tách) |

## S8 — Không trùng lặp *(cấp Course/dòng)*
| Điểm | Mô tả |
|---|---|
| 0 | Không module/lesson nào trùng nội dung |
| 1 | 1 chỗ overlap nhẹ, đã ghi cross-ref |
| 3 | 2+ lesson dạy lại cùng nội dung ở module khác |
| 5 | Module trùng hoàn toàn module khác |

---

## Output bắt buộc khi chấm
Bảng: `Module | S1 | S2 | S3 | S4 | S5 | S6 | tổng | verdict (PASS / REVISE / BLOCKER)` + 1 dòng lý do cho mỗi S≥3.

## Quan hệ 2 eval
- `module_split_eval.md` = **tạo** cấu trúc (pass/fail C1–C7).
- `structure_scorecard.md` (file này) = **chấm điểm** cấu trúc (0/1/3/5) → audit chất lượng trước khi publish.

Trạng thái: ✅ active.
