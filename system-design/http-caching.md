---
id: system-design-http-caching
title: Cache HTTP và ETag
domain: system design
tags: [system-design, networking, http, caching, etag]
collections: [system-design]
related: [system-design-timeout-and-cancellation, android-retrofit-and-okhttp, architecture-offline-first-repository]
created: 2026-11-30
sources:
  - RFC 9111: HTTP Caching — IETF (Fielding, Nottingham, Reschke, 2022) | https://www.rfc-editor.org/rfc/rfc9111
  - HTTP caching — MDN Web Docs | https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
diagrams: [[Cơ chế|http-caching-etag-flow.png|Client gửi If-None-Match kèm ETag cũ, máy chủ trả 304 không có thân gói tin nếu dữ liệu chưa đổi], [Bẫy & ranh giới|http-caching-traps.png|Phân biệt sai cấu hình cache hoặc cache dữ liệu nhạy cảm với việc dùng Cache cho GET tĩnh và Room cho sửa offline]]
---

## Bản 30 giây
Nếu mỗi lần mở màn hình, app lại tải lại toàn bộ dữ liệu chưa hề đổi, người dùng sẽ tốn 4G và chờ lâu. Cache HTTP lưu tạm phản hồi trên máy kèm một mã dấu vân tay gọi là `ETag`. Lần sau, app chỉ hỏi máy chủ mã này đã đổi chưa để nhận tín hiệu nhẹ thay vì tải lại cả gói lớn.

## Cần biết trước
- android-retrofit-and-okhttp

## Vấn đề buộc nó ra đời
Từ những năm đầu của web, hàng triệu trình duyệt tải lại cùng một trang tĩnh giống hệt nhau gây nghẽn băng thông. Chuẩn HTTP đã chuẩn hoá cơ chế lưu đệm qua nhiều phiên bản. Bản mới nhất là **RFC 9111** do Roy Fielding, Mark Nottingham và Julian Reschke xuất bản tháng 6/2022.

Trên di động, mạng có độ trễ cao và giới hạn dung lượng. Thiếu cache HTTP, mỗi lần mở lại tab cũ là app tải hàng megabyte JSON trùng lặp, làm chậm màn hình và hao pin.

## Nó thực sự là cái gì
Cache HTTP không chỉ là lưu file tạm trên ổ cứng rồi đoán khi nào nên xoá. Thực chất, nó là giao thức thoả thuận giữa máy chủ và máy khách qua các header như `Cache-Control`, `ETag` và `If-None-Match`. Máy chủ quyết định thời gian giữ bản lưu và cấp mã phiên bản để máy khách kiểm tra lại.

## Cơ chế
Lần gọi đầu, máy chủ trả `200 OK` kèm dữ liệu, `Cache-Control: max-age=60` (tươi 60 giây) và `ETag: "v1"`. Trong 60 giây đó, OkHttp lấy thẳng bản trên đĩa mà không gọi mạng. Hết 60 giây, bản lưu bị cũ (*stale*), OkHttp gửi kèm header `If-None-Match: "v1"`. Nếu dữ liệu chưa đổi, máy chủ trả `304 Not Modified` không có thân gói tin (*body*); nếu đổi, máy chủ trả `200 OK` mới.

## Đánh đổi
Bạn giảm mạnh băng thông, mở màn hình nhanh hơn và giảm tải máy chủ. Đổi lại, người dùng có thể thấy dữ liệu hơi cũ trong lúc chờ `max-age` hoặc `stale-while-revalidate`. Nếu cấu hình sai cache cho dữ liệu nhạy cảm như số dư tài khoản, người dùng sẽ thấy thông tin lỗi thời.

## Nguyên lý gốc
Tránh truyền lại những gì không đổi. Chỉ gửi một mã đại diện nhỏ để kiểm tra thay đổi thay vì vận chuyển lại toàn bộ dữ liệu gốc.

## Key insight
> Mã `304 Not Modified` vẫn tốn một vòng hỏi mạng, nhưng cắt sạch phần thân dữ liệu vốn chiếm phần lớn băng thông.

## Ví von
Giống bạn hỏi quán quen "hôm nay thực đơn bản số 5 có đổi món nào không?". Nếu chủ quán bảo "vẫn y nguyên", bạn dùng luôn tờ thực đơn cũ thay vì bắt họ in quyển mới.

## Khuôn mẫu chuẩn
```kotlin
val cacheSize = 10L * 1024 * 1024 // 10 MB
val httpCache = Cache(File(context.cacheDir, "http_cache"), cacheSize)

val client = OkHttpClient.Builder()
    .cache(httpCache)
    .build()
```

## Bẫy & ranh giới
OkHttp mặc định **không bật cache** nếu bạn không gắn đối tượng `Cache` vào `OkHttpClient.Builder`. Cache HTTP chỉ chạy mặc định với `GET` và cần máy chủ trả đúng header `Cache-Control` hoặc `ETag`. Đừng dùng cache HTTP thay Room khi cần tìm kiếm hoặc sửa dữ liệu offline. Triệu chứng sai cấu hình là app vẫn tải `200 OK` mỗi lần gọi, hoặc dữ liệu cá nhân bị kẹt bản cũ.

## Câu hỏi thực chiến
**Hỏi:** Chỉ gắn `Cache` vào `OkHttpClient` là app tự có cache đúng không?
Tuỳ vào máy chủ. OkHttp chỉ tuân theo header `Cache-Control` và `ETag` máy chủ trả về; nếu máy chủ gửi `no-store`, OkHttp sẽ không lưu.

**Hỏi:** `max-age=60` khác gì với `ETag`?
Trong 60 giây của `max-age`, app dùng luôn bản trên máy mà không gọi mạng. Hết 60 giây đó, app mới mang `ETag` lên hỏi máy chủ để nhận `304` hoặc `200`.

**Hỏi:** Header `stale-while-revalidate` giúp gì cho trải nghiệm trên mobile?
Nó cho phép dùng ngay bản cũ để màn hình không trắng, trong lúc tải bản mới ở nền. Đừng mặc định thư viện mạng hỗ trợ sẵn; trên Android, chắc nhất là hiện bản cũ từ Room rồi làm mới ngầm.

**Hỏi:** Đã có Room Database (Offline-First) rồi thì có cần Cache HTTP nữa không?
Tuỳ loại dữ liệu. Với ảnh, cấu hình tĩnh hoặc màn hình chỉ đọc, Cache HTTP giúp tiết kiệm băng thông mà không cần viết bảng Room. Kết hợp thêm [timeout](concept:system-design-timeout-and-cancellation) sẽ rất gọn.

## Ý bắt buộc khi giải thích lại
- [ ] Phân biệt được giai đoạn dữ liệu còn tươi (`max-age`, không gọi mạng) và giai đoạn kiểm tra lại (`If-None-Match` + `ETag` -> `304 Not Modified`).
- [ ] Giải thích được ý nghĩa của `stale-while-revalidate` trong việc hiện nhanh bản cũ và cập nhật ngầm.
- [ ] Nêu được điều kiện để OkHttp cache hoạt động (gắn `Cache`, dùng `GET`, máy chủ trả đúng header).
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
