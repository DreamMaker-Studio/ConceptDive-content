---
id: system-design-timeout-and-cancellation
title: Timeout và huỷ yêu cầu
domain: system design
tags: [system-design, networking, timeout, cancellation, okhttp]
collections: [system-design]
related: [system-design-retry-backoff-jitter, android-retrofit-and-okhttp, kotlin-structured-concurrency]
created: 2026-11-30
sources:
  - Timeouts, retries, and backoff with jitter — Amazon Builders' Library | https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
  - OkHttp Calls & Timeouts — Square | https://lysine.dev/okhttp/features/calls/
  - Cancellation and timeouts — Kotlin Docs | https://kotlinlang.org/docs/cancellation-and-timeouts.html
diagrams: [[Cơ chế|timeout-cancellation-flow.png|OkHttp chia hạn chót theo pha kết nối, đọc, ghi và đóng socket ngay khi coroutine bị huỷ], [Bẫy & ranh giới|timeout-and-cancellation-traps.png|Bẫy nuốt CancellationException làm socket chạy ngầm đặt cạnh luồng đúng ném lại ngoại lệ huỷ]]
---

## Bản 30 giây
Khi sóng yếu, một yêu cầu mạng không có hạn chót sẽ treo màn hình mãi và giữ chặt bộ nhớ. Giải pháp là đặt giới hạn thời gian cho từng chặng gọi mạng và huỷ ngay khi người dùng rời màn hình. Nhờ vậy, app giải phóng kết nối kịp lúc và báo lỗi rõ ràng.

## Cần biết trước
- android-retrofit-and-okhttp
- kotlin-structured-concurrency

## Vấn đề buộc nó ra đời
Trong Amazon Builders' Library, kỹ sư Marc Brooker chỉ ra rằng gọi mạng thiếu timeout (giới hạn chờ) rất dễ gây sập dây chuyền. Khi máy chủ chậm hoặc gói tin rơi giữa đường, phía gọi cứ đứng chờ mãi, giữ chặt luồng và bộ nhớ.

Trên điện thoại, người dùng liên tục mở rồi đóng màn hình. Nếu yêu cầu cũ không bị huỷ khi rời màn hình, kết nối vẫn mở ngầm gây tốn pin và trả dữ liệu sai chỗ.

## Nó thực sự là cái gì
Timeout không phải một đồng hồ duy nhất đếm từ lúc bấm nút đến lúc thấy dữ liệu. Thực chất, nó là nhiều mốc cắt ở tầng kết nối và tầng ứng dụng. OkHttp chia thành `connectTimeout` (bắt tay kết nối), `readTimeout` (chờ nhận gói tin), `writeTimeout` (gửi gói tin) và `callTimeout` (tổng thời gian).

## Cơ chế
Mặc định trong OkHttp, `connectTimeout`, `readTimeout` và `writeTimeout` đều là 10 giây, còn `callTimeout` là 0 (không giới hạn). Nếu máy chủ nhỏ giọt 1 byte mỗi 9 giây, `readTimeout` liên tục đặt lại và cuộc gọi kéo dài hàng phút. Khi đặt `callTimeout` hoặc dùng `withTimeout` của Kotlin, hệ thống cắt ngang toàn bộ cuộc gọi khi quá hạn. Lúc thoát màn hình, `viewModelScope` huỷ coroutine, Retrofit gọi `Call.cancel()` để đóng socket (ổ cắm mạng) ngay.

## Đánh đổi
Đặt timeout ngắn giúp giải phóng tài nguyên nhanh và báo lỗi sớm cho người dùng. Đổi lại, đặt quá ngắn khiến yêu cầu chậm hợp lệ bị cắt oan và kích hoạt [thử lại kèm backoff](concept:system-design-retry-backoff-jitter) tăng tải máy chủ. Amazon thường chọn timeout theo phân vị độ trễ p99.9 để tỷ lệ cắt nhầm dưới 0.1%.

## Nguyên lý gốc
Mọi tài nguyên dùng chung như kết nối mạng, luồng và pin đều hữu hạn. Tác vụ phụ thuộc bên ngoài phải có hạn chót rõ ràng và đường rút lui khi không còn cần kết quả.

## Key insight
> `readTimeout` mặc định 10 giây của OkHttp không chặn được cuộc gọi treo nhiều phút nếu thiếu `callTimeout`.

## Ví von
Đặt `readTimeout` giống quy định "quá 10 phút không thấy bếp mang món ra thì về". Nhưng nếu bếp cứ 9 phút lại mang ra một miếng nhỏ, bạn vẫn kẹt cả buổi nếu thiếu hạn chót tổng `callTimeout`.

## Khuôn mẫu chuẩn
```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(10, TimeUnit.SECONDS)
    .callTimeout(25, TimeUnit.SECONDS)
    .build()

suspend fun loadProfile(api: UserApi): Profile = withTimeout(15_000) {
    api.getProfile()
}
```

## Bẫy & ranh giới
Bẫy lớn nhất là bọc `try-catch(e: Exception)` quanh lời gọi mạng rồi nuốt luôn `CancellationException`. Làm vậy phá cơ chế huỷ của coroutine, khiến yêu cầu cũ vẫn chạy ngầm dù màn hình đã đóng. Ngoài ra, đừng đặt `callTimeout` quá ngắn khi tải file lớn trên mạng 3G chậm. Triệu chứng là lỗi `SocketTimeoutException` liên tục ở vùng sóng yếu hoặc cạn nhóm kết nối (*connection pool*).

## Câu hỏi thực chiến
**Hỏi:** Đã có `readTimeout` 10 giây rồi thì cần gì `callTimeout` nữa?
Có, vì `readTimeout` chỉ đo khoảng lặng giữa hai lần nhận dữ liệu. Nếu mạng nhỏ giọt từng gói nhỏ mỗi vài giây, `callTimeout` mới là thứ chặn tổng thời gian cuộc gọi.

**Hỏi:** Người dùng bấm tìm kiếm liên tục từng chữ cái, nên xử lý yêu cầu cũ thế nào?
Huỷ ngay yêu cầu cũ trước khi gửi yêu cầu mới bằng `collectLatest` hoặc gọi `cancel()` trên `Job` cũ. Nếu không huỷ, kết quả từ khoá cũ có thể về sau và ghi đè kết quả mới.

**Hỏi:** Bắt `Exception` trong `ViewModel` để hiện lỗi thì có làm hỏng việc huỷ coroutine không?
Có, vì `CancellationException` kế thừa `Exception`. Nếu bắt chung, bạn phải kiểm tra `if (e is CancellationException) throw e` để ném lại cho coroutine dừng hẳn.

**Hỏi:** Timeout ở phía app có đồng nghĩa máy chủ chưa xử lý yêu cầu không?
Không. Yêu cầu có thể đã tới máy chủ và chạy xong, chỉ là phản hồi rớt trên đường về. Với thao tác ghi như thanh toán, bạn cần gắn [idempotency key](concept:system-design-idempotency-key) trước khi gửi lại.

## Ý bắt buộc khi giải thích lại
- [ ] Phân biệt được `connectTimeout`, `readTimeout`, `writeTimeout` và lý do vẫn cần `callTimeout`.
- [ ] Giải thích được cách `viewModelScope` huỷ coroutine kéo theo đóng socket mạng khi rời màn hình.
- [ ] Nêu được bẫy nuốt `CancellationException` và lý do timeout ở client không bảo đảm máy chủ chưa chạy.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
