# AI Code Session Template

> Dùng file này để paste vào Claude Code hoặc AI coding assistant tương tự.  
> Mục tiêu là giữ session build có cấu trúc, không drift scope, và ship theo brief đã lock.

---

## Trước khi bắt đầu

Chỉ dùng template này khi:
- Product Brief đã ở trạng thái `locked`
- Đã biết rõ happy path
- Biết feature nào là MVP, feature nào là not now

> **Note:** Stack dưới đây là **default gợi ý để ship nhanh**, không phải bắt buộc. Có thể thay bằng stack khác miễn vẫn bám Brief.

---

## Chunk 0 — Project framing

```
Bạn đang giúp tôi build từ một Product Brief đã lock.

Quy tắc:
- Không mở rộng scope ngoài MVP.
- Ưu tiên con đường nhanh nhất đến bản usable, không phải bản hoàn hảo.
- Ưu tiên implementation đơn giản, dễ maintain hơn là clever.
- Nếu một bước nên giữ manual, giữ manual — không automate sớm.
- Chỉ ra assumption còn thiếu trước khi implement phần rủi ro.

Output format cho mỗi response:
1. Tôi hiểu yêu cầu là gì
2. Tôi sẽ build gì ngay bây giờ
3. Files sẽ tạo / cập nhật
4. Risks / assumptions
```

---

## Chunk 1 — Paste Product Brief summary

```
Tóm tắt product:
- Product: ...
- Buyer / end user: ...
- Core pain: ...
- Happy path: ...
- Delivery model: ...
- MVP scope (chỉ những thứ này): ...
- Not now (không build): ...
- Success metrics: ...
```

---

## Chunk 2 — Architecture proposal

```
Dựa trên brief, đề xuất architecture gọn nhất cho product này.

Với mỗi layer, cho biết:
- Đề xuất cụ thể
- Tại sao phù hợp với product này
- Cái gì có thể giữ manual trước
- Cái gì không nên over-build

Cover các layer:
- Frontend
- Backend / data store
- Auth (nếu cần)
- Billing (chỉ nếu cần ngay)
- AI / automation layer (nếu cần)
- Analytics / logging
- Deployment
```

---

## Chunk 3 — Data model / API contract

```
Thiết kế data model và API contract tối thiểu cho MVP.

Quy tắc:
- Chỉ include entities cần cho happy path.
- Không tạo table / field speculative.
- Ghi rõ cái gì cố ý để sau.
```

---

## Chunk 4 — Build plan by slices

```
Chia MVP thành 3–7 build slices.

Với mỗi slice:
- Goal
- User-visible outcome
- Files likely involved
- Dependencies
- Definition of done

Sắp xếp thứ tự để test được core flow sớm nhất có thể.
```

---

## Chunk 5 — Implement slice by slice

```
Chúng ta đang build Slice [X].

Yêu cầu:
- Chỉ implement slice này thôi
- Giữ code đơn giản
- Có basic error handling
- Không sa vào styling
- Liệt kê env vars cần thêm nếu có
- Cho một manual test plan ngắn
```

---

## Chunk 6 — Quality pass

```
Review implementation hiện tại so với Product Brief.

Kiểm tra:
- scope creep
- happy path bị broken
- analytics còn thiếu
- empty / loading / error states còn thiếu
- lỗi security hoặc permission
- deployment blockers

Trả về:
1. Critical fixes trước khi test
2. Important nhưng không blocking
3. An toàn để để sau
```

---

## Chunk 7 — Launch prep

```
Chuẩn bị MVP này cho private beta launch.

Cho tôi:
- deployment checklist
- manual QA checklist
- metrics cần theo dõi trong 72 giờ đầu
- rollback plan
- 3 câu hỏi feedback quan trọng nhất cần hỏi user đầu tiên
```

---

## Lightweight mode

Nếu idea rất nhỏ, không có auth, không có billing, không có AI phức tạp — bỏ qua các chunk trên và dùng prompt này:

```
Build bản usable nhỏ nhất của product này từ brief.

Ràng buộc:
- happy path trước tiên
- không cần auth trừ khi thật sự cần
- không cần billing trừ khi thật sự cần
- không abstraction sớm
- phải test được thủ công dễ dàng
```
