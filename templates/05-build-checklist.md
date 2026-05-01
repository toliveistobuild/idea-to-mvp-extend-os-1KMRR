# Build Checklist — [Tên sản phẩm]

> **Linked brief:** briefs/YYYY-MM-DD-[slug]-brief.md  
> **Mode:** `private-beta` | `public-launch`  
> **Ngày:** YYYY-MM-DD

---

## 0. Ready-to-ship definition

Không được tự gọi là `ready-to-ship` nếu chưa pass các mục sau:

- [ ] Happy path chạy end-to-end
- [ ] Không có blocker crash / dead-end rõ ràng
- [ ] Có loading / empty / error states cơ bản
- [ ] Analytics tối thiểu đã bật
- [ ] Có cách rollback hoặc revert deploy
- [ ] Biết rõ đang ship cho ai: private beta hay public launch

---

## 1. Scope discipline

- [ ] Build bám đúng Product Brief
- [ ] Không lén thêm feature ngoài MVP
- [ ] Những thứ “not now” vẫn đang để ngoài scope
- [ ] Manual steps còn hợp lý, chưa automate quá sớm

---

## 2. Core flow

- [ ] User hiểu value proposition nhanh
- [ ] Input chính dễ điền / rõ ràng
- [ ] Core output xuất hiện đúng như brief
- [ ] Có thể hoàn thành happy path không cần hỗ trợ dev
- [ ] Không có bước nào khiến user bị kẹt vô lý

---

## 3. UX basics

- [ ] Loading state
- [ ] Empty state
- [ ] Error state
- [ ] Success confirmation
- [ ] Mobile / small screen check cơ bản
- [ ] Copy / CTA đủ rõ

---

## 4. Data / logic sanity

- [ ] Chỉ lưu dữ liệu thật sự cần cho MVP
- [ ] Không có data field / table dư thừa rõ ràng
- [ ] Validation input đủ cơ bản
- [ ] Không expose dữ liệu nhạy cảm sai cách

---

## 5. Auth / permissions (nếu có)

- [ ] Auth flow chạy được
- [ ] User không thấy dữ liệu người khác
- [ ] Permission rules đúng cho happy path
- [ ] Guest path được xử lý rõ nếu có

---

## 6. Billing / payment *(bỏ qua section này nếu product chưa có billing)*

- [ ] Chỉ bật billing khi brief yêu cầu
- [ ] Giá / package khớp brief
- [ ] Xử lý retry / duplicate charge hợp lý
- [ ] Có cách test payment an toàn
- [ ] Failure state của payment rõ ràng

---

## 7. AI / automation layer *(bỏ qua section này nếu product không có AI)*

- [ ] Prompt / workflow bám đúng use case
- [ ] Fallback khi model lỗi hoặc timeout
- [ ] Không phụ thuộc model call cho mọi thứ nếu không cần
- [ ] Log được lỗi chính / latency chính
- [ ] Cost risk được nhìn thấy ít nhất ở mức cơ bản

---

## 8. Analytics / learning loop

- [ ] Track activation
- [ ] Track core value event
- [ ] Track repeat usage hoặc equivalent signal
- [ ] Track payment / strong intent signal nếu có
- [ ] Có nơi xem dữ liệu tối thiểu sau launch

---

## 9. Security / ops basics

- [ ] Env vars không hard-code
- [ ] Secrets không commit lên repo
- [ ] Error logs xem được
- [ ] Deploy process rõ ràng
- [ ] Có owner xử lý issue sau khi ship

---

## 10. Legal / trust basics

### Cho private beta
- [ ] Không hứa quá mức so với khả năng thật
- [ ] Có cách liên hệ support / feedback

### Cho public launch
- [ ] Terms / Privacy đủ cơ bản nếu cần thiết
- [ ] Nội dung pricing / cancellation rõ ràng nếu có billing
- [ ] Không dùng asset / data không được phép

---

## 11. Manual QA before release

- [ ] Test happy path ít nhất 3 lần
- [ ] Test với input xấu / thiếu
- [ ] Test trên 2 trình duyệt hoặc 2 thiết bị chính
- [ ] Test trạng thái mạng chậm / lỗi cơ bản nếu liên quan
- [ ] Có 1 người khác test nếu có thể

---

## 12. First 72 hours after ship

- [ ] Theo dõi activation
- [ ] Theo dõi chỗ user drop nhiều nhất
- [ ] Ghi lại bug / confusion lặp lại
- [ ] Gọi / nhắn ít nhất vài user đầu tiên để lấy feedback thô
- [ ] Chỉ sửa blocker hoặc học được gì lớn, không loạn roadmap

---

## 13. Phase 2 — Post-Ship Growth

_Chỉ bắt đầu sau khi Build Checklist hoàn thành và đã ship. Chạy theo thứ tự._

### /first-customers (0 → 100 paying customers)

Bán theo vòng tròn đồng tâm — không skip vòng nào:

- [ ] **Vòng 1 — Friends & Family:** Pitch thẳng, xin mua, xin feedback thật (không xin post mạng xã hội)
- [ ] **Vòng 2 — Community:** Danh sách 10 người đã viết / chia sẻ về vấn đề tương tự → liên hệ cá nhân → walk through product → xin feedback thật
- [ ] **Vòng 3 — Cold outreach:** Email cá nhân hóa từng người, không copy/paste. Mỗi rejection = learning.
- [ ] Chưa "launch" chính thức cho đến khi có 100 paying customers

**Weekly sales goal:** ___  
**Tracking method:** ___

---

### /pricing (lock pricing model)

- [ ] Xác định model: `cost-based` | `value-based` | `hybrid`
- [ ] Initial price point: $___
- [ ] Math check path đến $1,000 MRR:

| Price/tháng | Customers cần |
|---|---|
| $10 | 100 |
| $25 | 40 |
| $50 | 20 |
| $100 | 10 |

**Price hiện tại:** $___ → cần ___ customers → path có realistic không?  
**Khi nào revisit pricing:** ___

---

### /marketing-plan

- [ ] Chỉ bắt đầu khi có repeat customers tự sign up (PMF signal)
- [ ] Focus: content + community, không phải paid ads
- [ ] Primary content channel: ___
- [ ] Cadence: ___

---

### Ongoing

- [ ] `/grow-sustainably` — chạy khi ra quyết định về spending, hiring, scaling
- [ ] `/company-values` — chạy khi bắt đầu thuê người đầu tiên
- [ ] `/minimalist-review` — gut-check bất kỳ business decision nào trước khi làm
