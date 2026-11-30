---
id: system-design-idempotency-key
title: Idempotency key
domain: system design
tags: [system-design, idempotency, payment, api, retry]
collections: [system-design]
related: [system-design-retry-backoff-jitter, system-design-delivery-guarantees, system-design-payment-state-machine]
created: 2026-11-30
sources:
  - Idempotent requests — Stripe API Docs | https://docs.stripe.com/api/idempotent_requests
  - RFC 9110 HTTP Semantics, Section 9.2.2 — IETF | https://www.rfc-editor.org/rfc/rfc9110
diagrams: [[Vấn đề buộc nó ra đời|idempotency-key-double-charge.png|Gửi lại lệnh POST thường khi rớt phản hồi khiến máy chủ trừ tiền lần hai], [Cơ chế|idempotency-key.png|Máy khách gửi kèm Idempotency-Key khi thử lại để máy chủ trả về kết quả cũ thay vì trừ tiền lần hai], [Bẫy & ranh giới|idempotency-key-bay-khoa.png|So sánh luồng sai sinh khoá trong Interceptor và luồng đúng sinh một lần ở tầng màn hình]]
---

## Bản 30 giây
Khi bạn bấm chuyển tiền mà mạng rớt giữa chừng, ứng dụng không biết máy chủ đã trừ tiền hay chưa. Nếu bấm gửi lại, bạn có thể bị trừ tiền hai lần. Giải pháp là gắn một mã duy nhất cho mỗi thao tác để máy chủ nhận ra bản gửi lại và trả kết quả cũ.

## Cần biết trước
- system-design-retry-backoff-jitter

## Vấn đề buộc nó ra đời
Trong chuẩn HTTP `RFC 9110` (2022, Mục 9.2.2), các lệnh như `GET`, `PUT`, `DELETE` có tính idempotent (chạy nhiều lần vẫn cho một kết quả). Riêng lệnh `POST` tạo đơn hàng hay chuyển tiền thì không có tính chất đó.

Khi mạng di động chập chờn, ứng dụng phải dùng [thử lại có backoff](concept:system-design-retry-backoff-jitter) để gửi lại yêu cầu bị hết giờ chờ. Nếu gửi lại một lệnh `POST` bình thường, máy chủ sẽ tưởng đó là giao dịch mới và trừ tiền khách hàng hai lần.

Các cổng thanh toán như Stripe đưa ra header `Idempotency-Key` để biến lệnh `POST` thành thao tác an toàn khi gửi lại. Máy khách tự sinh mã ngẫu nhiên cho mỗi lần bấm nút, còn máy chủ dùng mã đó để chống chạy lặp.

## Nó thực sự là cái gì
`Idempotency-Key` không phải là mã đơn hàng hay mã người dùng để tìm kiếm dữ liệu. Thực chất, nó là một mã khoá chống trùng do máy khách tạo ra cho đúng một ý định thao tác. Máy chủ lưu mã này cùng kết quả xử lý vào bộ nhớ bền vững. Khi thấy mã cũ gửi lại, máy chủ bỏ qua bước trừ tiền và trả lại đúng phản hồi ban đầu.

## Cơ chế
Trước khi gọi API, ứng dụng sinh một chuỗi ngẫu nhiên `UUIDv4` (chuỗi định danh 128 bit) và gắn vào header `Idempotency-Key`. Máy chủ kiểm tra bảng khoá trong cùng giao dịch cơ sở dữ liệu với bước trừ tiền. Nếu khoá chưa tồn tại, máy chủ thực thi giao dịch, lưu lại mã khoá kèm tham số và kết quả trả về. Nếu khoá đã có, máy chủ so sánh tham số gửi lên rồi trả kết quả cũ, hoặc báo lỗi nếu tham số đổi.

## Đánh đổi
Bạn loại bỏ được nỗi sợ trừ tiền hai lần khi mạng rớt hoặc người dùng bấm đúp nút thanh toán. Đổi lại, máy chủ tốn thêm dung lượng lưu bảng khoá và thêm một bước tra cứu cơ sở dữ liệu cho mỗi lệnh ghi. Theo tài liệu Stripe API v1, khoá chỉ được giữ ít nhất 24 giờ rồi tự xoá để tránh phình bộ nhớ.

## Nguyên lý gốc
Tách "ý định của người dùng" khỏi "số lần gói tin đi qua mạng" để biến thao tác ghi thành lặp lại an toàn.

## Key insight
> `Idempotency-Key` không ngăn yêu cầu bị gửi hai lần qua mạng, mà ngăn máy chủ thực thi tác dụng phụ lần thứ hai.

## Ví von
Giống như bạn gửi phiếu rút tiền có đánh số seri riêng. Nếu nhân viên giao dịch nhận hai tờ phiếu trùng số seri, họ chỉ đưa lại biên lai cũ chứ không phát thêm tiền.

## Khuôn mẫu chuẩn
```kotlin
interface TransferApi {
    @POST("v1/transfers")
    suspend fun transfer(
        @Header("Idempotency-Key") key: String,
        @Body body: TransferRequest
    ): TransferResponse
}

class TransferUseCase(private val api: TransferApi) {
    suspend fun send(key: String, req: TransferRequest) = api.transfer(key, req)
}
```

## Bẫy & ranh giới
Bẫy lớn nhất là sinh `UUIDv4` mới ngay bên trong vòng lặp thử lại hoặc trong `Interceptor` mạng. Lúc đó mỗi lần gửi lại mang một mã khác nhau, khiến cơ chế chống trùng vô hiệu hoàn toàn. Bạn cũng không được đưa email hay số thẻ vào làm khoá, và Stripe giới hạn khoá tối đa 255 ký tự. Triệu chứng khi sai là người dùng bị trừ tiền hai lần, hoặc gặp lỗi sai tham số do dùng lại khoá cũ.

## Câu hỏi thực chiến
**Hỏi:** Chuyển tiền: máy chủ đã nhận và trả phản hồi nhưng phản hồi không tới, máy hiện lỗi, người dùng chuyển lại thì sao?
Nếu ứng dụng giữ nguyên `Idempotency-Key` của lần bấm đó, máy chủ sẽ không trừ tiền lần hai. Nó nhận ra mã khoá đã xử lý xong và trả về đúng biên lai thành công cũ. Ngược lại, nếu bạn sinh mã mới mỗi lần bấm lại, người dùng sẽ bị trừ tiền hai lần.

**Hỏi:** Có nên sinh `Idempotency-Key` tự động trong OkHttp Interceptor cho mọi request không?
Không. `Interceptor` chạy lại mỗi khi mạng tự thử lại, nên sinh khoá ở đó sẽ tạo ra mã mới cho cùng một giao dịch. Khoá phải được sinh một lần duy nhất ở tầng màn hình hoặc cơ sở dữ liệu cục bộ ngay khi người dùng bấm nút.

**Hỏi:** Nếu người dùng cố tình chuyển 500 nghìn cho cùng một người hai lần liên tiếp thì có bị chặn không?
Không, nếu bạn sinh khoá mới cho mỗi lần bấm nút chủ động sau khi giao dịch trước đã kết thúc. Hai lần chuyển tiền đó là hai ý định khác nhau nên có hai `Idempotency-Key` khác nhau.

**Hỏi:** Dùng lại một `Idempotency-Key` cũ nhưng đổi số tiền từ 100 nghìn thành 200 nghìn thì máy chủ làm gì?
Máy chủ sẽ từ chối và trả về lỗi ngay. Lớp kiểm tra idempotency luôn so sánh tham số mới với tham số gốc đã lưu để ngăn lỗi tái sử dụng khoá nhầm lẫn.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao lệnh POST không tự có tính idempotent theo RFC 9110 và cần gắn Idempotency-Key.
- [ ] Trình bày được luồng máy chủ kiểm tra khoá, so sánh tham số và trả lại kết quả cũ khi nhận yêu cầu trùng.
- [ ] Chỉ ra được bẫy sinh khoá mới bên trong vòng lặp retry hoặc Interceptor mạng.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
