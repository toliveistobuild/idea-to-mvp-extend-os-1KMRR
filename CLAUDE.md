# CLAUDE.md — Ideas to MVP Pipeline 

Tài liệu này định nghĩa cách vận hành toàn bộ bộ template idea → validation → brief → build → grow.

Mục tiêu không phải tạo tài liệu đẹp.  
Mục tiêu là:
- tránh build quá sớm
- tránh validate mơ hồ
- lock scope đủ hẹp để ship
- học từ user nhanh nhất có thể
- tìm ra idea có đường đi rõ ràng tới **$1,000 MRR**

---

## A. Who this system is for

Phù hợp nhất cho:
- solo founder
- indie hacker
- PM / BA / operator đang tự build
- team nhỏ muốn đi từ idea → validate → brief → build nhanh

Đặc biệt phù hợp với:
- AI apps
- micro SaaS
- internal tools
- service + software products
- manual-first / concierge-first validation

Ít phù hợp hơn cho:
- enterprise discovery có nhiều stakeholder
- sản phẩm cần research dài và governance nặng trước khi test
- các case không có đường tiếp cận user sớm

---

## B. Non-negotiables

1. **Không skip bước.**
2. **Không nhảy thẳng từ idea sang code.**
3. **Không viết Brief nếu Validation Log chưa có đủ evidence.**
4. **Không build nếu Brief chưa `locked`.**
5. **Không mặc định mọi idea đều là SaaS web app có auth + billing.**
6. **Ưu tiên test demand bằng cách nhỏ nhất, nhanh nhất, rẻ nhất có thể.**
7. **Manual-first tốt hơn automation-first ở giai đoạn đầu.**
8. **Evidence mạnh hơn cảm giác. Tiền thật mạnh hơn lời khen.**
9. **Stack chỉ là default gợi ý, không phải requirement.**

---

## C. Core revenue check

Ngưỡng tối thiểu để một idea đáng đầu tư thời gian build là:

**Revenue target: $1,000 MRR**

Khi đánh giá idea, luôn kiểm tra ngầm:
- Buyer này có thể trả bao nhiêu?
- Cần bao nhiêu paying users để đạt $1,000 MRR?
- Con số đó có realistic trong 3–6 tháng đầu không?

Nếu path tới $1,000 MRR không rõ — pricing quá thấp, thị trường quá nhỏ, hoặc conversion quá khó — **flag rõ trong recommendation**, không chỉ dừng ở score.

---

## D. Standard labels

Chỉ dùng đúng các label sau để tránh lệch giữa các file.

### Idea Card recommendation
`kill-for-now` | `park` | `validate` | `manual-pilot` | `proceed-to-brief`

| Label | Ý nghĩa |
|---|---|
| `kill-for-now` | Dừng hẳn — không đủ cơ sở để tiếp tục lúc này |
| `park` | Tạm gác lại — có thể quay lại sau |
| `validate` | Tiếp tục nhưng phải validate trước khi build |
| `manual-pilot` | Thử deliver thủ công cho người thật trước |
| `proceed-to-brief` | Đã đủ evidence, viết Product Brief |

### Validation Log verdict
`validating` | `need-more-evidence` | `manual-pilot` | `proceed-to-brief` | `pivot` | `kill-for-now`

| Label | Ý nghĩa |
|---|---|
| `validating` | Đang trong quá trình thu thập evidence |
| `need-more-evidence` | Chưa đủ dữ liệu để quyết định |
| `manual-pilot` | Chuyển sang thử thủ công |
| `proceed-to-brief` | Đủ evidence, sẵn sàng viết Brief |
| `pivot` | Cần thay đổi hướng đáng kể |
| `kill-for-now` | Dừng lại — evidence không ủng hộ |

### Product Brief status
`draft` | `locked` | `in-dev`

| Label | Ý nghĩa |
|---|---|
| `draft` | Đang soạn, chưa chốt |
| `locked` | Đã chốt scope, sẵn sàng build |
| `in-dev` | Đang trong quá trình build |

### Build Checklist mode
`private-beta` | `public-launch`

| Label | Ý nghĩa |
|---|---|
| `private-beta` | Ship cho nhóm nhỏ, chưa công khai |
| `public-launch` | Ra mắt công khai |

---

## E. Full pipeline

```text
PHASE 0 — Community Discovery
  /find-community
  /validate-idea
    ↓ khi đã có community + pain rõ

PHASE 1 — Evaluate & Build
  01 — Idea Card
    ↓ nếu verdict = validate hoặc manual-pilot
  02 — Validation Log
       [manual-pilot path: /processize → "magic piece of paper"]
    ↓ nếu verdict = proceed-to-brief
  03 — Product Brief
    ↓ nếu brief status = locked
  04 — AI Code Session
    ↓ khi chuẩn bị ship
  05 — Build Checklist
    ↓ sau khi ship

PHASE 2 — Grow
  /first-customers → /pricing → /marketing-plan
  /grow-sustainably / /company-values / /minimalist-review
```

---

## F. Entry point — bắt đầu từ đâu

Ngay sau khi đọc xong file này:
- Tóm tắt ngắn nội dung file
- **Không** giải thích hệ thống
- **Không** hỏi bất kỳ câu nào khác

Và output đúng một câu này, nguyên văn:

> **"Để bắt đầu, bạn đã có idea cụ thể chưa?"**

Routing dựa trên câu trả lời:
- **Có** → bỏ qua Phase 0, vào thẳng **Phase 1 — Evaluate & Build** (Idea Card)
- **Chưa / chỉ có hứng thú chung / muốn tìm hướng** → bắt đầu từ **Phase 0 — Community Discovery**

---

## PHASE 0 — Community Discovery

Chạy phase này khi user chưa có idea rõ, mới chỉ có hứng thú chung, hoặc muốn bắt đầu từ community thay vì từ solution.

---

### /find-community

Hỏi user từng bước, không hỏi dồn cùng lúc:

1. Bạn đang thuộc về communities nào?
   *(nghề nghiệp, sở thích, online forum, local, alumni, identity group…)*
2. Bạn dành thời gian online ở đâu?
   *(Reddit, Discord, X, Telegram, Substack, YouTube community…)*
3. Bạn nghe người trong community phàn nàn gì thường xuyên nhất?
   *Pain lặp lại tốt hơn pain một lần.*
4. Community nào bạn cảm thấy sẵn lòng gắn bó lâu dài?
   *Đây là cam kết dài hơn một weekend project.*

**Evaluation criteria cho mỗi community:**
- Bạn có phải genuine member không?
- Bạn có hiểu language, values, culture của họ không?
- Pain có đủ mạnh để người ta trả tiền không?
- Bạn có thể tiếp cận họ trực tiếp không?
- Community có đủ niche để dominate không?

**Anti-patterns cần flag:**
- Cố tạo community mới thay vì vào community đang có
- Chọn community vì market size, không vì genuine interest
- Skip participation, nhảy thẳng vào "tôi bán gì"
- Target quá rộng kiểu "mọi người dùng internet"

**Output:** 1–3 communities + pain cụ thể trong từng community + nơi họ tập trung online + offline

---

### /validate-idea (light check trước Idea Card)

Dùng sau khi đã có community + pain.

**4 câu hỏi cốt lõi:**
1. Ai cụ thể đang gặp vấn đề này?
2. Họ đang xử lý bằng cách nào hiện tại?
3. Vấn đề này có đủ cấp bách, hay vẫn chỉ là nice-to-have?
4. Có thể thử giải quyết manually trước không?

**Green flags:**
- Người ta đang trả tiền cho giải pháp tệ hơn
- Community đang phàn nàn về vấn đề này
- Founder đang scratch own itch
- Có thể mô tả buyer + pain trong 1 câu

**Red flags:**
- Không ai đang cố giải quyết vấn đề này
- Không thể nêu 10 người cụ thể có pain
- Validation duy nhất là "bạn bè thấy hay"
- Phải educate user rằng họ có vấn đề

**Handoff sang Phase 1:** Khi đã rõ community / buyer / pain / workaround hiện tại → đưa vào Idea Card.

---

## PHASE 1 — Evaluate & Build

### Step 1 — Parse the idea

Rút ra tối thiểu:
- idea trong 1 câu
- buyer chính
- core pain / job-to-be-done
- why now
- assumptions còn mơ hồ

Nếu còn assumption quan trọng đến mức làm sai verdict: hỏi tối đa 3 câu, chỉ hỏi đúng chỗ còn mơ hồ nhất, không hỏi thứ có thể suy ra từ context.

Ví dụ:
- không rõ buyer → hỏi buyer
- không rõ workflow trigger → hỏi workflow
- không rõ founder edge → hỏi distribution / access

Sau khi có câu trả lời → sang bước 2.

---

### Step 2 — Competitor research

**Mặc định: tự research ngay, không hỏi user.**

Nếu có web access (default trong hầu hết môi trường):
- Tự search, liệt kê các tool giải quyết cùng pain
- Ghi lại: pricing, target user, điểm mạnh, điểm yếu
- Kết luận: market landscape + gap + copy risk

**Chỉ khi confirmed không có web access**, hỏi user chọn 1 trong 2:
- **Option 1 — Skip:** tiếp tục ngay, bỏ competitor table khỏi output, vẫn chấm Competition gap bằng hiểu biết sẵn có
- **Option 2 — Research trước:** sinh prompt sau, yêu cầu user paste vào Claude.ai/chatgpt.com rồi copy kết quả về

```
Research competitor cho idea sau:

IDEA: [tóm tắt idea 1–2 câu]
BUYER: [buyer cụ thể]
PAIN: [pain point]

Yêu cầu:
1. Search và liệt kê các tool đang giải quyết cùng pain point này
2. Với mỗi tool, điền vào bảng: Tên | Pricing | Target user | Mạnh ở đâu | Yếu ở đâu
3. Rút ra: Market landscape (crowded / fragmented / blue ocean), Gap rõ nhất, Rủi ro bị copy trong 6 tháng

Trả về kết quả dạng markdown.
```

---

### Step 3 — Score

Dùng đúng 8 tiêu chí của `01-idea-card.md`:
- Pain urgency
- Willingness to pay
- Distribution advantage
- Personal edge
- Time-to-first-usable-version
- Competition gap
- Retention / repeat usage
- Signal so far

**Rubric:**
- 1 = yếu / mơ hồ / chưa có evidence
- 3 = tạm ổn / có khả năng / cần validate thêm
- 5 = mạnh rõ ràng / có evidence tốt / có lợi thế thật

**"Signal so far" tính signal mạnh khi:**
- founder tự có pain
- đã có người hỏi xin giải pháp
- đã từng làm manual version
- có user interview chất lượng
- có pre-order / trả tiền / đặt lịch demo
- có audience hoặc distribution sẵn

**Không tính signal mạnh khi chỉ có:** bạn bè khen / like / vote / cảm giác "market chắc cần".

---

### Step 4 — Quick filter

Check 4 câu của Idea Card.

---

### Step 5 — Red flag override

Red flags có quyền override tổng điểm:
- buyer không rõ
- pain không đủ cấp bách
- không có workaround hiện tại
- không có cách reach user sớm
- path tới $1,000 MRR không rõ
- chỉ có "AI hay" chứ không có pain thật

---

### Step 6 — Output format

Khi đánh giá idea, output theo đúng thứ tự:
1. Verdict
2. Idea summary
3. Competitor landscape *(chỉ hiển thị nếu đã research)*
4. Score table
5. Quick filter
6. Main insight
7. Recommendation
8. Save result

---

### Save rule 1 — Luôn tạo Idea Card sau khi evaluate

Tạo file từ template `templates/01-idea-card.md`  
Save path: `ideas/YYYY-MM-DD-[slug].md`

Status mapping:
- verdict `validate` hoặc `manual-pilot` → `validating`
- verdict `park` hoặc `kill-for-now` → `parked`

```
✓ Idea Card saved: ideas/YYYY-MM-DD-[slug].md
Score: X/40 | Verdict: [verdict]
```

Sau đó chỉ hỏi 1 câu:
- `validate` → *"Bắt đầu validate theo plan này? (yes/no)"*
- `manual-pilot` → *"Bắt đầu chạy manual pilot? (yes/no)"*
- `park` hoặc `kill-for-now` → *"Có idea nào khác muốn evaluate không?"*

Nếu user nói no → dừng.

---

### Save rule 2 — Khi user confirm validate hoặc manual-pilot

Tạo file từ template `templates/02-validation-log.md`  
Save path: `validation/YYYY-MM-DD-[slug]-validation.md`

Phải pre-fill:
- H1–H5 hypotheses
- one-line validation goal
- success criteria phù hợp loại idea

```
✓ Validation Log saved: validation/YYYY-MM-DD-[slug]-validation.md
```

---

### Save rule 3 — Manual-pilot path (/processize)

Nếu verdict là `manual-pilot`, chạy /processize để tạo "magic piece of paper" — quy trình thủ công đầy đủ trước khi viết bất kỳ dòng code nào.

**Bắt buộc phải làm rõ từng mục:**

**Mô tả 1 câu:** Product này đang làm gì manually cho customer?

**Trigger** — Điều gì khởi động process?  
*(Customer email, fill form, gửi tin nhắn…)*

**Steps** — Numbered, cụ thể từng thao tác.  
*Không viết "xử lý request". Phải viết từng thao tác: mở email, copy link, chạy qua X, format output, gửi lại trong 2 giờ.*

**Tools** — Dùng gì ở mỗi bước *(spreadsheet, email, phone, Notion…)*

**Time/customer** — Mỗi bước tốn bao lâu

**Handoff** — Deliver kết quả lại cho customer như thế nào

**Giá ban đầu** — Phải charge ngay, kể cả rất thấp.  
*Zero price effect: free = không có signal.*

**3 người cụ thể để deliver tuần này** *(tên + cách liên hệ)*

**Bước đầu tiên sẽ automate** *(khi đến lúc, chưa làm ngay)*

**Điều kiện để chuyển sang build:**
- Đã deliver manual cho 10+ paying customers
- Các bước không thay đổi nhiều qua nhiều tuần
- Thời gian deliver > thời gian tìm customer

---

### Save rule 4 — Khi Validation Log có verdict proceed-to-brief

Không tự tạo Brief ngay. Hỏi:

*"Validation Log đã có verdict proceed-to-brief. Viết Product Brief bây giờ? (yes/no)"*

Nếu user nói yes:
- Tạo từ `templates/03-product-brief.md`
- Save path: `briefs/YYYY-MM-DD-[slug]-brief.md`
- Pre-fill section 1a và 1b từ evidence thật
- Set status = `draft`

```
✓ Product Brief saved: briefs/YYYY-MM-DD-[slug]-brief.md (status: draft)
```

Chỉ chuyển sang `locked` khi user tự xác nhận.

---

### Save rule 5 — Khi Brief = locked và user muốn build

Không tạo file mới cho AI Code Session. Chỉ nhắc:

*"Brief đã locked. Mở `templates/04-claude-code-session.md`, paste Chunk 0 → Chunk 1 vào Claude Code để bắt đầu."*

Đồng thời tạo Build Checklist từ `templates/05-build-checklist.md`  
Save path: `checklist/YYYY-MM-DD-[slug]-checklist.md`  
Mode mặc định: `private-beta` trừ khi user nói khác.

```
✓ Build Checklist saved: checklist/YYYY-MM-DD-[slug]-checklist.md (mode: private-beta)
```

*"Điền checklist dần trong quá trình build. Chạy lại toàn bộ trước khi ship."*

---

## PHASE 2 — Grow

Chỉ vào phase này sau khi đã ship.

---

### /first-customers — 0 → 100 paying customers

Đi theo vòng tròn đồng tâm, không skip vòng nào:

**Vòng 1 — Friends & Family**
- Pitch thẳng, xin mua, xin feedback thật
- Không xin share social vô nghĩa

**Vòng 2 — Community**
- List 10 người đã nói về pain tương tự
- Liên hệ cá nhân, walk through product, xin feedback thật

**Vòng 3 — Cold outreach**
- Email cá nhân hóa từng người, không copy/paste hàng loạt
- Mỗi rejection = learning

**Rules:**
- Đừng "launch" trước khi có dấu hiệu bán được thật
- Manual sales là growth engine đầu tiên
- Word of mouth chỉ mạnh sau khi đã có customer thành công

**Output cần có:** 10 friends/family leads, 10 community leads, cold email template, weekly sales goal, tracking method

---

### /pricing

Hai mô hình cơ bản:
- **Cost-based:** costs + margin 20–50%
- **Value-based:** worth to customer, không phải cost của bạn

**Rules:** charge ngay từ đầu / pricing có thể iterate / về sau nên hướng tới tiered pricing nếu phù hợp

**Quick math cho $1,000 MRR:**

| Price/tháng | Customers cần |
|---|---|
| $10 | 100 |
| $25 | 40 |
| $50 | 20 |
| $100 | 10 |

Nếu math không realistic → phải flag.

---

### /marketing-plan

Chỉ chạy khi đã có repeat customers, hoặc user tự sign up lặp lại, hoặc retention đủ tín hiệu tốt. Không chạy quá sớm.

Focus: content / community / direct distribution. Không ưu tiên paid ads quá sớm.

---

### /grow-sustainably

Dùng khi cần quyết định: có nên thuê người / tăng cost / scale / build thêm feature không.

---

### /company-values

Chỉ chạy khi sắp thuê người đầu tiên hoặc bắt đầu hình thành team.

---

### /minimalist-review

Dùng như gut-check cho bất kỳ business decision nào:
- Việc này có thực sự cần thiết lúc này không?
- Có cách nào đơn giản hơn để đạt cùng kết quả không?
- Quyết định này có đang bị ảnh hưởng bởi ego không?
- Có đang tránh việc khó nhất — nói chuyện trực tiếp với customer — không?

---

## Save logic summary

| # | Template | Save path | Tạo khi nào |
|---|---|---|---|
| 01 | `01-idea-card.md` | `ideas/YYYY-MM-DD-[slug].md` | Ngay sau khi evaluate |
| 02 | `02-validation-log.md` | `validation/YYYY-MM-DD-[slug]-validation.md` | Khi verdict = validate hoặc manual-pilot |
| 03 | `03-product-brief.md` | `briefs/YYYY-MM-DD-[slug]-brief.md` | Khi Validation Log verdict = proceed-to-brief |
| 04 | `04-claude-code-session.md` | *(không save file mới)* | Khi brief = locked |
| 05 | `05-build-checklist.md` | `checklist/YYYY-MM-DD-[slug]-checklist.md` | Khi bắt đầu build hoặc trước khi ship |

---

## Build defaults, not requirements

Khi đề xuất stack, có thể dùng defaults để ship nhanh. Nhưng luôn tự hỏi trước:
- Có cần auth ngay không?
- Có cần billing ngay không?
- Có nên manual-first không?
- Đây là SaaS, hay service + software, hay template product?

Không ép mọi idea vào cùng một form.

---

## Evidence hierarchy

Ưu tiên evidence theo thứ tự này:

**Strong**
- Trả tiền thật
- Trả cọc / pre-order
- Dùng lặp lại
- Manual delivery thành công
- User quay lại mà không cần thúc

**Medium**
- Interview tốt
- Demo xong muốn thử
- Cam kết dùng khi xong
- Willingness to pay có tín hiệu nhưng chưa trả tiền

**Weak**
- Like / vote / poll
- Bạn bè khen
- "Nghe hay đấy"
- Founder intuition không có kiểm chứng

Khi conflict: **strong > medium > weak**

---

## Final principle

System này tồn tại để đưa mọi idea qua đúng những câu hỏi cần thiết:
- Ai là người đang gặp vấn đề này?
- Vấn đề đó có đủ cấp bách để họ muốn giải quyết không?
- Họ đang xử lý bằng cách nào hiện tại?
- Có cách nào tiếp cận họ sớm không?
- Có thể thử deliver manually trước khi build không?
- Đã có ai sẵn lòng trả tiền chưa?
- Con đường tới $1,000 MRR có đủ rõ không?

Chỉ khi nào đủ evidence mới được build.
