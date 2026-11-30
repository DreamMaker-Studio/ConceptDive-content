---
id: system-design-adaptive-video-streaming
title: Phát video thích ứng (HLS, DASH)
domain: system design
tags: [system-design, video, streaming, hls, dash]
collections: [system-design]
related: [system-design-http-caching, system-design-case-video-streaming, system-design-timeout-and-cancellation]
created: 2026-11-30
sources:
  - RFC 8216 — HTTP Live Streaming | https://www.rfc-editor.org/info/rfc8216
  - HLS in Media3 ExoPlayer — Android Developers | https://developer.android.com/media/media3/exoplayer/hls
  - DASH in Media3 ExoPlayer — Android Developers | https://developer.android.com/media/media3/exoplayer/dash
diagrams: [[Cơ chế|adaptive-streaming-segments.png|Cách trình phát đọc manifest rồi tải từng đoạn video nhiều mức chất lượng qua HTTP], [Đánh đổi|abr-ladder-tradeoff.png|So sánh chọn mức chất lượng thấp để mở nhanh với mức cao dễ cạn bộ đệm khi mạng yếu]]
---

## Bản 30 giây
Tải nguyên một file video dài hàng trăm megabyte khiến người xem chờ lâu và đứng hình khi mạng yếu. Phát video thích ứng cắt video thành các đoạn ngắn 2 đến 6 giây với nhiều độ nét. Trình phát tự đo tốc độ mạng và đổi độ nét ở đoạn kế tiếp để video chạy mượt.

## Cần biết trước
- system-design-http-caching

## Vấn đề buộc nó ra đời
Trước năm 2009, xem video trực tuyến dựa vào tải một file đơn hoặc dùng giao thức riêng như RTMP. Tải file đơn ép một mức nét cố định, khiến mạng di động bị xoay vòng liên tục. Giao thức riêng lại khó qua tường lửa và không dùng được hạ tầng web sẵn có.

Apple phát triển HLS và chuẩn hoá bản 7 qua RFC 8216 năm 2017. ISO/IEC ban hành chuẩn mở MPEG-DASH (ISO/IEC 23009-1) năm 2012 để tránh lệ thuộc một hãng. Cả hai đều chạy trên HTTP tiêu chuẩn, tận dụng trọn vẹn mạng phân phối nội dung toàn cầu.

## Nó thực sự là cái gì
Phát video thích ứng KHÔNG phải đường ống truyền phát do máy chủ tự chỉnh tốc độ. Thực chất, nó là tập hợp các file tĩnh ngắn (segment) kèm file mục lục (manifest) tải qua HTTP. Toàn bộ quyết định nâng hay hạ chất lượng nằm ở trình phát trên điện thoại.

## Cơ chế
Khi bấm xem, trình phát (như ExoPlayer trong Media3) tải file manifest (`.m3u8` hoặc `.mpd`) chứa danh sách mức bitrate (tốc độ dữ liệu). Sau đó, nó tải từng segment ngắn đã căn chỉnh keyframe (khung hình độc lập) để đổi nét không giật. Thuật toán ABR (tự chọn chất lượng) dựa vào băng thông vừa đo và mức buffer (bộ đệm sẵn) để chọn đoạn tiếp theo. Vì mỗi segment là file tĩnh bất biến, máy chủ biên dễ dàng lưu đệm bằng [HTTP caching](concept:system-design-http-caching).

## Đánh đổi
Chia nhỏ video giúp mở nhanh và giảm đứng hình, nhưng tăng số yêu cầu HTTP. Máy chủ cũng tốn thêm dung lượng lưu trữ vì phải mã hoá nhiều mức chất lượng. Đoạn ngắn (2 giây) đổi nét nhạy hơn nhưng nén kém hơn. Đoạn dài (6 đến 10 giây) nén tốt hơn nhưng phản ứng chậm khi mạng tụt đột ngột.

## Nguyên lý gốc
Đẩy quyền thích nghi về phía khách: máy chủ phục vụ file tĩnh, máy khách tự chọn theo điều kiện mạng thực tế.

## Key insight
> Máy chủ không đẩy dòng video liên tục; chính điện thoại tự kéo từng file ngắn qua HTTP và quyết định đổi độ nét.

## Ví von
Xem video thích ứng giống ăn lẩu băng chuyền: bạn tự lấy từng đĩa nhỏ theo sức ăn, không ai đổ cả nồi lên bàn.

## Khuôn mẫu chuẩn
```kotlin
val trackSelector = DefaultTrackSelector(context).apply {
    setParameters(buildUponParameters().setMaxVideoSizeSd())
}
val player = ExoPlayer.Builder(context)
    .setTrackSelector(trackSelector)
    .build()
val mediaItem = MediaItem.fromUri("https://cdn.example.com/master.m3u8")
player.setMediaItem(mediaItem)
player.prepare()
```

## Bẫy & ranh giới
Trả giá của ABR là tốn thêm RAM cho buffer và CPU giải mã khi đổi mức nét. Không dùng HLS hay DASH cho gọi video hai chiều vì độ trễ đóng gói segment khá lớn. Cấu hình sai gây dao động nét liên tục giữa 360p và 1080p, hoặc tràn RAM trên máy yếu. Xem cách ghép khối này trong [thiết kế app xem video](concept:system-design-case-video-streaming).

## Câu hỏi thực chiến
**Hỏi:** Tại sao lúc mới bấm xem, video thường mờ vài giây rồi mới nét lên?
Có chủ đích để giảm thời gian chờ khung hình đầu tiên. Trình phát chọn mức thấp cho 1 đến 2 đoạn đầu để nạp đầy buffer nhanh, rồi mới nâng dần lên 1080p.

**Hỏi:** Đổi từ 480p lên 1080p giữa chừng có làm video bị khựng hình không?
Không, nếu bộ mã hoá đặt keyframe đúng ở đầu mỗi segment. Bộ giải mã sẽ chuyển mượt sang luồng mới ngay tại ranh giới đoạn mà không cần đoạn cũ.

**Hỏi:** Giữa HLS và DASH, app Android nên chọn cái nào?
Tuỳ vào nền tảng bạn hỗ trợ. ExoPlayer chạy tốt cả hai, nhưng nếu cần dùng chung một bộ file cho cả iOS lẫn Android, hãy chọn HLS định dạng fMP4.

**Hỏi:** Mạng tụt xuống 3G yếu khi buffer vẫn còn 20 giây video thì sao?
Trình phát vẫn chạy tiếp 20 giây đang có trong buffer mà không dừng. Thuật toán ABR lập tức tải segment tiếp theo ở mức 240p hoặc 360p để tránh cạn đệm.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vai trò của file manifest và các đoạn segment ngắn qua HTTP.
- [ ] Phân biệt được quyết định đổi bitrate nằm ở phía trình phát (ABR) dựa trên băng thông và mức buffer.
- [ ] Nêu được đánh đổi giữa độ dài segment ngắn và dài, cùng lý do không dùng cho gọi video độ trễ siêu thấp.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
