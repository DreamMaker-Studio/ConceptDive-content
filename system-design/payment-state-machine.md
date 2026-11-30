---
id: system-design-payment-state-machine
title: Luồng thanh toán và đối soát
domain: system design
tags: [system-design, payment, state-machine, reconciliation]
collections: [system-design]
related: [system-design-idempotency-key, system-design-delivery-guarantees, system-design-outbox-and-saga]
created: 2026-11-30
sources:
  - How PaymentIntents work — Stripe Docs | https://docs.stripe.com/payments/paymentintents/lifecycle
  - Idempotent requests — Stripe API Docs | https://docs.stripe.com/api/idempotent_requests
diagrams: [[Cơ chế|payment-state-machine.png|Mỗi giao dịch đi qua các trạng thái rõ ràng và khi mất phản hồi thì ứng dụng hỏi lại trạng thái thay vì gửi lệnh trừ tiền mới], [Bẫy & ranh giới|payment-timeout-trap.png|So sánh xử lý SocketTimeoutException: báo thất bại cho tạo mã mới sẽ trừ tiền hai lần, còn hỏi lại trạng thái theo mã cũ cho kết quả thật]]
---

## Bản 30 giây
Khi bấm thanh toán mà màn hình quay mãi rồi báo lỗi mạng, bạn không biết tiền đã đi hay chưa. Nếu ứng dụng vội báo thất bại và cho bấm lại, người dùng rất dễ bị trừ tiền hai lần. Giải pháp là coi mỗi giao dịch như máy trạng thái rõ ràng, hễ không chắc thì hỏi lại máy chủ.

## Cần biết trước
- system-design-idempotency-key
- system-design-delivery-guarantees

## Vấn đề buộc nó ra đời
Trước đây, nhiều app coi thanh toán chỉ là lệnh API đồng bộ trả về hai trạng thái: thành công hoặc thất bại. Mô hình hai trạng thái này vỡ ngay khi mạng chập chờn hoặc bước xác thực ngân hàng mất nhiều giây.

Nếu người dùng đang nhập OTP hay chuyển khoản mà app bị tắt, kết quả trả về màn hình sẽ mất hút. Tiền đã trừ ở ngân hàng nhưng đơn hàng trên hệ thống vẫn kẹt ở trạng thái chưa thanh toán.

Stripe thiết kế vòng đời `PaymentIntent` như một máy trạng thái có sẵn bước trung gian `processing` (đang xử lý). Mọi thay đổi trạng thái đều do máy chủ quyết định và có thể kiểm tra lại bất cứ lúc nào.

## Nó thực sự là cái gì
Thanh toán không phải là một hàm gọi một phát ăn ngay như tải danh sách bài viết. Thực chất, nó là máy trạng thái trên máy chủ, đi qua `requires_payment_method`, `processing`, rồi chốt ở `succeeded`. Ứng dụng di động chỉ là cửa sổ nhìn vào trạng thái đó, tuyệt đối không tự đoán kết quả khi mất mạng.

## Cơ chế
Trước khi trừ tiền, máy chủ tạo giao dịch có mã riêng ở trạng thái `requires_payment_method` (chờ phương thức thanh toán). Khi người dùng bấm trả tiền, ứng dụng gửi lệnh kèm [Idempotency key](concept:system-design-idempotency-key) và giao dịch chuyển sang `processing`. Nếu rớt mạng, ứng dụng giữ màn hình "đang kiểm tra" rồi gọi API hỏi lại trạng thái theo mã đó. Máy chủ đồng thời nhận webhook từ cổng thanh toán và chạy đối soát định kỳ trước khi chốt `succeeded`.

## Đánh đổi
Mô hình máy trạng thái giúp hệ thống không bao giờ giao hàng nhầm hay để lọt giao dịch bị trừ tiền oan. Đổi lại, giao diện phức tạp hơn vì phải thêm trạng thái "đang xử lý" và cơ chế hỏi lại kết quả. Phía backend cũng phải xây dựng thêm luồng đối soát giữa sổ nội bộ với ngân hàng.

## Nguyên lý gốc
Quy trình kéo dài qua nhiều hệ thống phải có trạng thái trung gian rõ ràng và một nơi duy nhất để tra cứu.

## Key insight
> Lỗi hết giờ chờ mạng khi thanh toán không có nghĩa là giao dịch thất bại, mà có nghĩa là kết quả đang chưa rõ.

## Ví von
Giống như nộp hồ sơ ở quầy hành chính có mã biên nhận. Khi mất điện, bạn cầm mã biên nhận quay lại hỏi kết quả chứ không nộp bộ hồ sơ thứ hai.

## Khuôn mẫu chuẩn
```kotlin
sealed interface PaymentUiState {
    data object Processing : PaymentUiState
    data class Succeeded(val receiptId: String) : PaymentUiState
    data class Unknown(val intentId: String) : PaymentUiState
}

suspend fun reconcile(api: PaymentApi, intentId: String): PaymentUiState =
    when (api.getStatus(intentId).status) {
        "succeeded" -> PaymentUiState.Succeeded(intentId)
        "processing" -> PaymentUiState.Processing
        else -> PaymentUiState.Unknown(intentId)
    }
```

## Bẫy & ranh giới
Bẫy lớn nhất là coi `SocketTimeoutException` như thanh toán thất bại rồi cho người dùng chuyển lại bằng mã mới. Một lỗi khác là tin kết quả từ ứng dụng để giao hàng, thay vì chờ máy chủ chốt `succeeded`. Triệu chứng là khách bị trừ tiền hai lần, hoặc đã trừ thẻ nhưng đơn hàng vẫn báo chưa thanh toán.

## Câu hỏi thực chiến
**Hỏi:** Chuyển tiền: máy chủ đã nhận và trả phản hồi nhưng phản hồi không tới, máy hiện lỗi, người dùng chuyển lại thì sao?
Ứng dụng không báo "thất bại" ngay mà giữ trạng thái chờ kiểm tra rồi hỏi lại trạng thái theo mã cũ. Nếu người dùng bấm thử lại, ứng dụng phải gửi kèm đúng `Idempotency-Key` cũ. Nhờ vậy máy chủ trả lại kết quả `succeeded` đã lưu mà không trừ tiền lần hai.

**Hỏi:** Khi trạng thái giao dịch đang là `processing`, ứng dụng có nên giao hàng hay mở khoá gói cước ngay không?
Không. Theo tài liệu Stripe `PaymentIntents`, `processing` nghĩa là tiền chưa chắc đã về tài khoản, nhất là với chuyển khoản ngân hàng. Bạn chỉ được giao hàng khi máy chủ chốt trạng thái `succeeded`.

**Hỏi:** Người dùng bấm thanh toán xong rồi tắt hẳn ứng dụng, làm sao đơn hàng vẫn được cập nhật thành công?
Vì máy trạng thái nằm trên máy chủ chứ không nằm trên điện thoại. Cổng thanh toán báo kết quả về máy chủ qua webhook, nên khi mở lại app chỉ cần đọc trạng thái mới.

**Hỏi:** Đối soát (reconciliation) làm gì khi đã có webhook báo kết quả rồi?
Webhook vẫn có thể bị rớt, trễ hoặc gửi trùng do đặc tính [at-least-once](concept:system-design-delivery-guarantees). Tác vụ đối soát định kỳ sẽ so sánh sổ giao dịch với ngân hàng để vá mọi đơn bị kẹt.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao lỗi timeout khi thanh toán là trạng thái "chưa rõ" chứ không phải "thất bại".
- [ ] Nêu được vòng đời trạng thái của giao dịch (requires_payment_method, processing, succeeded) và quy tắc chỉ giao hàng khi succeeded.
- [ ] Trình bày được cách ứng dụng hỏi lại trạng thái theo mã giao dịch kết hợp đối soát phía máy chủ.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
