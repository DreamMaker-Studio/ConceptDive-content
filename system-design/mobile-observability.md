---
id: system-design-mobile-observability
title: Quan sát app ngoài thực tế
domain: system design
tags: [system-design, observability, telemetry, android-vitals, monitoring]
collections: [system-design]
related: [android-crashlytics-and-fcm, system-design-feature-flags-kill-switch, system-design-realtime-polling-websocket-push, system-design-mobile-interview-framework]
created: 2026-11-30
sources:
  - Monitoring Distributed Systems — Google SRE Book | https://sre.google/sre-book/monitoring-distributed-systems/
  - Android Vitals — Android | https://developer.android.com/topic/performance/vitals
  - Observability Signals — OpenTelemetry | https://opentelemetry.io/docs/concepts/signals/
diagrams: [[Vấn đề buộc nó ra đời|observability-average-vs-p99.png|So sánh thời gian phản hồi trung bình dễ gây ảo giác với độ trễ thật ở phân vị p95 và p99], [Cơ chế|mobile-observability-signals.png|Ba tín hiệu log, số đo và vết lỗi từ máy người dùng gom về bảng theo dõi để phát hiện sự cố]]
---

## Bản 30 giây
Khi app lên máy hàng triệu người dùng, bạn không thể cắm cáp USB để xem lỗi. Khả năng quan sát (observability) gom ba tín hiệu: nhật ký (log), số đo (metric) và dấu vết (trace). Nhờ chúng, đội ngũ biết app chậm hay sập ở đâu mà không phải đoán mò.

## Cần biết trước
- android-crashlytics-and-fcm

## Vấn đề buộc nó ra đời
Trước đây, nhiều đội ngũ chỉ sửa lỗi sau khi người dùng đánh giá một sao trên cửa hàng. Khi Android phân mảnh ra hàng nghìn dòng máy và mạng yếu, lỗi ngoài thực tế gần như không tái hiện được trên máy bàn.

Trong sách SRE của Google, Rob Ewaschuk chuẩn hoá bốn tín hiệu vàng: độ trễ (latency), lưu lượng (traffic), lỗi (errors) và bão hoà (saturation).

Trên Android, Android Vitals phạt giảm hiển thị trên Play Store nếu tỷ lệ sập app vượt 1.09% hoặc treo máy (ANR) vượt 0.47%. Thiếu hệ thống quan sát, app dễ tụt hạng trước khi đội ngũ kịp biết.

## Nó thực sự là cái gì
Quan sát app không phải là gắn thật nhiều dòng `Log.d` hay chỉ cài mỗi Crashlytics. Theo OpenTelemetry, ba tín hiệu bổ trợ nhau: số đo báo sức khoẻ, dấu vết chỉ bước chậm, nhật ký ghi trạng thái lỗi.

## Cơ chế
Khi người dùng bấm thanh toán, app tạo mã hành trình (`Trace ID`) và gửi lên máy chủ qua tiêu đề `traceparent`. Các chỉ số như thời gian mở app được gom thành số đo theo phân vị `p95` và `p99` (nhóm 5% và 1% chậm nhất). Dữ liệu được nén, lưu đệm trên đĩa và gửi theo lô khi có mạng. Khi lỗi vọt lên, cảnh báo kêu để đội ngũ bật [công tắc tắt khẩn cấp](concept:system-design-feature-flags-kill-switch).

## Đánh đổi
Thu thập đủ ba tín hiệu giúp tìm nguyên nhân lỗi trong vài phút thay vì mò mẫm nhiều ngày. Đổi lại, gửi quá dày làm tốn pin, tốn dung lượng 4G và tăng mạnh chi phí máy chủ. Nếu vô tình ghi số điện thoại hay token vào log, bạn sẽ vi phạm quyền riêng tư.

## Nguyên lý gốc
Giám sát theo triệu chứng (symptom-based monitoring): đo thứ người dùng thật sự cảm nhận trước khi đào sâu vào nguyên nhân nội bộ.

## Key insight
> Chỉ nhìn thời gian trung bình sẽ che giấu thảm hoạ; nhóm 1% mạng yếu ở phân vị `p99` mới là nơi khách bỏ app.

## Ví von
Chỉ cài báo sập app giống như chỉ lắp cảm biến túi khí: xe đâm xong bạn mới biết. Hệ thống quan sát đủ ba tín hiệu giống đồng hồ nhiệt độ và camera hành trình, báo máy nóng trước khi chết giữa đường.

## Khuôn mẫu chuẩn
```kotlin
class TraceInterceptor(private val traceIdProvider: () -> String) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val traceId = traceIdProvider()
        val request = chain.request().newBuilder()
            .header("traceparent", "00-$traceId-01")
            .build()
        return chain.proceed(request)
    }
}
```

## Bẫy & ranh giới
Trả giá của ghi log quá dày là tăng I/O đĩa, tốn pin và phình hoá đơn dịch vụ. Không gửi toàn bộ vết chi tiết của 100% người dùng; hãy lấy mẫu (sampling) khoảng 1% phiên thường và 100% phiên lỗi. Triệu chứng khi sai là chỉ số trung bình đẹp nhưng cửa hàng đầy đánh giá treo máy, hoặc lộ dữ liệu trong log.

## Câu hỏi thực chiến
**Hỏi:** Tỷ lệ không sập (crash-free rate) đạt 99.8% thì có chắc app đang chạy tốt không?
Không chắc. Người dùng vẫn có thể gặp màn hình trắng, lỗi API 500 hoặc bấm nút không chạy mà app không hề sập.

**Hỏi:** Tại sao Google SRE khuyên đo phân vị `p95`, `p99` thay vì chỉ đo trung bình?
Vì số trung bình dễ bị làm đẹp bởi đa số lượt dùng trên Wi-Fi mạnh. Phân vị `p99` bóc trần trải nghiệm tệ nhất của nhóm máy yếu hoặc mạng chập chờn.

**Hỏi:** Làm sao nối lỗi trên máy Android với dòng log bị chậm ở máy chủ backend?
Gắn cùng một mã hành trình (`Trace ID`) vào tiêu đề HTTP từ app gửi lên. Tìm mã đó trên hệ thống quan sát sẽ thấy liền mạch từ lúc bấm nút tới truy vấn cơ sở dữ liệu.

**Hỏi:** Nếu máy mất mạng đúng lúc xảy ra sự cố thì dữ liệu quan sát có mất không?
Không nếu SDK lưu đệm trên đĩa rồi gửi bù theo lô khi có mạng. Tuy nhiên, cần giới hạn dung lượng bộ đệm để tránh đầy máy nếu mất mạng nhiều ngày.

## Ý bắt buộc khi giải thích lại
- [ ] Phân biệt được vai trò của ba tín hiệu: log (sự kiện cụ thể), metric (số đo tổng hợp) và trace (hành trình yêu cầu).
- [ ] Nêu được bốn tín hiệu vàng (latency, traffic, errors, saturation) và lý do phải đo phân vị `p95`/`p99` thay vì trung bình.
- [ ] Trình bày được ngưỡng Android Vitals (crash 1.09%, ANR 0.47%) và nguyên tắc lấy mẫu, lọc dữ liệu nhạy cảm.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
