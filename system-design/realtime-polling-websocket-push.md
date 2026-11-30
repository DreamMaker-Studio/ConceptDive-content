---
id: system-design-realtime-polling-websocket-push
title: Polling, WebSocket và push
domain: system design
tags: [system-design, realtime, polling, websocket, push]
collections: [system-design]
related: [android-tcp-stream-framing, android-crashlytics-and-fcm, system-design-pagination, system-design-mobile-observability]
created: 2026-11-30
sources:
  - RFC 6455 The WebSocket Protocol | https://www.rfc-editor.org/rfc/rfc6455
  - FCM Architectural Overview — Firebase | https://firebase.google.com/docs/cloud-messaging/fcm-architecture
  - The WebSocket API — MDN | https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API
diagrams: [[Cơ chế|realtime-channel-selection.png|So sánh cách hoạt động của polling, WebSocket khi mở app và push qua kết nối chung khi app ngủ nền], [Đánh đổi|realtime-foreground-background-switch.png|Vòng đời chuyển kênh từ WebSocket khi mở app sang FCM khi xuống nền và gọi API lấy bù khi mở lại]]
---

## Bản 30 giây
Khi có tin mới, app không thể bắt người dùng kéo làm mới mãi. Có ba cách nhận dữ liệu: hỏi lặp (polling), mở ống hai chiều (WebSocket), hoặc đánh thức nền (push). Chọn cách nào tuỳ vào độ trễ, pin và việc app có đang mở hay không.

## Cần biết trước
- android-tcp-stream-framing
- android-crashlytics-and-fcm

## Vấn đề buộc nó ra đời
Trước khi có WebSocket, HTTP chỉ cho phép máy khách hỏi trước rồi máy chủ mới trả lời. Các ứng dụng cần cập nhật tức thì phải hỏi lặp liên tục hoặc giữ yêu cầu mở lâu (long polling). Cách này lặp tiêu đề HTTP nặng nề và làm nghẽn máy chủ khi nhiều máy cùng hỏi.

Tháng 12 năm 2011, Ian Fette và Alexey Melnikov xuất bản chuẩn RFC 6455 định nghĩa WebSocket. Nó nâng cấp một kết nối TCP thành kênh hai chiều để hai bên tự đẩy tin bất kỳ lúc nào.

Trên điện thoại, nếu 50 app cùng giữ 50 ống WebSocket chạy nền, chip mạng sẽ thức mãi và cạn pin. Vì vậy, Android dùng Google Play Services giữ một kết nối nền chung cho mọi app qua Firebase Cloud Messaging (FCM).

## Nó thực sự là cái gì
Ba cơ chế này không phải ba đời công nghệ thay thế nhau. Chúng là ba điểm đánh đổi trên trục độ trễ và năng lượng. Polling dùng HTTP từng nhịp, WebSocket giữ ống TCP riêng khi app mở, còn push mượn ống chung khi app ngủ.

## Cơ chế
Với polling, app đặt hẹn giờ gọi API định kỳ rồi đóng yêu cầu. Với WebSocket, app gửi tiêu đề `Upgrade: websocket`, máy chủ đáp mã `101 Switching Protocols` để trao đổi khung tin hai chiều. Với push, máy chủ gửi tin tới FCM để Google Play Services nhận qua ống chung và đánh thức app. Nhờ vậy, app ngủ nền vẫn nhận được tín hiệu tải dữ liệu mới.

## Đánh đổi
Polling đơn giản và dùng được [cache HTTP](concept:system-design-http-caching), nhưng trễ và tốn lưu lượng nếu hỏi quá dày. WebSocket cho độ trễ thấp khi chat, nhưng bạn phải tự viết code nối lại và giữ nhịp sống (heartbeat). Push tiết kiệm pin nhất khi chạy nền, nhưng không giữ thứ tự và có thể bị hoãn khi máy vào Doze Mode.

## Nguyên lý gốc
Ghép kênh dùng chung (multiplexing) ở tầng hệ điều hành: dồn nhiều tiến trình vào một kết nối duy nhất để tiết kiệm tài nguyên.

## Key insight
> Giữ WebSocket chạy nền 24/7 không làm app nhanh hơn, mà chỉ làm hệ điều hành giết tiến trình và đốt pin vô ích.

## Ví von
Polling giống việc cứ năm phút bạn ra cổng xem có thư không. WebSocket giống mở sẵn cuộc gọi điện thoại để nói liên tục. Push giống việc bạn đi ngủ, có thư thì bảo vệ chung cư bấm chuông gọi dậy.

## Khuôn mẫu chuẩn
```kotlin
fun connectSocket(client: OkHttpClient, url: String, onMessage: (String) -> Unit): WebSocket {
    val request = Request.Builder().url(url).build()
    return client.newWebSocket(request, object : WebSocketListener() {
        override fun onMessage(webSocket: WebSocket, text: String) {
            onMessage(text)
        }
        override fun onFailure(webSocket: WebSocket, t: Throwable, response: Response?) {
            webSocket.cancel()
        }
    })
}
```

## Bẫy & ranh giới
Trả giá lớn nhất của WebSocket và polling dày là pin vì chip mạng liên tục chuyển sang trạng thái hoạt động. Không dùng WebSocket cho dữ liệu đổi chậm như trạng thái đơn hàng, và không giữ nó mở khi app xuống nền. Triệu chứng khi sai là máy nóng, app đứng đầu báo cáo pin, hoặc kết nối chết im lìm sau khi đổi Wi-Fi sang 4G.

## Câu hỏi thực chiến
**Hỏi:** Làm màn hình chat thì nên dùng WebSocket hay FCM push?
Dùng cả hai tuỳ trạng thái app. Khi đang mở màn hình chat, dùng WebSocket để tin hiện tức thì; khi xuống nền, đóng nó và dùng FCM.

**Hỏi:** Màn hình theo dõi đơn hàng cập nhật mỗi 30 giây thì có cần WebSocket không?
Không cần. Độ trễ 30 giây chịu được bằng polling kèm [timeout](concept:system-design-timeout-and-cancellation), vừa ít lỗi nối lại vừa nhẹ máy chủ.

**Hỏi:** Vì sao đi vào thang máy xong ra ngoài, WebSocket không nhận được tin nữa?
Vì kết nối TCP đã đứt âm thầm nhưng app chưa biết nếu thiếu gói kiểm tra nhịp sống (ping/pong). Bạn cần tự phát hiện đứt, nối lại có độ trễ giãn dần và gọi API lấy bù tin sót.

**Hỏi:** Có nên gửi toàn bộ nội dung tin nhắn lớn thẳng qua FCM push không?
Không nên. Push có giới hạn dung lượng nhỏ và dễ sai thứ tự, nên chỉ dùng làm tín hiệu báo app tự gọi API đồng bộ.

## Ý bắt buộc khi giải thích lại
- [ ] Phân biệt được ba cơ chế polling, WebSocket và push theo độ trễ, pin và trạng thái app.
- [ ] Giải thích được vì sao FCM tiết kiệm pin hơn việc mỗi app tự mở một WebSocket chạy nền.
- [ ] Nêu được quy tắc phối hợp: WebSocket khi đang mở màn hình cần tức thì, đóng khi xuống nền và dùng push thay thế.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
