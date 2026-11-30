---
id: system-design-rate-limiting
title: Rate limit và mã 429
domain: system design
tags: [system-design, rate-limiting, http, 429, resilience]
collections: [system-design]
related: [system-design-retry-backoff-jitter, system-design-timeout-and-cancellation, system-design-idempotency-key]
created: 2026-11-30
sources:
  - RFC 6585 Additional HTTP Status Codes, Section 4 — IETF | https://www.rfc-editor.org/rfc/rfc6585
  - 429 Too Many Requests — MDN Web Docs | https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429
diagrams: [[Cơ chế|rate-limiting.png|Khi vượt hạn mức, máy chủ trả về mã 429 kèm Retry-After để ứng dụng lùi lại đúng thời gian yêu cầu], [Bẫy & ranh giới|rate-limiting-retry-storm.png|So sánh thử lại ngay khi gặp 429 làm tăng lưu lượng rác với đọc Retry-After để tạm dừng đúng thời gian chờ]]
---

## Bản 30 giây
Nếu hàng trăm nghìn điện thoại cùng gửi yêu cầu liên tục vì lỗi vòng lặp, máy chủ sẽ quá tải và sập. Máy chủ tự bảo vệ bằng cách đặt hạn mức số yêu cầu theo thời gian và trả về mã `429`. Ứng dụng mobile phải đọc header `Retry-After` để lùi lại đúng thời gian yêu cầu thay vì cứ thế gọi tiếp.

## Cần biết trước
- system-design-retry-backoff-jitter

## Vấn đề buộc nó ra đời
Trước năm 2012, khi chặn người dùng gọi quá nhiều, mỗi máy chủ lại trả một mã khác nhau như `403` hay `503`. Máy khách không phân biệt được mình bị cấm quyền truy cập, máy chủ đang bảo trì, hay chỉ đang gọi quá nhanh.

Tháng 4/2012, M. Nottingham và R. Fielding xuất bản chuẩn `RFC 6585` định nghĩa chính thức mã `429 Too Many Requests` (quá nhiều yêu cầu). Chuẩn này cho phép máy chủ báo rõ lý do từ chối kèm thời gian cần đợi qua header `Retry-After`.

Trên di động, lỗi gọi API trong vòng lặp vẽ màn hình dễ biến điện thoại thành cuộc tấn công làm sập máy chủ. Mã `429` là phanh khẩn cấp giúp máy chủ cắt bớt tải để sống sót.

## Nó thực sự là cái gì
`Rate limiting` (giới hạn tốc độ gọi) không phải là lỗi hỏng máy chủ để ứng dụng cố gắng thử lại ngay lập tức. Thực chất, nó là cơ chế kiểm soát lưu lượng theo hạn mức tính trên từng người dùng, địa chỉ IP hoặc khoá API. Khi chạm trần, máy chủ chủ động từ chối bằng mã `429` và buộc máy khách phải giảm nhịp gọi.

## Cơ chế
Mỗi khi yêu cầu tới, cổng API đếm số lượt gọi của người dùng đó trong một khung thời gian cố định. Nếu vượt ngưỡng, máy chủ trả ngay mã `429 Too Many Requests` và không xử lý nghiệp vụ bên dưới. Theo MDN và `RFC 6585`, phản hồi kèm header `Retry-After` bằng số giây chờ hoặc một mốc thời gian HTTP. Ứng dụng đọc giá trị này, tạm dừng gửi tới khi hết chờ, rồi kết hợp [backoff và jitter](concept:system-design-retry-backoff-jitter) để gọi lại.

## Đánh đổi
Máy chủ giữ được độ ổn định cho đa số người dùng và chống được lỗi vòng lặp từ các phiên bản app cũ. Đổi lại, người dùng hợp lệ đang thao tác nhanh có thể bị chặn tạm thời nếu hạn mức đặt quá chặt. Theo `RFC 6585`, phản hồi `429` không được lưu cache, nên mỗi lần gọi lại vẫn tốn kết nối tới cổng kiểm soát.

## Nguyên lý gốc
Chủ động từ chối bớt lưu lượng vượt ngưỡng ở cửa ngõ để bảo vệ phần lõi hệ thống khỏi sụp đổ dây chuyền.

## Key insight
> Gặp mã `429` không phải lúc thử lại nhanh hơn, mà là lệnh dừng bắt buộc để tuân theo thời gian chờ trong `Retry-After`.

## Ví von
Giống như đèn tín hiệu giới hạn số xe vào đường hầm lúc cao điểm. Càng cố bấm còi và chen lên thì cả đoạn đường càng tắc cứng, cách duy nhất để đi tiếp là chờ đèn xanh.

## Khuôn mẫu chuẩn
```kotlin
class RateLimitInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val response = chain.proceed(chain.request())
        if (response.code == 429) {
            val retrySec = response.header("Retry-After")?.toLongOrNull() ?: 5L
            response.close()
            Thread.sleep(retrySec.coerceAtMost(30L) * 1000L)
            return chain.proceed(chain.request())
        }
        return response
    }
}
```

## Bẫy & ranh giới
Bẫy nguy hiểm nhất là gom mã `429` chung với lỗi mạng tạm thời rồi thử lại ngay lập tức không nghỉ. Hành động đó làm tăng gấp đôi lưu lượng rác và khiến tài khoản người dùng bị khoá lâu hơn. Đừng dùng `Thread.sleep` chờ quá lâu trên luồng OkHttp; nếu `Retry-After` lớn như 3600 giây, hãy báo lên màn hình. Triệu chứng khi làm sai là màn hình quay vòng vô tận, pin tụt nhanh và nhật ký máy chủ ngập tràn mã `429`.

## Câu hỏi thực chiến
**Hỏi:** Gặp mã `429` thì ứng dụng có nên tự thử lại ngay lập tức không?
Không. Thử lại ngay chỉ khiến máy chủ tiếp tục từ chối và kéo dài thời gian bị chặn. Bạn phải đọc header `Retry-After` để đợi đúng số giây yêu cầu, hoặc thêm độ trễ ngẫu nhiên nếu không có header đó.

**Hỏi:** Nếu header `Retry-After` trả về giá trị 3600 giây (1 giờ), ứng dụng nên làm gì?
Không được treo yêu cầu mạng chờ suốt 1 giờ. Hãy dừng thử lại, lưu mốc thời gian bị chặn lại và hiện thông báo rõ cho người dùng biết họ cần thử lại sau.

**Hỏi:** Tại sao nhiều người dùng cùng một mạng Wi-Fi công ty đôi khi bị dính mã `429` dù mỗi người chỉ bấm vài lần?
Vì máy chủ đang đặt hạn mức theo địa chỉ IP thay vì theo tài khoản đăng nhập. Cả văn phòng dùng chung một IP ra ngoài nên tổng số yêu cầu gộp lại vượt trần.

**Hỏi:** Có nên lưu phản hồi `429` vào HTTP cache của ứng dụng để đỡ gọi lại máy chủ không?
Không. Chuẩn `RFC 6585` quy định rõ các bộ nhớ đệm không được phép lưu phản hồi `429`. Thay vào đó, ứng dụng nên tự ghi nhớ mốc thời gian `Retry-After` trong bộ nhớ để tạm chặn gửi yêu cầu mới.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được ý nghĩa của mã HTTP 429 Too Many Requests theo RFC 6585 và vai trò của header Retry-After.
- [ ] Trình bày được hai định dạng của Retry-After (số giây và mốc thời gian) cùng quy tắc không cache phản hồi 429.
- [ ] Chỉ ra được bẫy thử lại ngay khi gặp 429 và cách xử lý khi thời gian Retry-After quá dài trên mobile.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
