---
id: system-design-retry-backoff-jitter
title: Thử lại, backoff và jitter
domain: system design
tags: [system-design, networking, retry, backoff, jitter]
collections: [system-design]
related: [system-design-timeout-and-cancellation, system-design-idempotency-key, system-design-rate-limiting]
created: 2026-11-30
sources:
  - Exponential Backoff And Jitter — AWS Architecture Blog (Marc Brooker, 2015) | https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/
  - Timeouts, retries, and backoff with jitter — Amazon Builders' Library | https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
  - Handling Overload — Google SRE Book | https://sre.google/sre-book/handling-overload/
diagrams: [[Cơ chế|retry-backoff-jitter-waves.png|Không có jitter các máy đánh hội đồng máy chủ theo từng đợt, còn Full Jitter rải đều yêu cầu theo thời gian], [Bẫy & ranh giới|retry-backoff-jitter-traps.png|Phân biệt lỗi cấm thử lại như 400/401/404 và lệnh ghi thiếu idempotency key với luồng thử lại đúng]]
---

## Bản 30 giây
Khi mạng chập chờn, app thường tự gửi lại yêu cầu để người dùng không thấy lỗi. Nhưng nếu hàng nghìn máy cùng gửi lại ngay lập tức, máy chủ đang yếu sẽ sập hẳn. Giải pháp là giãn chờ tăng dần (*exponential backoff*) và cộng thêm độ trễ ngẫu nhiên (*jitter*) để rải đều lưu lượng.

## Cần biết trước
- system-design-timeout-and-cancellation

## Vấn đề buộc nó ra đời
Năm 2015 trên AWS Architecture Blog, Marc Brooker phân tích lý do hệ thống phân tán sập dây chuyền khi gặp lỗi ngắn hạn. Khi dịch vụ chậm vài giây, hàng loạt máy khách cùng [timeout](concept:system-design-timeout-and-cancellation) rồi thử lại ngay, tạo ra bão yêu cầu (*retry storm*).

Sách Google SRE chương Handling Overload chỉ ra rằng từ chối yêu cầu vẫn tốn CPU máy chủ. Nếu dùng backoff đều (1s, 2s, 4s), các máy lỗi cùng lúc sẽ đồng loạt tỉnh dậy và đánh hội đồng máy chủ.

## Nó thực sự là cái gì
Thử lại không phải vòng lặp `for` gọi lại API cho tới khi thành công. Thực chất, nó là cơ chế điều tiết tải từ phía máy khách. Nó gồm ba lớp: giãn chờ theo cấp số nhân, trộn độ trễ ngẫu nhiên và giới hạn số lần thử (*retry budget*).

## Cơ chế
Khi gặp lỗi tạm thời (mất mạng, 503 hoặc [mã 429](concept:system-design-rate-limiting)), app tăng cửa sổ chờ gấp đôi và chặn trên ở `cap`. Thay vì chờ đúng mốc cố định, công thức **Full Jitter** của Marc Brooker chọn ngẫu nhiên một điểm từ 0 đến mức trần: `random(0, min(cap, base * 2^attempt))`. Cách này rải đều các lần thử lại khắp khoảng thời gian chờ, giúp máy chủ kịp hồi phục.

## Đánh đổi
Bạn tăng mạnh tỷ lệ thành công khi mạng rớt thoáng qua mà không đánh sập máy chủ. Đổi lại, người dùng phải chờ lâu hơn trước khi thấy kết quả hoặc báo lỗi. Nếu thử lại ở quá nhiều tầng (app và gateway đều thử lại), tổng lưu lượng nhân lên làm nghẽn hệ thống.

## Nguyên lý gốc
Trong hệ thống dùng chung, hành vi tự cứu ích kỷ của từng cá thể sẽ hủy diệt tài nguyên chung. Thêm tính ngẫu nhiên là cách đơn giản nhất để phá sự cộng hưởng đồng bộ.

## Key insight
> Giãn chờ theo cấp số nhân mà thiếu độ trễ ngẫu nhiên vẫn tạo từng đợt sóng đánh sập máy chủ đang hồi phục.

## Ví von
Giống cả rạp phim cùng chạy ra một cửa thoát hiểm hẹp bị kẹt. Nếu mọi người cùng đếm "một, hai, ba" rồi xô vào thì cửa kẹt mãi. Chỉ khi mỗi người chờ một khoảng ngẫu nhiên, dòng người mới thoát ra đều được.

## Khuôn mẫu chuẩn
```kotlin
suspend fun <T> retryWithFullJitter(
    maxAttempts: Int = 3, baseMs: Long = 500, capMs: Long = 8_000,
    block: suspend () -> T
): T {
    repeat(maxAttempts - 1) { attempt ->
        try { return block() } catch (e: IOException) {
            val ceiling = minOf(capMs, baseMs * (1L shl attempt))
            delay(Random.nextLong(0, ceiling + 1))
        }
    }
    return block()
}
```

## Bẫy & ranh giới
Đừng tự thử lại lỗi phía client như 400 (sai dữ liệu), [401](concept:system-design-token-refresh-race) hay 404 vì gửi mãi vẫn lỗi và tốn pin. Với lệnh ghi như tạo đơn hay trừ tiền, thử lại mà thiếu [idempotency key](concept:system-design-idempotency-key) sẽ tạo đơn trùng hoặc trừ tiền hai lần. Triệu chứng là CPU máy chủ vọt 100% không hạ được, hoặc người dùng bị tính phí hai lần khi mạng chập chờn.

## Câu hỏi thực chiến
**Hỏi:** Lỗi HTTP 400 hoặc 403 có nên cho vào vòng lặp thử lại không?
Không. Mã 4xx (trừ 408 và 429) báo yêu cầu sai ngay từ đầu, thử lại chỉ đốt pin và rác log. Bạn chỉ nên thử lại với lỗi mạng (`IOException`), 5xx và 429.

**Hỏi:** Tại sao Google SRE khuyên đặt giới hạn tối đa khoảng 3 lần thử cho mỗi yêu cầu?
Vì nếu yêu cầu đã hỏng 3 lần liên tiếp qua nhiều máy chủ, khả năng cao hệ thống đang quá tải thật. Thử tiếp chỉ kéo dài thời gian treo màn hình và đổ thêm dầu vào lửa.

**Hỏi:** Nếu máy chủ trả về mã 429 kèm header `Retry-After` thì dùng backoff hay nghe theo header?
Nghe theo `Retry-After`. Máy chủ biết rõ lúc nào hết bị giới hạn. App phải chờ ít nhất đúng số giây đó rồi mới cộng thêm chút jitter nhỏ.

**Hỏi:** App thử lại 3 lần, rồi tầng API Gateway ở giữa cũng thử lại 3 lần thì sao?
Một thao tác bấm nút sẽ biến thành 9 yêu cầu dội xuống dịch vụ lõi. Bạn chỉ nên đặt cơ chế thử lại ở một tầng rõ ràng để tránh nhân chồng tải.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao exponential backoff thuần tuý không có jitter vẫn gây bão yêu cầu đồng bộ.
- [ ] Nêu được công thức và tác dụng của Full Jitter theo bài viết năm 2015 của Marc Brooker.
- [ ] Phân biệt được lỗi nào được phép thử lại (lỗi mạng, 5xx, 429) và lỗi nào cấm thử lại (400, 403, 404).
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
