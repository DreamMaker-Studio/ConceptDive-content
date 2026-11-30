---
id: system-design-case-stock-trading
title: Thiết kế app chứng khoán
domain: system design
tags: [system-design, case-study, stock-trading, realtime, idempotency]
collections: [system-design, interview-fundamental]
related: [system-design-realtime-polling-websocket-push, system-design-idempotency-key, system-design-optimistic-vs-pessimistic-locking, system-design-case-chat]
created: 2026-11-30
sources:
  - Orders at Alpaca — Alpaca Docs | https://docs.alpaca.markets/docs/orders-at-alpaca
  - Streaming Market Data — Alpaca Docs | https://docs.alpaca.markets/docs/streaming-market-data
  - Idempotent Requests — Stripe Docs | https://docs.stripe.com/api/idempotent_requests
diagrams: [[Cơ chế|case-stock-trading-arch.png|Kiến trúc app chứng khoán tách luồng giá thời gian thực có gom nhịp với luồng đặt lệnh chống trùng], [Cơ chế|case-stock-trading-order.png|Trình tự đặt lệnh mua có client_order_id và đối soát trạng thái khi mất mạng giữa chừng], [Bẫy & ranh giới|case-stock-trading-throttle.png|So sánh vẽ thẳng mọi tick giá lên UI gây nghẽn khung hình với gom nhịp vẽ 250ms]]
---

## Bản 30 giây
Đề bài yêu cầu thiết kế app xem bảng giá biến động từng giây và đặt lệnh mua bán an toàn. Ba thách thức lõi là vẽ giá mượt, không đặt trùng lệnh và tránh khớp nhầm giá cũ.

## Cần biết trước
- system-design-realtime-polling-websocket-push
- system-design-idempotency-key
- system-design-optimistic-vs-pessimistic-locking
- system-design-mobile-interview-framework

## Vấn đề buộc nó ra đời
Trong phiên sôi động, bảng giá một mã cổ phiếu đẩy về hàng chục nhịp mỗi giây. Nếu giao diện vẽ lại toàn bộ màn hình cho từng gói tin, luồng chính sẽ bỏ lỡ khung hình 16 ms.

Nguy hiểm hơn là lúc đặt lệnh: mất phản hồi mạng khiến người dùng bấm "Mua" lần nữa. Các nền tảng như Alpaca hay Stripe đều buộc gửi kèm mã định danh lệnh duy nhất để chống thực thi hai lần.

Ngoài ra, nhìn thấy giá cũ do đứt kết nối mà bấm lệnh thị trường dễ khớp ở mức giá lệch xa. App chứng khoán buộc phải tách bạch đường đọc giá với đường thực thi lệnh.

## Nó thực sự là cái gì
App chứng khoán KHÔNG phải màn hình đọc giá rồi gọi API mua bán đơn giản. Nó là hai đường song song: đường đọc tốc độ cao chấp nhận gộp nhịp, và đường ghi tài chính tuyệt đối không trùng.

## Cơ chế
Theo [khung trả lời mobile](concept:system-design-mobile-interview-framework), bảng giá dùng [WebSocket](concept:system-design-realtime-polling-websocket-push) nhận nhịp giá rồi gom nhịp (sample mỗi 250 ms) trong ViewModel trước khi vẽ. Luồng đặt lệnh đi qua HTTPS riêng, sinh sẵn `client_order_id` làm [idempotency key](concept:system-design-idempotency-key) và lưu DB cục bộ trước khi gửi. Để tránh khớp giá cũ, app gửi kèm giá giới hạn hoặc phiên bản báo giá theo [khoá lạc quan](concept:system-design-optimistic-vs-pessimistic-locking).

## Đánh đổi
Gom nhịp giá mỗi 250 ms giúp tiết kiệm pin và giữ 60 fps, nhưng bỏ qua các dao động siêu ngắn. Khoá nút đặt lệnh và chờ xác nhận chậm hơn Optimistic UI, nhưng bắt buộc vì tiền thật không thể hoàn tác.

## Nguyên lý gốc
Tách đường đọc và đường ghi theo mức chịu lỗi: hiển thị ưu tiên độ mượt, tiền bạc ưu tiên chính xác tuyệt đối.

## Key insight
> Trong app tài chính, không bao giờ dùng Optimistic UI cho lệnh mua bán; thà hiện "Đang xử lý" còn hơn báo khớp giả.

## Ví von
Bảng giá giống bảng điện tử sân bay chỉ cần hiện trạng thái mới nhất. Đặt lệnh giống ký séc ngân hàng phải có số seri duy nhất và xác nhận rõ ràng.

## Khuôn mẫu chuẩn
```kotlin
data class PlaceOrderRequest(
    val clientOrderId: String,
    val symbol: String,
    val side: String,
    val type: String,
    val quantity: String,
    val limitPrice: String?
)
```

## Bẫy & ranh giới
Gắn thẳng WebSocket vào giao diện mà không gom nhịp làm CPU chạy cao, nóng máy và rớt khung hình. Không tự thử lại lệnh mua bán thiếu `client_order_id`, và không cho đặt lệnh khi luồng giá đã đứt. Triệu chứng lỗi là mua gấp đôi cổ phiếu, hoặc khớp lệnh ở mức giá cũ khi bảng giá treo.

## Câu hỏi thực chiến
**Hỏi:** Bấm "Mua" xong thì mạng rớt trước khi nhận phản hồi, app nên làm gì?
Giữ lệnh ở trạng thái "Đang kiểm tra" thay vì báo lỗi ngay. Khi có mạng lại, tra cứu theo `client_order_id`, tuyệt đối không tạo mã mới để gửi lại.

**Hỏi:** Người dùng theo dõi 50 mã cổ phiếu cùng lúc, sao không để WebSocket đẩy tất cả?
Chỉ đăng ký (subscribe) những mã đang nằm trong khung nhìn màn hình. Khi cuộn đi giống [bảng tin](concept:system-design-case-news-feed), huỷ đăng ký mã khuất để giảm tải băng thông và CPU.

**Hỏi:** Nếu WebSocket bảng giá bị đứt 30 giây mà người dùng không biết thì sao?
Dùng heartbeat phát hiện đứt ngầm trong vài giây, hiện nhãn "Giá có thể cũ" và cảnh báo trước khi đặt lệnh. Khi nối lại, tải ảnh chụp giá mới nhất trước.

**Hỏi:** Vì sao lệnh mua bán không đẩy luôn qua WebSocket cho nhanh?
WebSocket tối ưu cho đẩy dữ liệu liên tục, khó chuẩn hoá mã lỗi HTTP và đối soát giao dịch. Dùng HTTPS REST cho đặt lệnh giúp tận dụng chuẩn idempotency và dễ kiểm toán.

## Ý bắt buộc khi giải thích lại
- [ ] Phân biệt được yêu cầu kỹ thuật giữa đường đọc (bảng giá, chấp nhận gom nhịp) và đường ghi (đặt lệnh, cấm trùng).
- [ ] Giải thích được cách dùng `client_order_id` và tra cứu trạng thái khi mất mạng lúc đặt lệnh.
- [ ] Nêu được cách xử lý khi bảng giá bị đứt kết nối để tránh người dùng đặt nhầm theo giá cũ.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
