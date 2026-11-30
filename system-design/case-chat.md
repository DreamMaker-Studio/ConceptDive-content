---
id: system-design-case-chat
title: Thiết kế app chat
domain: system design
tags: [system-design, case-study, chat, websocket, offline-outbox]
collections: [system-design, interview-fundamental]
related: [system-design-realtime-polling-websocket-push, system-design-offline-outbox-queue, system-design-event-ordering-and-clocks, system-design-case-news-feed]
created: 2026-11-30
sources:
  - RFC 6455 — The WebSocket Protocol | https://datatracker.ietf.org/doc/html/rfc6455
  - Build an offline-first app — Android Developers | https://developer.android.com/topic/architecture/data-layer/offline-first
  - Firebase Cloud Messaging — Firebase Docs | https://firebase.google.com/docs/cloud-messaging
diagrams: [[Cơ chế|case-chat-arch.png|Kiến trúc app chat kết hợp WebSocket khi mở app, push khi chạy nền và bảng outbox cục bộ], [Cơ chế|case-chat-offline-send.png|Trình tự gửi tin nhắn lúc mất mạng, thử lại có mã chống trùng và nhận xác nhận từ máy chủ], [Đánh đổi|case-chat-state-machine.png|Máy trạng thái của một tin nhắn từ đang gửi, đã gửi, đã nhận tới đã xem hoặc lỗi]]
---

## Bản 30 giây
Đề bài yêu cầu thiết kế app nhắn tin có trạng thái đã gửi, đã nhận, đã xem và gửi được lúc offline. Ba thách thức lõi là giữ đúng thứ tự, không gửi trùng và tiết kiệm pin ở nền.

## Cần biết trước
- system-design-realtime-polling-websocket-push
- system-design-offline-outbox-queue
- system-design-event-ordering-and-clocks
- system-design-mobile-interview-framework

## Vấn đề buộc nó ra đời
Mạng di động thường đứt đột ngột khi vào thang máy hoặc chuyển Wi-Fi sang 4G. Nếu chờ máy chủ phản hồi mới hiện tin, nút gửi sẽ treo và người dùng bấm gửi lại.

Đồng hồ giữa hai điện thoại thường lệch nhau, nên xếp tin theo giờ máy khách sẽ đảo lộn mạch hội thoại. Ngoài ra, giữ kết nối liên tục ở nền sẽ bị Android và iOS cắt để tiết kiệm pin.

Vì vậy, app chat phải tách kênh nhận tin theo trạng thái app, lưu hàng đợi cục bộ và gắn mã máy khách.

## Nó thực sự là cái gì
App chat KHÔNG phải mở kết nối rồi đẩy chuỗi chữ qua lại. Nó là bộ đồng bộ nhật ký sự kiện: giữ thứ tự, chống trùng lặp và khớp trạng thái trên mạng không tin cậy.

## Cơ chế
Theo [khung trả lời mobile](concept:system-design-mobile-interview-framework), app tạo `clientMessageId` (UUID duy nhất), lưu vào Room ở trạng thái `PENDING` rồi đẩy vào [hàng đợi outbox](concept:system-design-offline-outbox-queue). Khi mở app, tầng mạng giữ [WebSocket](concept:system-design-realtime-polling-websocket-push) (RFC 6455) để gửi nhận tức thì; khi ở nền, máy chủ báo qua push (FCM). Máy chủ gắn số thứ tự tăng dần từng phòng để giải quyết [thứ tự sự kiện](concept:system-design-event-ordering-and-clocks). Khi nhận `ACK` kèm `serverId`, app cập nhật tin sang `SENT`.

## Đánh đổi
Dùng WebSocket khi mở app cho độ trễ dưới một giây, nhưng tốn pin và cần gửi nhịp tim (heartbeat) phát hiện đứt ngầm. Chuyển sang push khi ở nền giúp tiết kiệm pin, nhưng push dễ trễ hoặc rơi nên app phải kéo đồng bộ bù.

## Nguyên lý gốc
Giao hàng ít nhất một lần cộng chống trùng bằng mã định danh tạo cảm giác đúng một lần cho người dùng.

## Key insight
> Độ tin cậy của app chat không ở việc giữ WebSocket luôn sống, mà ở khả năng đồng bộ bù sạch sau mỗi lần đứt.

## Ví von
Gửi tin có `clientMessageId` giống gửi thư có mã vận đơn. Bưu tá đưa nhầm hai bản thì người nhận nhìn mã trùng sẽ bỏ bản thừa.

## Khuôn mẫu chuẩn
```kotlin
@Entity(tableName = "messages")
data class MessageEntity(
    @PrimaryKey val clientMessageId: String,
    val serverId: String?,
    val conversationId: String,
    val sequenceNumber: Long?,
    val body: String,
    val status: String
)
```

## Bẫy & ranh giới
Giữ WebSocket chạy nền liên tục làm hao pin nhanh và bị hệ điều hành ép dừng. Không dùng giờ điện thoại để xếp thứ tự tin, và không dùng `serverId` làm khoá chính duy nhất trong Room. Triệu chứng lỗi là tin bị nhân đôi khi có mạng lại, hoặc mạch chat nhảy lộn xộn.

## Câu hỏi thực chiến
**Hỏi:** Mất mạng đúng lúc vừa bấm gửi, máy chủ đã nhận nhưng app chưa nhận được ACK thì sao?
App gửi lại tin kèm đúng `clientMessageId` cũ khi có mạng. Máy chủ thấy mã đã tồn tại nên không lưu thêm, chỉ trả lại ACK cũ.

**Hỏi:** Hai máy của cùng một người dùng cùng đăng nhập thì đồng bộ thế nào?
Mọi tin gửi đi và trạng thái đã xem đều qua máy chủ rồi phát lại về các máy còn lại. Mỗi máy lưu `lastSequenceNumber` từng phòng để kéo tin thiếu khi mở lại.

**Hỏi:** Đang mở app nhưng mạng bị đứt ngầm, làm sao biết WebSocket đã chết?
Gửi ping/pong định kỳ theo RFC 6455; quá hạn không có phản hồi thì đóng và mở lại kèm backoff. Nối lại xong, app gọi API đồng bộ bù từ mốc tin cuối.

**Hỏi:** Người dùng gửi ảnh nặng trong khung chat thì có đẩy thẳng qua WebSocket không?
Không, vì ảnh nặng làm nghẽn kênh WebSocket dành cho gói chữ nhỏ. Tải ảnh qua HTTP riêng, nhận URL rồi gửi tin kèm [tải và cache ảnh](concept:system-design-image-loading-cache).

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vai trò của `clientMessageId` trong việc vừa hiện tin tức thì vừa chống trùng khi thử lại.
- [ ] Nêu được cách kết hợp WebSocket (khi mở app), Push (khi ở nền) và kéo đồng bộ bù theo mốc thứ tự.
- [ ] Chỉ ra được vì sao phải dùng số thứ tự từ máy chủ thay vì giờ máy khách.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
