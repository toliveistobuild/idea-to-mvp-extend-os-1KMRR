# Product Brief — [Tên sản phẩm]

> **Linked idea card:** ideas/YYYY-MM-DD-[slug].md  
> **Linked validation log:** validation/YYYY-MM-DD-[slug]-validation.md  
> **Status:** `draft` | `locked` | `in-dev`  
> **Ngày:** YYYY-MM-DD  
> **Owner:** ___

---

## 0. Brief purpose

Tài liệu này dùng để **lock scope đủ hẹp để build**, không phải để mô tả mọi thứ sản phẩm có thể làm trong tương lai.

---

## 1. What we learned from validation

### 1a. Target user / buyer
- **End user:** ___
- **Buyer / payer:** ___
- **Context / trigger:** ___

### 1b. Validation findings
_Điền từ Validation Log. Không để trống nếu muốn lock brief._

- **Pain được confirm:** ___
- **Current workaround:** ___
- **Tín hiệu willingness to pay / willingness to try:** ___
- **Channel acquisition có tín hiệu tốt nhất:** ___
- **Objection / risk lớn nhất:** ___

---

## 2. Product thesis

_[Buyer cụ thể] sẽ dùng / trả tiền cho [sản phẩm] vì nó giúp [outcome cụ thể] tốt hơn đáng kể so với [current workaround]._ 

---

## 3. Delivery model

**Primary model:** `SaaS` | `service + software` | `concierge/manual-first` | `template / info product` | `marketplace` | `internal tool`

**Giải thích tại sao model này hợp lý ở giai đoạn hiện tại:**  
___

---

## 4. Problem & desired outcome

**Problem statement:**  
___

**Desired outcome / magic moment:**  
_[Người dùng phải nhận được giá trị gì rất sớm để hiểu sản phẩm này đáng tiền / đáng quay lại?]_

---

## 5. Scope

### 5a. MVP scope
_Những gì bắt buộc phải có để test core value._

- ___
- ___
- ___

### 5b. V1 next
_Những gì nên làm sau nếu MVP có tín hiệu._

- ___
- ___

### 5c. Not now
_Những gì cố ý chưa làm._

- ___
- ___

---

## 6. Happy path

1. User vào từ [channel]
2. User hiểu value proposition trong [X] giây
3. User hoàn thành [core input / action]
4. System trả ra [core output]
5. User nhận được [value / aha moment]
6. User quay lại hoặc chuyển sang bước trả tiền / pilot / upgrade

---

## 7. Pricing & packaging

**Pricing model:** free / free trial / subscription / credits / one-time / service + software / chưa mở payment

**Initial packaging hypothesis:**  
___

**Khi nào mới nên bật payment thật:**  
___

---

## 8. Distribution plan

**Primary acquisition channel:** ___

**Why this channel:** ___

**First 10 users plan:**  
___

---

## 9. Tech / ops assumptions

> **Lưu ý:** đây là stack gợi ý mặc định để ship nhanh, **không phải requirement bắt buộc**.

**Frontend:** ___  
**Backend / DB:** ___  
**AI / automation layer:** ___  
**Auth:** ___  
**Billing (nếu có):** ___  
**Analytics:** ___  
**Manual ops / concierge step (nếu có):** ___

---

## 10. Success metrics

### Core metrics cho giai đoạn đầu
- **Activation:** ___
- **Value delivery:** ___
- **Retention / repeat usage:** ___
- **Revenue / payment signal:** ___
- **Acquisition efficiency:** ___

### Kill / pause criteria
- ___
- ___

---

## 11. Instrumentation

_Cần track gì ngay từ đầu để biết sản phẩm có đang học được gì không._

_Gợi ý tối thiểu — điều chỉnh theo product:_

- `signup_created` — user tạo tài khoản
- `onboarding_completed` — user xong bước setup đầu tiên
- `first_input_submitted` — user submit input lần đầu
- `first_value_received` — user nhận được output / aha moment
- `paywall_seen` — user chạm paywall (nếu có)
- `checkout_started` — user bắt đầu checkout
- `payment_success` — payment hoàn tất
- `repeat_use_7d` — user quay lại trong 7 ngày

_Thêm events cụ thể của product này:_

- Event 1: ___
- Event 2: ___

---

## 12. Main risks still open

- **Demand risk:** ___
- **Usability risk:** ___
- **Delivery risk:** ___
- **Retention risk:** ___

---

## 13. Lock check

Chỉ chuyển sang `locked` khi:

- [ ] Section 1b đã phản ánh evidence thật từ Validation Log
- [ ] MVP scope đủ hẹp và rõ
- [ ] Có 1 happy path rõ ràng
- [ ] Success metrics đủ để đo học được gì sau khi ship
- [ ] Biết rõ bước manual nào giữ lại tạm thời thay vì automate hết
