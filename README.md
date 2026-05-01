# Ideas to MVP Pipeline


# Đọc kỹ 2 steps dưới đây
# First step: Download all files in Github repo includes:
- CLAUDE.md
- README.md
- templates folder (gồm 5 file templates)
Sau đó đưa tất cả vào chung 1 folder, đặt tên bất kỳ (ex:ideads-to-MVP)
# Second step:
Để sử dụng hiệu quả nhất, khuyến khích dùng Claude app trên Desktop/Laptop, chọn Claude Code và follow các bước sau:
1. Bấm chọn Select Folder, chọn tiếp folder vừa đặt tên ở trên có chứa tất cả các files
2. Prompt dòng này trên khung chat - "Đọc file CLAUDE.md"
3. Magic happens...

Vẫn có thể sử dụng trực tiếp trên app Chatgpt hoặc Claude app, tab Chat nhưng việc sinh các file sau đó cần phải điều hướng thủ công.
Nếu dùng để đánh giá nhanh idea thì vẫn OK. 

---

## Bộ này phù hợp nhất với ai?

Phù hợp nhất với:
- solo founder
- indie hacker
- PM / BA / operator đang tự build
- team nhỏ muốn đi nhanh từ idea → validate → brief → build

Phù hợp nhất cho các kiểu sản phẩm như:
- AI app
- micro-SaaS
- internal tool
- service + software
- concierge-first / manual-first MVP
- template / workflow product

Ít phù hợp hơn với:
- enterprise discovery nặng stakeholder
- product org lớn cần nhiều vòng alignment nội bộ
- các bài toán chưa có cách tiếp cận user sớm

---

## Bắt đầu từ đâu?

Trước tiên, Claude sẽ hỏi 1 câu:

> **"Bạn đã có idea cụ thể chưa?"**

- **Đã có idea** → vào thẳng Phase 1 (Idea Card)
- **Chưa có / muốn tìm hướng** → bắt đầu từ Phase 0 (Community Discovery)

---

## Pipeline

```text
PHASE 0 — Community Discovery
  /find-community  → xác định community + pain có thật
  /validate-idea   → light check trước khi đánh giá idea
    ↓ khi đã có community + pain rõ

PHASE 1 — Evaluate & Build
  01 Idea Card       → Score idea, quyết định validate hay park
    ↓
  02 Validation Log  → Gather evidence, test demand
       [manual-pilot path: /processize → "magic piece of paper"]
    ↓
  03 Product Brief   → Lock scope, define metrics, chọn delivery model
    ↓
  04 AI Code Session → Paste vào Claude Code / AI coding assistant để build
    ↓
  05 Build Checklist → Chạy trước khi ship
    ↓ sau khi ship

PHASE 2 — Grow
  /first-customers   → bán 1:1 đến 100 paying customers
  /pricing           → lock pricing model + math
  /marketing-plan    → content + audience (chỉ sau khi có PMF)
  /grow-sustainably  → quyết định spending, hiring, scale
  /company-values    → khi bắt đầu thuê người
  /minimalist-review → gut-check bất kỳ quyết định nào
```

**Quy tắc quan trọng nhất:** Không skip bước. Brief không lock nếu Validation Log chưa có evidence. Code không bắt đầu nếu Brief chưa locked. Phase 2 chỉ bắt đầu sau khi đã ship.

---

## Tư duy cốt lõi

- Bắt đầu từ community, không phải từ solution.
- Bán trước, build sau — validate bằng transaction, không bằng survey.
- Không phải idea nào cũng là SaaS web app có auth + Stripe.
- Stack là mặc định gợi ý để ship nhanh, không phải requirement.
- Nếu manual pilot test được value nhanh hơn, ưu tiên manual pilot.
- Mỗi bước chỉ nên tạo đủ tài liệu để ra quyết định tốt hơn ở bước tiếp theo.
- Phase 2 (grow) chỉ có ý nghĩa khi Phase 1 đã có paying customers thật.

---

## Cách dùng

### Phase 0 — Chưa có idea rõ, muốn bắt đầu từ community
Chạy `/find-community` để xác định 1–3 communities và pain lặp lại trong đó.
Chạy `/validate-idea` để light-check: giải quyết manually được không? người ta có trả tiền không?

Kết quả Phase 0 → input trực tiếp cho Idea Card (community, buyer, pain đã rõ).

### Phase 1 — Khi đã có idea thô
Đánh giá idea bằng `01-idea-card.md`.

Ở bước competitor research, Claude sẽ **tự research luôn** nếu có web access (mặc định trong hầu hết môi trường). Chỉ khi confirmed không có web access, Claude mới hỏi:
- **Option 1 — Skip:** tiếp tục ngay, không có competitor table trong output
- **Option 2 — Research trước:** Claude sinh ra prompt sẵn → bạn paste vào Claude.ai → copy kết quả về đây → tiếp tục

Kết quả thường rơi vào 1 trong 5 hướng:
- `kill-for-now`
- `park`
- `validate`
- `manual-pilot`
- `proceed-to-brief`

Thông thường, một idea mới sẽ đi từ `validate` hoặc `manual-pilot` trước, chưa nhảy thẳng sang brief.

### Khi muốn validate nghiêm túc
Dùng `02-validation-log.md` để ghi evidence theo nhiều loại:
- interview
- cold outreach
- landing page / fake door
- manual pilot
- pre-sell
- prototype usage

**Nếu verdict là `manual-pilot`:** Chạy `/processize` để tạo "magic piece of paper" — quy trình thủ công từng bước trước khi viết code. Chỉ chuyển sang build khi đã deliver manual cho 10+ paying customers.

### Khi đã có đủ evidence
Dùng `03-product-brief.md` để lock scope đủ hẹp cho MVP.

### Khi bắt đầu build
Dùng `04-claude-code-session.md` để paste vào Claude Code hoặc AI coding assistant tương tự.

### Trước khi ship
Dùng `05-build-checklist.md`.
Chọn đúng mode:
- `private-beta`
- `public-launch`

### Phase 2 — Sau khi ship
Chạy theo thứ tự:
1. `/first-customers` — bán 1:1, vòng tròn đồng tâm (friends → community → cold outreach). Chưa "launch" cho đến khi có 100 paying customers.
2. `/pricing` — lock pricing model + tính toán path đến $1,000 MRR
3. `/marketing-plan` — chỉ sau khi có PMF (repeat customers tự sign up)
4. `/grow-sustainably`, `/company-values`, `/minimalist-review` — ongoing

---

## Templates

| File | Phase | Dùng khi nào |
|---|---|---|
| `01-idea-card.md` | 1 | Capture và score idea ban đầu |
| `02-validation-log.md` | 1 | Ghi evidence từ user conversations, outreach, landing page, pilot |
| `03-product-brief.md` | 1 | Lock scope và metrics trước khi build |
| `04-claude-code-session.md` | 1 | Paste vào Claude Code / AI coding assistant |
| `05-build-checklist.md` | 1 → 2 | Chạy trước khi ship; Phase 2 checklist sau khi ship |

**Phase 0 và Phase 2 không có template file riêng** — chạy trực tiếp qua Claude Code với các lệnh `/find-community`, `/validate-idea`, `/processize`, `/first-customers`, `/pricing`, v.v.

---

## Cấu trúc thư mục đề xuất

```text
/ideas-pipeline/
  CLAUDE.md
  README.md
  /templates/
  /ideas/          ← Idea Cards (01)
  /validation/     ← Validation Logs (02)
  /briefs/         ← Product Briefs (03)
  /checklist/      ← Build Checklists (05)
```

---

## Score guide (Idea Card)

8 tiêu chí, mỗi tiêu chí 1–5:

| Tiêu chí | Cần nhìn vào điều gì |
|---|---|
| Pain urgency | Vấn đề có đủ đau ngay bây giờ không? |
| Willingness to pay | Ai đang trả tiền cho cách giải tệ hơn? |
| Distribution advantage | Có đường tới user sớm không? |
| Personal edge | Domain, network, insight, asset sẵn có? |
| Time-to-first-usable-version | Có thể ra bản usable nhanh không? |
| Competition gap | Khoảng trống cụ thể là gì? |
| Retention / repeat usage | Người dùng có quay lại không? |
| Signal so far | Đã có tín hiệu thật nào chưa? |

Điểm tổng chỉ là tín hiệu ban đầu — verdict thật sự được quyết định bởi **quick filter + red flags**, không phải chỉ dựa vào số điểm.

| Tổng /40 | Tín hiệu |
|---|---|
| ≥ 28 | Tín hiệu tốt — thường ra `validate`, `manual-pilot`, hoặc `proceed-to-brief` |
| 18–27 | Vùng xám — cần xem kỹ quick filter và red flags trước khi quyết định |
| < 18 | Tín hiệu yếu — thường ra `park` hoặc `kill-for-now` |

Red flags có quyền override tổng điểm. Một idea 30/40 vẫn có thể bị `kill-for-now` nếu không có cách reach user sớm.

---

## Ví dụ flow đúng

### Ví dụ 1 — Bắt đầu từ community (Phase 0 → Phase 1)
Swing trader trên X nhận ra pain: quá nhiều KOL, không biết ai uy tín.
Tự xây framework chọn lọc KOL cho mình → thấy người khác cũng cần.

→ `/find-community` xác định: crypto swing traders trên X, pain = information noise  
→ `/validate-idea` light check: pain rõ, workaround là follow mù, có thể giải manually  
→ `01 Idea Card` = `manual-pilot`  
→ `02 Validation Log` + `/processize` → tạo manual KOL rating process, deliver cho 5 người  
→ verdict `proceed-to-brief`  
→ `03 Product Brief` = `locked` → build → ship

### Ví dụ 2 — Idea chưa nên build
Idea nghe hay nhưng:
- buyer chưa rõ,
- không biết lấy 10 user đầu từ đâu,
- pain chỉ là nice-to-have.

→ `01 Idea Card` xong thì `park`.

### Ví dụ 3 — Idea nên đi tiếp và grow
Idea có buyer rõ, pain lặp lại hàng tuần, có thể tiếp cận 10 user đầu qua network.

→ `01 Idea Card` = `validate`  
→ `02 Validation Log` = thu evidence  
→ verdict `proceed-to-brief`  
→ `03 Product Brief` = `locked`  
→ `04 AI Code Session` → `05 Build Checklist` → ship  
→ `/first-customers` → `/pricing` → `/marketing-plan`

---

## Quy ước đặt tên file

```text
ideas/2026-03-15-hr-freelancer-tool.md
validation/2026-03-15-hr-freelancer-tool-validation.md
briefs/2026-03-15-hr-freelancer-tool-brief.md
checklist/2026-03-15-hr-freelancer-tool-checklist.md
```
