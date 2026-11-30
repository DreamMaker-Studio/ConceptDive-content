---
id: system-design-case-hotel-reservation
title: Thiết kế app đặt phòng khách sạn
domain: system design
tags: [system-design, case-study, booking, concurrency, payment]
collections: [system-design, interview-fundamental]
related: [system-design-optimistic-vs-pessimistic-locking, system-design-payment-state-machine, system-design-idempotency-key, system-design-case-stock-trading]
created: 2026-11-30
sources:
  - Avoiding Double Payments in a Distributed Payments System — Airbnb Engineering | https://medium.com/airbnb-engineering/avoiding-double-payments-in-a-distributed-payments-system-2981f6b070bb
  - Range Types & Exclusion Constraints — PostgreSQL Docs | https://www.postgresql.org/docs/current/rangetypes.html#RANGETYPES-CONSTRAINT
  - Idempotent requests — Stripe Docs | https://docs.stripe.com/api/idempotent_requests
diagrams: [[Cơ chế|case-hotel-arch.png|Kiến trúc phía app đặt phòng từ tìm kiếm, giữ phòng tạm tới thanh toán có mã chống trùng], [Cơ chế|case-hotel-hold-sequence.png|Trình tự hai người cùng đặt phòng cuối cùng với cơ chế giữ chỗ tạm và thanh toán], [Đánh đổi|case-hotel-state-machine.png|Máy trạng thái đơn đặt phòng từ giữ tạm, chờ thanh toán tới xác nhận hoặc hết hạn]]
---

## Bản 30 giây
Đề bài yêu cầu thiết kế ứng dụng đặt phòng khách sạn trên di động. Thách thức một là hai người cùng đặt phòng cuối mà không được bán vượt (oversell). Thách thức hai là thanh toán trên mạng chập chờn không được trừ tiền hai lần.

## Cần biết trước
- system-design-optimistic-vs-pessimistic-locking
- system-design-payment-state-machine
- system-design-idempotency-key
- system-design-mobile-interview-framework

## Vấn đề buộc nó ra đời
Đặt phòng là giao dịch kéo dài nhiều phút: chọn phòng, điền thông tin, rồi thanh toán. Nếu chỉ trừ kho ở bước cuối, hai người bấm cùng lúc sẽ đặt trùng một phòng.

Đội ngũ kỹ thuật Airbnb từng công bố hệ thống Orpheus để chặn trừ tiền hai lần khi mạng đứt. Ở tầng lưu trữ, PostgreSQL cung cấp ràng buộc loại trừ (`btree_gist`) cấm hai đơn giao nhau về ngày.

## Nó thực sự là cái gì
App đặt phòng KHÔNG phải bài toán gửi biểu mẫu đơn giản để lưu vào cơ sở dữ liệu. Thực chất, nó là sự phối hợp giữa giữ chỗ tạm có thời hạn (TTL) và máy trạng thái thanh toán.

Phía app phải đồng bộ đồng hồ đếm ngược giữ chỗ từ máy chủ. Khi mạng lỗi, app tuyệt đối không tự ý gửi lại lệnh trừ tiền mới.

## Cơ chế
Theo [khung trả lời system design](concept:system-design-mobile-interview-framework), ta tách luồng đọc và ghi. Màn hình tìm kiếm đọc cache tồn kho gần đúng để phản hồi nhanh. Khi bấm đặt, app gọi `POST /holds` giữ phòng 5–10 phút nhờ [khoá bi quan hoặc lạc quan](concept:system-design-optimistic-vs-pessimistic-locking). App lưu `holdId` vào Room rồi thanh toán kèm [idempotency key](concept:system-design-idempotency-key) theo [luồng thanh toán](concept:system-design-payment-state-machine), giống chống trùng lệnh ở [app chứng khoán](concept:system-design-case-stock-trading).

## Đánh đổi
Giữ phòng tạm (soft lock) giúp khách yên tâm nhập thẻ mà không bị cướp phòng. Đổi lại, kẻ xấu có thể gom giữ chỗ giả nếu không giới hạn tần suất. Tương tự, hiện giá từ cache giúp tìm kiếm nhanh nhưng phải kiểm tra lại giá thật lúc giữ chỗ.

## Nguyên lý gốc
Tách pha giữ tài nguyên khỏi pha thanh toán: dùng khoá mềm có thời hạn thay vì giữ khoá cơ sở dữ liệu.

## Key insight
> Không giữ khoá cơ sở dữ liệu khi khách nhập thẻ; hãy dùng phiếu giữ chỗ tạm có thời hạn.

## Ví von
Giữ chỗ tạm giống lấy vé số thứ tự có hạn 10 phút ở quầy giao dịch. Quá giờ mà chưa thanh toán, hệ thống tự trả chỗ cho người sau.

## Khuôn mẫu chuẩn
```kotlin
@Entity(tableName = "booking_drafts")
data class BookingDraftEntity(
    @PrimaryKey val holdId: String,
    val roomId: String,
    val idempotencyKey: String,
    val expiresAtEpochMs: Long,
    val status: String // HELD, PAYING, CONFIRMED, EXPIRED
)
```

## Bẫy & ranh giới
Giữ chỗ quá lâu làm giảm tỷ lệ lấp phòng khi nhiều người bỏ giỏ hàng giữa chừng. Không dùng đồng hồ điện thoại để kiểm tra hết hạn vì có thể bị chỉnh sai; phải dùng mốc từ máy chủ. Triệu chứng làm sai là tạo mã mới khi mạng rớt gây trừ tiền hai lần, hoặc chốt đơn khi phiếu giữ đã hết hạn.

## Câu hỏi thực chiến
**Hỏi:** Hai người bấm "Đặt phòng" cho phòng cuối cùng ở cùng một mili-giây thì sao?
Chỉ một người tạo được phiếu giữ chỗ. Máy chủ dùng khoá hàng hoặc ràng buộc loại trừ để từ chối người thứ hai bằng mã 409 Conflict.

**Hỏi:** Khách đang nhập thẻ thì đồng hồ 10 phút hết giờ nhưng vẫn bấm thanh toán thì sao?
App khoá nút thanh toán ngay khi hết giờ. Nếu yêu cầu vẫn gửi đi, máy chủ thấy phiếu đã `EXPIRED` và từ chối trước khi trừ tiền.

**Hỏi:** Đã bấm thanh toán, mạng rớt, khách không biết tiền đã trừ chưa thì app làm gì?
App giữ nguyên `idempotencyKey` trong Room và gọi `GET /bookings/{holdId}` hỏi trạng thái. Tuyệt đối không tạo `idempotencyKey` mới để gửi lại lệnh thanh toán.

**Hỏi:** Làm sao chống bot mở nhiều máy giữ hết phòng mà không thanh toán?
Giới hạn số phiếu giữ chỗ đang hoạt động theo tài khoản và thiết bị. Đồng thời giữ thời hạn TTL ngắn (5 đến 10 phút) để tự động nhả phòng.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao phải tách pha giữ phòng tạm (TTL) khỏi pha thanh toán.
- [ ] Trình bày được cách chống bán vượt phòng và chống trừ tiền hai lần (`idempotencyKey`).
- [ ] Xử lý được tình huống rớt mạng lúc thanh toán và hết hạn giữ chỗ.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
