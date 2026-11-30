---
id: system-design-api-versioning-compat
title: Giữ API chạy với bản app cũ
domain: system design
tags: [system-design, api-versioning, backward-compatibility, json]
collections: [system-design]
related: [system-design-feature-flags-kill-switch, system-design-http-caching]
created: 2026-11-30
sources:
  - Tolerant Reader — Martin Fowler | https://martinfowler.com/bliki/TolerantReader.html
  - API Versioning — Stripe Documentation | https://docs.stripe.com/api/versioning
diagrams: [[Cơ chế|api-versioning-compat.png|Máy chủ áp dụng mở rộng rồi thu hẹp: thêm trường mới song song trường cũ để app 1.0 và app 2.0 cùng chạy mượt], [Bẫy & ranh giới|api-versioning-compat-traps.png|So sánh bộ đọc JSON chặt gây SerializationException với Tolerant Reader dùng ignoreUnknownKeys và nhánh UNKNOWN]]
---

## Bản 30 giây
Khác với web chỉ cần tải lại trang, người dùng mobile thường giữ bản app cũ hàng tháng trời. Nếu máy chủ đột ngột đổi tên trường JSON hay đổi kiểu dữ liệu, bản app cũ sẽ văng lỗi ngay. Máy chủ chỉ nên thay đổi theo kiểu cộng thêm, còn app phải biết bỏ qua các trường lạ.

## Cần biết trước

## Vấn đề buộc nó ra đời
Trong các hệ thống phân tán sớm, nhiều đội ngũ sinh lớp dữ liệu tự động từ lược đồ cứng (*strict schema*). Trong bài *Tolerant Reader*, Martin Fowler chỉ ra rằng máy chủ vừa thêm trường mới, bộ đọc quá chặt đã báo lỗi và sập app.

Trên mobile, nỗi đau này nặng hơn nhiều vì bạn không thể ép hàng triệu máy cập nhật cùng lúc qua cửa hàng ứng dụng. Stripe giải quyết bằng cách tách thay đổi cộng thêm khỏi bản phát hành lớn định kỳ. Client có thể chọn phiên bản qua tiêu đề `Stripe-Version`.

## Nó thực sự là cái gì
Tương thích ngược (*backward compatibility*) KHÔNG phải là giữ nguyên API không bao giờ sửa. Thực chất, nó là hợp đồng hai chiều: máy chủ thêm trường mới song song trường cũ (*expand and contract*). Phía app dùng mẫu *Tolerant Reader* (bộ đọc khoan dung): chỉ lấy trường cần thiết và bỏ qua phần dư.

Khi không thể gộp chung, hệ thống tách phiên bản qua đường dẫn (`/v2/orders`) hoặc tiêu đề HTTP cho bản app cũ.

## Cơ chế
Giả sử bạn muốn đổi trường `price` (số nguyên) thành `amount` (đối tượng gồm số tiền và đơn vị). Ở pha mở rộng (*expand*), máy chủ trả về cả `price` lẫn `amount` trong cùng một JSON. Bản app 1.0 vẫn đọc `price` và lờ đi `amount`, còn bản app 2.0 đọc `amount`.

Khi app 1.0 gần hết người dùng hoặc đã ép cập nhật qua [feature flag](concept:system-design-feature-flags-kill-switch), máy chủ sang pha thu hẹp (*contract*) để xoá `price`.

## Đánh đổi
Cộng thêm trường giúp bạn phát hành tính năng backend bất cứ lúc nào mà không làm gãy app đang chạy. Đổi lại, gói tin JSON lớn hơn trong giai đoạn chuyển tiếp và máy chủ phải gánh thêm code ánh xạ dữ liệu cũ.

Nếu tách phiên bản `/v1`, `/v2` quá sớm cho mọi thay đổi nhỏ, đội ngũ sẽ kẹt trong việc bảo trì nhiều nhánh API.

## Nguyên lý gốc
Nguyên lý bền vững (*Postel's Law*): nghiêm ngặt với thứ bạn gửi đi, nhưng khoan dung với thứ bạn nhận vào.

## Key insight
> Trên mobile, máy chủ không chỉ phục vụ bản app mới nhất mà luôn phục vụ đồng thời nhiều thế hệ app cũ.

## Ví von
Đổi API giống như sửa ổ cắm điện trong khách sạn có khách quốc tế. Bạn lắp thêm ổ cắm mới bên cạnh ổ cũ tới khi hết khách dùng phích đời cũ, chứ không tháo phăng ổ cũ ngay.

## Khuôn mẫu chuẩn
```kotlin
val networkJson = Json {
    ignoreUnknownKeys = true
    coerceInputValues = true
}

@Serializable
data class OrderDto(
    val id: String,
    val status: String = "UNKNOWN",
    val price: Long = 0L
)
```

## Bẫy & ranh giới
Bộ đọc JSON quá chặt khiến chỉ một trường mới hay một `enum` mới từ máy chủ cũng đủ làm văng `SerializationException` trên máy cũ. Không bao giờ xoá trường, đổi kiểu dữ liệu, hay biến trường tuỳ chọn thành bắt buộc trên API đang có bản app cũ gọi. Triệu chứng khi vi phạm là crash tăng vọt trên Crashlytics ngay sau khi backend deploy, dù đội mobile không hề phát hành bản mới.

## Câu hỏi thực chiến
**Hỏi:** Backend muốn thêm một giá trị mới vào enum trạng thái đơn hàng, app cũ có bị sập không?
Có, nếu app cũ giải mã thẳng vào `enum class` mà không có giá trị dự phòng (*fallback*). Hãy luôn khai báo nhánh `UNKNOWN` mặc định khi gặp chuỗi lạ từ máy chủ.

**Hỏi:** Khi nào thì nên tạo hẳn API `/v2` thay vì thêm trường vào `/v1`?
Chỉ khi bạn đổi hẳn mô hình nghiệp vụ mà không thể giữ song song trên cùng một JSON. Với việc thêm hay đổi tên trường đơn lẻ, cứ dùng kiểu mở rộng rồi thu hẹp.

**Hỏi:** Làm sao để cuối cùng cũng xoá được API cũ mà không bị kẹt mãi?
Theo dõi tỷ lệ gọi API theo phiên bản app trên máy chủ. Khi bản cũ còn quá ít người dùng, bật ép cập nhật (*force update*) kèm thông báo rõ ràng trước khi tắt luồng cũ.

**Hỏi:** Bật `ignoreUnknownKeys = true` có che giấu lỗi gõ sai tên trường lúc phát triển không?
Có thể, vì app sẽ im lặng dùng giá trị mặc định nếu backend gõ sai tên trường. Bạn vẫn cần viết test hợp đồng (*contract test*) để kiểm tra khớp tên trường giữa hai bên.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao mobile khó cập nhật đồng loạt và cần giữ tương thích ngược.
- [ ] Mô tả được hai pha mở rộng (*expand*) và thu hẹp (*contract*) khi đổi cấu trúc dữ liệu.
- [ ] Nêu được nguyên tắc *Tolerant Reader* và cách xử lý giá trị `enum` lạ trên app cũ.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
