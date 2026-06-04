# CIO Buddy Workflow V2 - Simplified Multi-Format Learning Production

## 0. Mục đích

File này là source of truth cho workflow hiện tại.

V2 dùng cho sản xuất learning content đa format:

- reading / checklist
- traditional quiz
- matching / sorting
- scenario-based quiz
- branching scenario
- scenario audio / conversation
- short video

Video vẫn quan trọng, nhưng chỉ là một learning format trong hệ thống. Workflow không còn mặc định xoay quanh transcript -> script -> storyboard -> video production.

HTML không phải learning format. HTML handoff là output bắt buộc ở Phase 8, được dựng từ Markdown source đã qua QA/revision để người làm content dễ follow và dev parse thành khóa học trên platform.

---

## 0.5 Taxonomy nội dung (chuẩn mới — Phương án A)

Mọi content V2 nằm trong cây 4 tầng:

```text
Course  ->  Module  ->  Lesson  ->  Unit
```

| Tầng | Vai trò | Ràng buộc |
|---|---|---|
| Course | Container chủ đề lớn nhất | Trần cứng **4–6 module/course**. KHÔNG cố định số course: có 3 dòng chủ đề Quali · Quanti · Desk, mỗi dòng nở thành nhiều course (Quanti, Quanti 2, …) khi tổng module vượt 6 |
| Module | Cụm chủ đề con "follow được" (nhỏ, gọn) | 4–6 module/course; break từ module cũ (script) dài; xem `evals/module_split_eval.md` |
| Lesson | Đơn vị mang learning objective | **ĐÚNG 1 objective/lesson** |
| Unit | Khối deliver kiến thức bên trong lesson | Không mang objective riêng — phục vụ objective của lesson; mỗi lesson có **≥2 unit** theo 2 vai: 1 introductory (dạy) + 1 reinforce (củng cố) |

Quy tắc cốt lõi:

1. Objective sống ở tầng **Lesson** — không ở Unit, không ở format/video.
2. **Unit là nơi chọn format.** Một lesson tối thiểu có 1 unit dạy + 1 unit củng cố, dùng ≥2 format (vd reading để dạy, matching/quiz để củng cố). Format hard rule cho Unit chưa chốt; tạm route theo §8.
3. **Course là container động:** cắt Module trước, đếm, nếu một dòng > 6 module thì tách sang course mới (Quanti 2…) sao cho mỗi course giữ 4–6 module. Vì vậy ranh giới Course phụ thuộc số module, không gán Course trước rồi mới cắt Module.
4. Bloom's level (độ khó nhận thức) và format (dạng trình bày) là **hai trục khác nhau** — không gộp.

Map từ hệ cũ: "Segment = 1 video = 1 objective" của hệ trước nay tách thành **Unit** (khối deliver, mang format) + objective dời lên **Lesson**. Output/run cũ trong `outputs/` và `runs/` giữ nguyên làm record — thay đổi taxonomy **không hồi tố**.

---

## 1. Nguyên tắc thiết kế V2

| Nguyên tắc | Ý nghĩa vận hành |
|---|---|
| Proportional workflow | Task nhỏ chạy nhẹ, task publish chạy chặt |
| Source grounding | Claim quan trọng phải bám source hoặc được label rõ |
| Role-based, not agent-heavy | Dùng vai và mode thay vì nhiều vai chuyên môn cố định |
| QA độc lập | Người review không rewrite trực tiếp artifact |
| Strict publish gate | Không mark `READY_FOR_PUBLISH` nếu chưa qua QA và SME/user approve |
| Format-agnostic | Chọn format theo learner behavior, không theo thói quen video |
| Video has proper effort | Khi cần video, vẫn phải có reason, scene table, voiceover, visual direction |
| Taxonomy 4 tầng | Course → Module → Lesson → Unit; objective ở Lesson, format ở Unit; Course trần 4–6 module (xem §0.5) |
| HTML handoff mandatory | Phase 5 chỉ tạo Markdown; Phase 8 luôn dựng HTML content-only từ Markdown đã approve/revised |
| Transcript safety | Task bắt đầu từ transcript phải audit trước khi tách segment, viết script, hoặc tạo source packet |

---

## 2. Vai trò

| Role | Làm gì | Không được làm |
|---|---|---|
| Controller | Triage request, chọn run mode, quản lý gate/status, source packet, assumption log, issue log | Viết thay Producer hoặc tự approve publish |
| Producer | Thiết kế content plan, chọn format, viết/revise Markdown asset | Tự QA, build HTML ở Phase 5, hoặc mark final |
| Reviewer | Review Markdown artifact bằng 3 lens: source grounding, learning design, learner experience | Rewrite trực tiếp artifact |
| Assembler | Đóng gói Markdown package và dựng HTML handoff bắt buộc từ content đã approve/revised | Đổi objective, đổi answer key, xóa issue chưa resolve, đưa QA/internal log vào HTML |
| SME/User | Confirm professional meaning, structure, assumption lớn, answer key, final publish | N/A |

Với task thường, Reviewer là một vai với 3 lens trong cùng một QA report. Chỉ tách thành nhiều reviewer độc lập khi artifact high-risk, batch publish, hoặc chuẩn bị release chính thức.

---

## 3. Run modes

| Mode | Khi dùng | Flow mặc định | Gate mặc định |
|---|---|---|---|
| QUICK EDIT | Sửa wording, typo, format, link, metadata, hoặc regenerate/polish HTML handoff từ Markdown đã approve | Intake -> Edit -> Quick Check -> Done | Chỉ gate nếu đổi meaning/status |
| ASSET BUILD | Tạo một asset học tập từ source rõ | Intake -> Transcript Audit Gate nếu source là transcript -> Source Packet -> Markdown Asset Production -> QA Report -> Revise nếu cần | Gate nếu meaning, realism, answer key chưa chắc |
| LESSON PACKAGE | Tạo một lesson/package từ source rõ | Intake -> Transcript Audit Gate nếu source là transcript -> Source Packet -> Content Plan -> Produce Markdown -> QA Markdown -> Revise -> HTML Handoff | Compact plan gate nếu structure/format mới |
| MODULE DESIGN | Thiết kế hoặc restructure course/module/lesson/unit | Intake -> **Transcript Cleaning** (`resources/transcript-cleaning.md`; raw script → transcript sạch, auto-apply) -> Source Packet -> Cắt Module (chạy `evals/module_split_eval.md` trên transcript đã sạch: 4–6/course, đếm & tách course nếu >6) -> Cắt Lesson (1 objective) -> Phân Unit (≥2: dạy+củng cố) -> cập nhật `outputs/COURSE_STRUCTURE.md` -> Content Plan -> Learning Design Gate -> Sample/Asset | Bắt buộc learning design gate trước production; SME gate ở cắt Module, cắt Lesson, phân Unit |
| PUBLISH READY | Đóng gói final, high-risk, hoặc batch publish | Transcript Audit Gate nếu source là transcript -> Full QA 3 lens trên Markdown -> Issue Log -> Revise Markdown -> Final QA -> Markdown Package + HTML Handoff -> SME Final Gate | Bắt buộc final SME/user approval |

Nếu input là transcript, `Transcript Audit Gate` chạy trước `Source Packet`. Bước này chỉ kiểm tra transcript, tạo audit report, và dừng ở checkpoint để user duyệt; không rewrite transcript gốc.

### Rule chọn mode

Controller luôn chọn mode nhỏ nhất có thể hoàn thành task an toàn.

Escalate lên mode nặng hơn khi task ảnh hưởng một trong các điểm sau:

- professional meaning
- course/module/lesson structure
- unit breakdown trong lesson (số unit, vai dạy/củng cố)
- course split (một dòng > 6 module → tách course mới)
- learning objective
- answer key hoặc scoring
- scenario realism hoặc internal process
- final publish status

---

## 4. Router

| User request pattern | Mode | Input tối thiểu | Output | Không làm |
|---|---|---|---|---|
| "Sửa câu chữ", "clean up", "format lại" | QUICK EDIT | Existing artifact | Revised artifact + quick check | Không chạy architecture/QA full |
| "Tạo/regenerate HTML handoff cho lesson/package này" | QUICK EDIT | Approved Markdown/package | Content-only HTML handoff + parity check | Không rewrite content source; không đưa QA/internal log vào HTML |
| "Tạo một quiz/matching/checklist/video script" | ASSET BUILD | Source + topic/objective | One Markdown asset + QA report | Không tự mark final |
| "Kiểm tra transcript", "audit transcript", "xem transcript ổn chưa" | ASSET BUILD | Transcript + session name | Transcript audit report + checkpoint | Không tạo working copy hoặc sang Bước 2 trước khi user duyệt |
| "Biến source này thành lesson" | LESSON PACKAGE | Source + audience/context | Content plan, Markdown asset, QA, revised Markdown, HTML handoff | Không hỏi gate ở mọi bước nếu source đủ rõ |
| "Thiết kế module/course mới" | MODULE DESIGN | Course goal/source set | Content plan + gate questions | Không sản xuất full assets trước gate |
| "Làm bản final/publish" | PUBLISH READY | Latest Markdown artifact + source + decisions | Full QA trên Markdown, issue log, Markdown package, HTML handoff, final status | Không `READY_FOR_PUBLISH` nếu thiếu approval |

---

## 5. Pipeline chuẩn

Pipeline V2 là tuyến tính có điều kiện:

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

Không stage nào là bắt buộc cho mọi task. Mode quyết định stage nào chạy.

| Stage | Chạy khi | Output |
|---|---|---|
| Intake | Mọi mode | Run mode, scope, source, output target |
| Transcript Audit Gate | Mọi task bắt đầu từ transcript; QUICK EDIT chỉ khi user yêu cầu audit hoặc sửa có thể ảnh hưởng meaning/source | `runs/[tên-phiên]/01-audit/audit-report.md` + checkpoint |
| Source Packet | ASSET BUILD trở lên | Source summary, source status, assumption log |
| Content Plan | LESSON PACKAGE, MODULE DESIGN; optional cho ASSET BUILD | Structure + objective + format decision |
| Production | Mọi task có tạo/sửa content | Markdown content artifact only |
| QA Report | ASSET BUILD trở lên; QUICK EDIT chỉ quick check | 3-lens QA report trên Markdown source |
| Revision | Khi QA có issue cần sửa | Revised Markdown artifact + resolution note |
| Markdown Package + HTML Handoff | Mọi lesson/package sau QA/revision; HTML là bắt buộc | Markdown package + content-only HTML handoff |
| SME Final Approval | Khi publish | Final approval state |

---

## 6. Transcript Audit Gate

Transcript Audit Gate là Bước 1 cho mọi workflow bắt đầu từ transcript.

Trước khi audit, agent bắt buộc đọc:

- `workflow/resources/script-structure-and-audit.md`, tập trung `Glossary` và `Tone Of Voice Requirements`
- `workflow/resources/brand-guideline-v2.md`, tập trung brand voice, audience, naming, tone boundaries

Audit report dùng template:

- `workflow/templates/transcript_audit_report.md`

Output theo V2:

- Audit report: `runs/[tên-phiên]/01-audit/audit-report.md`
- Working copy sau duyệt: `runs/[tên-phiên]/01-audit/working-transcript.md`
- Decision log: `runs/[tên-phiên]/session-log.md`, mục `## Bước 1`

Rules:

1. Không chỉnh sửa file gốc trong `transcripts/`.
2. Không tạo working copy hoặc áp dụng sửa lỗi trước khi user duyệt.
3. Brand tone ở Bước 1 dùng để flag và mapping cho sản phẩm cuối, không ép transcript nói theo brand ngay.
4. Style preference hoặc brand-tone mismatch không được ghi như lỗi transcription nếu transcript vẫn giữ đúng lời nói gốc.
5. Nếu thuật ngữ hoặc cụm nghe không chắc nghĩa, giữ nguyên và đánh dấu user xác nhận.
6. Sau audit phải dừng ở checkpoint và chờ user xác nhận trước khi sang Bước 2.

Audit report phải có đủ 4 phần:

1. `PHẦN 1 — NHẬT KÝ LỖI TRANSCRIPTION`
2. `PHẦN 2 — SƠ ĐỒ CẤU TRÚC NỘI DUNG`
3. `PHẦN 3 — GHI CHÚ PATTERN`, bao gồm `Brand/tone mapping for final product`
4. `PHẦN 4 — ĐÁNH GIÁ CHẤT LƯỢNG`

---

## 7. Content Plan gộp

V2 gộp structure decision, lesson objective và format decision vào một artifact: `Content Plan`.

Content Plan phải trả lời đủ 6 câu:

1. Nội dung này nằm ở course/module/lesson nào? Nếu dòng chủ đề > 6 module, course tách thế nào (Quanti 2…)?
2. Learner cần làm được gì sau khi học? (đúng 1 objective/lesson)
3. Knowledge type là gì?
4. Lesson chia thành những Unit nào? (tối thiểu 1 unit dạy + 1 unit củng cố)
5. Mỗi Unit dùng format nào fit nhất với learner behavior?
6. Có assumption/gate nào cần SME confirm không?

Content Plan không cần dài nếu task nhỏ. Với ASSET BUILD ở cấp một Unit, có thể chỉ cần objective của lesson chứa nó + vai (dạy/củng cố) + format decision + source basis.

---

## 8. Format rules

| Format | Dùng khi | Output bắt buộc | QA focus |
|---|---|---|---|
| Reading / Checklist | Concept, principle, process, referenceable steps | Heading rõ, explanation ngắn, checklist/table nếu cần, key takeaway, work application | Dễ scan, đúng source, hữu dụng trong việc thật |
| Traditional Quiz | Recall, recognition, simple application | Question, options, correct answer, hint, explanation từng option, pass condition | Đáp án đúng, distractor không quá lộ, explanation có ích |
| Matching / Sorting | Classification, compare/contrast, concept-example pairing | Prompt, item pairs/groups, explanation, common misconception | Category rõ, match công bằng, không ambiguous |
| Scenario-Based Quiz | Apply concept trong một tình huống | Scenario, learner task, options, correct answer, hint, explanations | Realistic, source-supported, decision meaningful |
| Branching Scenario | Decision-making có consequence | Context, decision points, choices, feedback, retry/success logic, endings | Consequence logic, realism, cognitive load |
| Scenario Audio / Conversation | Listening, tone, response selection, conversation judgment | Dialogue/script, learner prompt, response choices/reflection, audio notes | Natural tone, professional meaning, nghe có giá trị |
| Short Video | Human behavior, tone, demo, context cần thấy/nghe/cảm | Reason for video, duration target, scene table, visual direction, voiceover/script, key message | Video có thật sự cần không, scene có realistic không, production clear không |

### Video rule

Use video khi learning value đến từ việc learner cần thấy/nghe/cảm:

- tone/body language
- conversation dynamics
- demo hành vi quan sát được
- human context
- tình huống sẽ bị phẳng nếu chỉ đọc

Không dùng video chỉ vì muốn đa dạng format.

### HTML handoff rule

HTML handoff là output bắt buộc ở Phase 8, nhưng không phải learning format.

Rules:

1. Phase 5 Production chỉ tạo Markdown content artifact.
2. QA review Markdown source, không review trên HTML như source chính.
3. Phase 8 dựng HTML từ Markdown đã qua QA/revision.
4. HTML chỉ chứa content để content owner dễ follow và dev parse thành khóa học trên platform.
5. HTML phải giữ content parity với Markdown source: title, objective, content blocks, activity blocks, questions/options/answers/explanations, scenarios/choices/feedback, media/script info, asset/block IDs nếu có.
6. Không render QA report, issue log, reviewer comments, internal assumption log, approval discussion, blocker/major/minor notes trong HTML.
7. Nếu phát hiện lỗi content khi xem HTML, sửa Markdown trước rồi regenerate HTML. Không sửa trực tiếp HTML để đổi meaning.

---

## 9. QA Report

Một QA report chuẩn có 3 lens:

| Lens | Kiểm gì | Ví dụ issue |
|---|---|---|
| Source Grounding | Claim, example, scenario, internal process có bám source không | Invented claim, unlabeled assumption |
| Learning Design | Objective ở đúng tầng Lesson (1/lesson), Unit breakdown (≥2 unit: dạy+củng cố), Bloom, format fit, load, sequencing | Lesson có >1 objective, Unit mang objective riêng, lesson thiếu unit củng cố, format không fit behavior |
| Learner Experience | Dễ hiểu, thực tế, tone, scanability, activity usefulness | Quiz quá obvious, scenario không tự nhiên |

Reviewer không rewrite artifact trực tiếp. Reviewer chỉ log issue, severity, evidence, required action.

Severity:

| Severity | Meaning |
|---|---|
| Blocker | Không thể publish hoặc tiếp tục nếu chưa xử lý |
| Major | Phải fix trước final review |
| Minor | Có thể polish sau nếu timeline gấp |

---

## 10. Status labels

| Status | Khi dùng |
|---|---|
| DRAFT | Đang sản xuất, chưa QA |
| REVIEW_READY | Đã sẵn sàng cho QA/review |
| REVISION_REQUIRED | QA yêu cầu sửa |
| READY_FOR_SME_FINAL_APPROVAL | Đã có Markdown package + HTML handoff, chờ approve final |
| READY_FOR_PUBLISH | Chỉ dùng khi SME/user approve final rõ ràng |
| BLOCKED_BY_QA | Còn blocker/major issue |
| BLOCKED_BY_SME_CONFIRMATION | Cần SME confirm professional meaning/structure/realism |

`READY_FOR_PUBLISH` yêu cầu tất cả điều kiện:

1. Có source packet.
2. Không còn high-impact assumption unresolved.
3. Có QA report đủ 3 lens.
4. Blocker/major issue đã resolve hoặc SME/user accept rõ.
5. HTML handoff giữ đúng nội dung đã approve trong Markdown source.
6. SME/user explicitly approve final publish.

---

## 11. Templates

### 11.1 Transcript Audit Report

```md
# Transcript Audit Report

| Field | Value |
|---|---|
| Run ID |  |
| Session name |  |
| Transcript source |  |
| Script structure resource checked | `workflow/resources/script-structure-and-audit.md` |
| Brand guideline checked | `workflow/resources/brand-guideline-v2.md` |
| Working copy status | Not created until user approves fixes |

## PHẦN 1 — NHẬT KÝ LỖI TRANSCRIPTION
[See `workflow/templates/transcript_audit_report.md`]

## PHẦN 2 — SƠ ĐỒ CẤU TRÚC NỘI DUNG

## PHẦN 3 — GHI CHÚ PATTERN

## PHẦN 4 — ĐÁNH GIÁ CHẤT LƯỢNG

## CHECKPOINT 1
Stop and wait for user confirmation before Step 2.
```

### 11.2 Source Packet

```md
# Source Packet

| Field | Value |
|---|---|
| Run ID |  |
| Request |  |
| Run mode |  |
| Source files/materials |  |
| Audience |  |
| Course/module context |  |

## Source Summary
- 

## Source Status
| Claim/detail | Status | Evidence/note |
|---|---|---|
|  | Source-based / Inferred / Assumption / SME confirmation needed |  |

## Assumption Log
| ID | Assumption | Impact | Needs SME? |
|---|---|---|---|
```

### 11.3 Content Plan

```md
# Content Plan

| Field | Value |
|---|---|
| Run mode |  |
| Course |  |
| Module |  |
| Lesson target |  |
| Unit target |  |
| Audience |  |
| Status | DRAFT / NEEDS_LEARNING_DESIGN_GATE / APPROVED_FOR_PRODUCTION |

## Structure Decision
| Level | Decision | Source basis / note |
|---|---|---|
| Course (4–6 module; split nếu >6) |  |  |
| Module |  |  |
| Lesson (1 objective) |  |  |
| Unit (≥2: dạy + củng cố) |  |  |

## Learning Objective (cấp Lesson — đúng 1)
Learner will be able to...

## Unit Plan
| Unit | Vai (introductory/reinforce) | Knowledge type | Learner behavior | Selected format | Rationale (Reason for format) | Gate needed? |
|---|---|---|---|---|---|---|

## Production Constraints
- Must include:
- Must avoid:
- Tone:
- SME confirmation needed:
```

### 11.4 QA Report

```md
# QA Report

| Field | Value |
|---|---|
| Artifact reviewed |  |
| Run mode |  |
| Overall status | PASSED / PASSED_WITH_COMMENTS / REVISION_REQUIRED / BLOCKED |

## Lens 1 - Source Grounding
| Issue ID | Severity | Evidence | Required action |
|---|---|---|---|

## Lens 2 - Learning Design
| Issue ID | Severity | Evidence | Required action |
|---|---|---|---|

## Lens 3 - Learner Experience
| Issue ID | Severity | Evidence | Required action |
|---|---|---|---|

## SME Escalation
| Item | Why SME is needed | Decision needed |
|---|---|---|

## Final QA Comment
```

### 11.5 Issue Log

```md
# Issue Log

| Issue ID | Severity | Lens | Status | Owner | Required action | Resolution |
|---|---|---|---|---|---|---|
```

### 11.6 Markdown Package + HTML Handoff

```md
# Markdown Package + HTML Handoff

| Field | Value |
|---|---|
| Markdown source |  |
| HTML handoff |  |
| Final status |  |
| QA status |  |
| SME approval | Pending / Approved / Blocked |

## HTML Content Boundary
- HTML includes content only: structure, objective, content blocks, activities, answers/explanations, scenarios/feedback, media/script info, asset/block IDs if needed.
- HTML does not include QA report, issue log, reviewer comments, internal assumption log, approval discussion, or blocker/major/minor notes.

## Included Artifacts
- 

## Open Notes
- 
```

---

## 12. Khi không chạy full workflow

Không chạy full workflow cho:

- regenerate HTML handoff từ Markdown đã approve
- sửa typo, wording, format, link, metadata
- style/layout polish
- tạo một quiz item từ objective rõ
- tạo một matching activity từ classification source rõ
- revise theo một issue đã approve
- package/export/HTML handoff mà không đổi content meaning

Dùng QUICK EDIT hoặc ASSET BUILD trừ khi task chạm structure, meaning, answer key, hoặc publish status.

Không chạy Transcript Audit Gate cho QUICK EDIT nếu task chỉ sửa typo/format/link/metadata hoặc regenerate HTML handoff từ Markdown đã approve mà không ảnh hưởng meaning/source. Chạy Transcript Audit Gate khi user yêu cầu kiểm tra transcript hoặc khi sửa có thể ảnh hưởng meaning/source.

---

## 13. Test scenarios

| Scenario | Expected mode | Pass condition |
|---|---|---|
| "Fix wording / regenerate HTML handoff only" | QUICK EDIT | Không chạy architecture/full QA |
| "Audit this transcript / transcript đã ổn chưa" | ASSET BUILD | Có audit report 4 phần, checkpoint, không tạo working copy trước khi user duyệt |
| "Create one short video script from transcript" | ASSET BUILD | Có Transcript Audit Gate trước Source Packet; có video reason, duration target, scene table, QA report |
| "Create one short video script" | ASSET BUILD | Có video reason, duration target, scene table, QA report |
| "Create one matching activity" | ASSET BUILD | Có prompt, item pairs, explanations, QA report |
| "Turn clear source into one lesson package" | LESSON PACKAGE | Có content plan, Markdown asset, QA report, revised Markdown, HTML handoff |
| "Design a new module" | MODULE DESIGN | Có learning design gate trước production |
| "Make final publish package" | PUBLISH READY | Không `READY_FOR_PUBLISH` nếu thiếu full QA + SME approval |

---

## 14. Active folder model

Workflow V2 uses:

- `workflow/` for router, policies, resources, templates, and evals
- `roles/` for Controller, Producer, Reviewer, Assembler, and SME/User
- `runs/` for active run workspaces
- `outputs/` for durable Markdown artifacts
- `display/` for mandatory content-only HTML handoff artifacts

The active structure should not require numbered agent folders.
