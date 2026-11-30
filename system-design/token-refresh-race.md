---
id: system-design-token-refresh-race
title: Làm mới token khi nhiều request cùng bị 401
domain: system design
tags: [system-design, auth, token-refresh, concurrency, okhttp]
collections: [system-design]
related: [android-retrofit-and-okhttp, kotlin-coroutines, system-design-retry-backoff-jitter, system-design-rate-limiting]
created: 2026-11-30
sources:
  - RFC 6749 The OAuth 2.0 Authorization Framework | https://www.rfc-editor.org/rfc/rfc6749
  - RFC 9700 OAuth 2.0 Security Best Current Practice | https://www.rfc-editor.org/rfc/rfc9700
  - Interceptors & Authenticator — OkHttp | https://lysine.dev/okhttp/features/interceptors/
diagrams: [[Vấn đề buộc nó ra đời|token-refresh-rotation-bug.png|Hai luồng cùng gửi một thẻ làm mới R1 khiến máy chủ phát hiện dùng lại và đăng xuất oan], [Cơ chế|token-refresh-single-flight.png|Nhiều request cùng nhận mã 401 xếp hàng qua khoá duy nhất để chỉ một request đi xin token mới]]
---

## Bản 30 giây
Khi mở màn hình chính, app thường gọi nhiều API cùng lúc. Nếu thẻ truy cập (access token) hết hạn, cả loạt yêu cầu cùng nhận lỗi 401. Nếu mỗi yêu cầu tự đi xin thẻ mới, máy chủ sẽ tưởng thẻ bị đánh cắp và đăng xuất người dùng oan.

## Cần biết trước
- android-retrofit-and-okhttp
- kotlin-coroutines

## Vấn đề buộc nó ra đời
Tháng 10 năm 2012, Dick Hardt xuất bản chuẩn RFC 6749 định nghĩa OAuth 2.0. Để giảm rủi ro lộ phiên, máy chủ cấp thẻ truy cập ngắn hạn và thẻ làm mới (refresh token) dài hạn.

Nếu kẻ xấu đánh cắp thẻ làm mới tĩnh, chúng có thể sinh thẻ truy cập vô hạn. Vì vậy, RFC 9700 (tháng 1 năm 2025) khuyên xoay vòng thẻ làm mới (refresh token rotation): mỗi thẻ chỉ dùng một lần rồi huỷ.

Nếu hai luồng cùng gửi một thẻ làm mới cũ, yêu cầu thứ hai sẽ gửi trúng thẻ đã bị huỷ. Máy chủ coi đó là dấu hiệu bị đánh cắp, lập tức thu hồi cả phiên và đăng xuất người dùng oan.

## Nó thực sự là cái gì
Làm mới token an toàn không phải là thêm vòng lặp thử lại khi thấy mã 401. Nó là bài toán đồng bộ hoá một luồng duy nhất (single-flight) kèm kiểm tra lại sau khi lấy khoá (double-checked locking). Chỉ một yêu cầu được gọi API đổi thẻ; các yêu cầu khác chờ và dùng lại thẻ mới.

## Cơ chế
Khi OkHttp nhận mã 401, nó gọi giao diện `Authenticator`. Bên trong, bạn đặt khoá `synchronized` hoặc `Mutex` bọc quanh bước đổi thẻ. Yêu cầu đầu vào khoá, thấy thẻ cũ khớp kho hiện tại nên gọi API đổi thẻ rồi lưu lại. Các yêu cầu sau vào khoá, thấy kho đã có thẻ mới nên bỏ qua bước gọi mạng và gửi lại ngay.

## Đánh đổi
Cách này xoá sổ cảnh đăng xuất oan khi gọi nhiều API song song và giảm tải máy chủ xác thực. Đổi lại, các yêu cầu bị 401 phải đứng chờ nhau tại khoá trong lúc gọi API đổi thẻ. Nếu quên giới hạn số lần thử lại, tài khoản bị khoá vĩnh viễn sẽ tạo vòng lặp 401 vô tận.

## Nguyên lý gốc
Gom tác vụ trùng (single-flight): khi nhiều luồng cùng cần một kết quả đắt đỏ, chỉ chạy một lần rồi chia sẻ lại.

## Key insight
> Chỉ đặt khoá `Mutex` quanh hàm đổi thẻ vẫn gây đăng xuất oan nếu yêu cầu đứng chờ không kiểm tra thẻ đã đổi chưa.

## Ví von
Mười người cùng thấy bóng đèn cháy. Nếu không bàn nhau, cả mười người đều chạy đi mua bóng mới. Khi chỉ một người đi mua và chín người đợi, người kia thay xong thì tất cả dùng chung đèn sáng.

## Khuôn mẫu chuẩn
```kotlin
class TokenAuthenticator(private val store: TokenStore) : Authenticator {
    override fun authenticate(route: Route?, response: Response): Request? {
        if (response.priorResponse != null) return null
        val failed = response.request.header("Authorization")
        val newToken = synchronized(this) {
            val current = store.accessToken()
            if (failed != "Bearer $current") current else store.refreshSync() ?: return null
        }
        return response.request.newBuilder()
            .header("Authorization", "Bearer $newToken").build()
    }
}
```

## Bẫy & ranh giới
Trả giá nếu quên kiểm tra `priorResponse` là vòng lặp 401 liên tục làm cạn pin và dính [giới hạn 429](concept:system-design-rate-limiting). Không gắn `Authenticator` cho chính API làm mới, nếu không lỗi 401 sẽ tự gọi lại chính nó gây deadlock (khoá chết). Triệu chứng khi sai là người dùng bị đăng xuất ngẫu nhiên mỗi khi mở lại app từ nền.

## Câu hỏi thực chiến
**Hỏi:** Tại sao trong `synchronized` phải so sánh `failed` với `current` thay vì gọi `refreshSync()` luôn?
Vì yêu cầu đầu đã đổi xong thẻ mới rồi mới nhả khoá. Nếu yêu cầu sau không so sánh lại, nó sẽ đổi thêm lần nữa vô ích hoặc làm hỏng chuỗi xoay vòng.

**Hỏi:** Nếu API làm mới token bị mất mạng đúng lúc đang giữ khoá thì sao?
Các yêu cầu đang chờ sẽ thất bại theo lỗi mạng, nhưng tuyệt đối không được xoá phiên đăng nhập. Chỉ đẩy về màn hình đăng nhập khi máy chủ trả lỗi xác thực rõ ràng, không phải lỗi [timeout](concept:system-design-timeout-and-cancellation).

**Hỏi:** Có nên dùng chung một `OkHttpClient` cho cả API thường và API làm mới token không?
Không nên. Nếu dùng chung `OkHttpClient` có `TokenAuthenticator`, lỗi 401 của chính API làm mới sẽ chui lại vào cùng khối khoá và treo luồng.

**Hỏi:** Làm sao tránh hẳn việc người dùng gặp 401 lúc đang dùng app?
Bạn có thể chủ động làm mới trước khi thẻ hết hạn khoảng 1 đến 2 phút. Tuy vậy, vẫn phải có `Authenticator` để đón trường hợp máy chủ thu hồi thẻ sớm hoặc đồng hồ lệch.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao nhiều request cùng bị 401 trên hệ thống xoay vòng refresh token lại làm người dùng bị đăng xuất oan.
- [ ] Trình bày được cơ chế khoá kèm kiểm tra lại thẻ hiện tại (double-checked locking) trong `Authenticator`.
- [ ] Nêu được ranh giới quan trọng: tách client cho API làm mới, chặn vòng lặp bằng `priorResponse` và không đăng xuất khi gặp lỗi mạng.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
