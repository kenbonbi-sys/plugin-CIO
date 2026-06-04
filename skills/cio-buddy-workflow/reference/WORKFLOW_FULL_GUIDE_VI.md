# CIO Buddy Workflow V2 - Hướng Dẫn Đầy Đủ

> Bản này là guide chính thức cho cấu trúc Workflow V2 multi-format hiện tại.

## 1. Tư duy chính

V2 dùng workflow tuyến tính có điều kiện:

```text
Intake
  -> Transcript Audit Gate, nếu source là transcript
  -> Source Packet + Assumption Log
  -> Content Plan
  -> Production
  -> QA Report
  -> Revision
  -> Markdown Package + HTML Handoff
  -> SME Final Approval, nếu publish
```

Điểm đổi lớn:

- Video là một learning format quan trọng, không phải trung tâm của workflow.
- Task bắt đầu từ transcript phải kiểm tra transcript trước khi tạo Source Packet, tách segment, hoặc viết script.
- Không tách các bước structure, objective và format thành những agent mặc định riêng.
- HTML không phải learning format; Phase 5 chỉ ra Markdown, Phase 8 luôn dựng HTML handoff content-only từ Markdown đã approve/revised.
- QA mặc định là một report có 3 lens: source grounding, learning design, learner experience.
- Gate chuyển từ fixed checkpoint sang conditional gate, nhưng publish gate vẫn strict.
- Task nhỏ dùng mode nhẹ, task final/high-risk dùng mode chặt.

Taxonomy nội dung (Phương án A): **Course → Module → Lesson → Unit**.

- Course: container, trần 4–6 module; không cố định số course — 3 dòng Quali/Quanti/Desk nở thành Quanti 2, … khi >6 module.
- Module: 4–6/course.
- Lesson: mang đúng 1 learning objective.
- Unit: khối deliver kiến thức, nơi chọn format, không mang objective riêng; mỗi lesson ≥2 unit (1 dạy + 1 củng cố).

Source-of-truth chi tiết nằm ở [workflow/WORKFLOW_V2_SIMPLIFIED.md](workflow/WORKFLOW_V2_SIMPLIFIED.md), mục §0.5.

## 2. Roles

| Role | Trách nhiệm |
|---|---|
| Controller | Triage request, chọn run mode, quản lý gate/status/source/assumption/issue log |
| Producer | Lập Content Plan, chọn format, viết/revise Markdown learning asset |
| Reviewer | QA bằng 3 lens trên Markdown, log issue, không rewrite trực tiếp |
| Assembler | Đóng gói Markdown package và dựng HTML handoff content-only, giữ content parity |
| SME/User | Confirm meaning, structure, assumption lớn, answer key, final publish |

Các vai trò V2 nằm trong `roles/`. Không còn active folder numbered agents.

## 3. Run modes

| Mode | Khi dùng | Flow |
|---|---|---|
| QUICK EDIT | Wording, typo, format, link, metadata, regenerate/polish HTML handoff | Intake -> Edit -> Quick Check -> Done |
| ASSET BUILD | Một asset học tập từ source rõ | Intake -> Transcript Audit Gate nếu source là transcript -> Source Packet -> Produce Markdown Asset -> QA -> Revise |
| LESSON PACKAGE | Một lesson/package từ source rõ | Intake -> Transcript Audit Gate nếu source là transcript -> Source Packet -> Content Plan -> Produce Markdown -> QA Markdown -> Revise -> HTML Handoff |
| MODULE DESIGN | Thiết kế/restructure course/module/lesson/unit | Intake -> Transcript Audit Gate nếu source là transcript -> Source Packet -> Cắt Module (4–6/course, tách course nếu >6) -> Cắt Lesson (1 objective) -> Phân Unit (≥2: dạy+củng cố) -> Content Plan -> Learning Design Gate -> Sample |
| PUBLISH READY | Final/high-risk/batch publish | Transcript Audit Gate nếu source là transcript -> Full QA trên Markdown -> Issue Log -> Revise Markdown -> Final QA -> Markdown Package + HTML Handoff -> SME Final Gate |

Controller chọn mode nhỏ nhất có thể hoàn thành task an toàn.

## 4. Router

| Request | Mode | Không làm |
|---|---|---|
| Sửa câu chữ/format/regenerate HTML handoff | QUICK EDIT | Không chạy architecture/full QA |
| Kiểm tra transcript trước khi sản xuất | ASSET BUILD | Không rewrite transcript gốc, không sang Bước 2 trước checkpoint |
| Tạo một quiz/matching/checklist/video script | ASSET BUILD | Không tự mark final |
| Biến source thành lesson | LESSON PACKAGE | Không hỏi gate ở mọi bước nếu source đủ rõ |
| Thiết kế module/course mới | MODULE DESIGN | Không production full assets trước gate |
| Làm publish/final package | PUBLISH READY | Không `READY_FOR_PUBLISH` nếu thiếu full QA + SME approval |

Escalate mode khi task chạm professional meaning, structure, objective, answer key, scenario realism, internal process, hoặc publish status.

## 5. Transcript Audit Gate

Bước này bắt buộc cho mọi task bắt đầu từ transcript.

Trước khi audit, đọc:

- [workflow/resources/script-structure-and-audit.md](workflow/resources/script-structure-and-audit.md)
- [workflow/resources/brand-guideline-v2.md](workflow/resources/brand-guideline-v2.md)

Output:

- `runs/[tên-phiên]/01-audit/audit-report.md`
- `runs/[tên-phiên]/01-audit/working-transcript.md`, chỉ tạo sau khi user duyệt lỗi
- `runs/[tên-phiên]/session-log.md`, mục `## Bước 1`

Audit report phải có 4 phần: nhật ký lỗi transcription, sơ đồ cấu trúc nội dung, ghi chú pattern có `Brand/tone mapping for final product`, và đánh giá chất lượng.

Brand guideline dùng để mapping cho sản phẩm cuối, không dùng để ép transcript gốc nói theo brand tone. Sau audit phải dừng ở CHECKPOINT 1 và chờ user xác nhận.

## 6. Content Plan

V2 gộp architecture, lesson blueprint và format strategy vào một artifact:

```text
Content Plan = structure decision (Course/Module/Lesson/Unit) + objective (cấp Lesson) + knowledge type + unit plan & format decision (cấp Unit) + gate/assumption notes
```

Với ASSET BUILD, Content Plan có thể rất ngắn. Với MODULE DESIGN, Content Plan phải đủ để SME/user approve trước khi production.

## 7. Format matrix

| Format | Dùng khi |
|---|---|
| Reading / Checklist | Concept, principle, process, referenceable steps |
| Traditional Quiz | Recall, recognition, simple application |
| Matching / Sorting | Classification, compare/contrast, concept-example pairing |
| Scenario-Based Quiz | Apply concept trong một tình huống |
| Branching Scenario | Decision-making có consequence |
| Scenario Audio / Conversation | Listening, tone, response selection, conversation judgment |
| Short Video | Human behavior, tone, demo, context cần thấy/nghe/cảm |

Video rule: dùng short video khi learning value đến từ việc learner cần thấy/nghe/cảm. Không dùng video chỉ vì muốn đa dạng format.

Format được chọn ở cấp **Unit**. Mỗi lesson có ≥2 unit dùng ≥2 format: một unit introductory (dạy) + một unit reinforce (củng cố). Format hard rule cho từng Bloom/knowledge type chưa chốt — tạm route theo bảng trên + Reason for format.

## 8. HTML Handoff

HTML handoff là output bắt buộc ở cuối lesson/package, nhưng không nằm trong format matrix.

Rules:

- Phase 5 Production chỉ tạo Markdown content artifact.
- QA review Markdown source, không dùng HTML làm source of truth.
- Phase 8 dựng HTML từ Markdown đã approved/revised.
- HTML chỉ chứa content để content owner audit/follow và dev parse thành khóa học trên platform.
- HTML phải giữ content parity với Markdown: structure, objective, content blocks, activities, answer/explanation, scenarios/feedback, media/script notes, asset/block IDs nếu có.
- Không đưa QA report, issue log, reviewer comments, internal assumption log, approval discussion, blocker/major/minor notes vào HTML.

## 9. QA và status

QA report có 3 lens:

1. Source Grounding
2. Learning Design
3. Learner Experience

Status chính:

| Status | Khi dùng |
|---|---|
| DRAFT | Đang sản xuất, chưa QA |
| REVIEW_READY | Sẵn sàng review |
| REVISION_REQUIRED | QA yêu cầu sửa |
| READY_FOR_SME_FINAL_APPROVAL | Đã có Markdown package + HTML handoff, chờ approve final |
| READY_FOR_PUBLISH | Chỉ sau full QA + SME/user final approval |
| BLOCKED_BY_QA | Còn blocker/major issue |
| BLOCKED_BY_SME_CONFIRMATION | Cần SME confirm meaning/structure/realism |

## 10. File map

| Purpose | File |
|---|---|
| V2 source of truth | [workflow/WORKFLOW_V2_SIMPLIFIED.md](workflow/WORKFLOW_V2_SIMPLIFIED.md) |
| V2 HTML review | [display/workflow_v2/index.html](display/workflow_v2/index.html) |
| Task router | [workflow/task_router.md](workflow/task_router.md) |
| Controller | [workflow/controller.md](workflow/controller.md) |
| Script structure and transcript audit | [workflow/resources/script-structure-and-audit.md](workflow/resources/script-structure-and-audit.md) |
| Brand guideline | [workflow/resources/brand-guideline-v2.md](workflow/resources/brand-guideline-v2.md) |
| Roles | [roles/INDEX.md](roles/INDEX.md) |
| Policies | [workflow/policies/](workflow/policies/) |
| Templates | [workflow/templates/](workflow/templates/) |
| Evals | [workflow/evals/](workflow/evals/) |

## 11. Practical default

Khi nhận request mới:

1. Controller triage request và chọn run mode.
2. Nếu source là transcript, chạy Transcript Audit Gate và dừng ở CHECKPOINT 1.
3. Nếu task nhỏ, chạy QUICK EDIT hoặc ASSET BUILD.
4. Nếu cần structure mới, tạo Content Plan và dừng ở learning design gate.
5. Phase 8 dựng HTML handoff content-only từ Markdown đã qua QA/revision.
6. Nếu final/publish, chạy PUBLISH READY đầy đủ.
7. Chỉ dùng `READY_FOR_PUBLISH` khi SME/user approve final rõ ràng.
