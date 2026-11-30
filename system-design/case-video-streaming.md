---
id: system-design-case-video-streaming
title: Thiết kế app xem video
domain: system design
tags: [system-design, case-study, video, streaming, exoplayer]
collections: [system-design, interview-fundamental]
related: [system-design-adaptive-video-streaming, system-design-image-loading-cache, system-design-pagination, system-design-case-file-storage]
created: 2026-11-30
sources:
  - Downloading media in Media3 ExoPlayer — Android Developers | https://developer.android.com/media/media3/exoplayer/downloading-media
  - RFC 8216 — HTTP Live Streaming | https://www.rfc-editor.org/info/rfc8216
  - DASH in Media3 ExoPlayer — Android Developers | https://developer.android.com/media/media3/exoplayer/dash
diagrams: [[Cơ chế|case-video-streaming-arch.png|Kiến trúc app xem video gồm danh sách phân trang, ExoPlayer, CacheDataSource và DownloadManager], [Cơ chế|case-video-streaming-startup-seq.png|Trình tự mở video nhanh từ manifest tới khung hình đầu tiên và chuyển mức chất lượng], [Đánh đổi|case-video-streaming-buffer-state.png|So sánh chiến lược ưu tiên mở nhanh với chiến lược ưu tiên chất lượng cao ngay từ đầu]]
---

## Bản 30 giây
Đề bài yêu cầu thiết kế app xem video kiểu YouTube hoặc Netflix trên di động. Ba thách thức chính là mở phát tức thì, không đứng hình khi mạng yếu, và lưu tiến độ xem kèm tải offline. Lời giải ghép phát thích ứng, bộ đệm đĩa dùng chung và đồng bộ tiến độ định kỳ.

## Cần biết trước
- system-design-adaptive-video-streaming
- system-design-image-loading-cache
- system-design-pagination
- system-design-mobile-interview-framework

## Vấn đề buộc nó ra đời
Xem video trên điện thoại khó hơn nhiều so với máy tính nối dây mạng. Băng thông di động dao động liên tục, trong khi người xem dễ thoát app nếu phải chờ quá vài giây để thấy hình.

Ba chỉ số luôn giằng co nhau: thời gian mở phát, độ nét và tỷ lệ đứng hình (rebuffer rate). Để cân bằng, hệ thống dùng chuẩn phát thích ứng qua HTTP (RFC 8216 cho HLS và ISO/IEC 23009-1 cho DASH). Trên Android, Media3 ExoPlayer tách `DownloadManager` và `SimpleCache` để một trình phát đọc mượt cả luồng mạng lẫn file offline.

## Nó thực sự là cái gì
App xem video KHÔNG phải màn hình gắn khung phát một file `.mp4`. Thực chất, nó quản lý bộ đệm hai tầng (ảnh, đoạn video), vòng đời bộ giải mã phần cứng và đồng bộ vị trí.

## Cơ chế
Bám theo [khung trả lời phỏng vấn](concept:system-design-mobile-interview-framework), ta chốt ba luồng: duyệt danh sách, phát video và tải offline. Trang chủ dùng [phân trang bằng con trỏ](concept:system-design-pagination) và [tải và cache ảnh](concept:system-design-image-loading-cache) cho ảnh thu nhỏ để cuộn mượt. Khi bấm xem, Repository lấy manifest cùng mốc xem dở rồi nạp vào ExoPlayer chạy [phát video thích ứng](concept:system-design-adaptive-video-streaming) qua `CacheDataSource`. Để xem offline, `DownloadHelper` đọc manifest cho người dùng chọn độ nét, rồi `DownloadService` tải từng đoạn vào `SimpleCache`.

## Đánh đổi
Mở phát ở bitrate thấp giúp khung hình đầu hiện rất nhanh, nhưng hình mờ trong 2 đến 4 giây đầu. Ép mở ngay 1080p cho hình nét tức thì nhưng tăng mạnh tỷ lệ bỏ xem vì chờ xoay vòng. Dùng chung `SimpleCache` giúp phát offline liền mạch mà không đổi code trình phát. Đổi lại, phải tách chính sách xoá để cache trực tuyến không ghi đè mất video người dùng đã tải.

## Key insight
> Cảm giác "mở là chạy" không đến từ mạng nhanh, mà từ việc chấp nhận mờ vài giây đầu và nạp sẵn bộ đệm.

## Khuôn mẫu chuẩn
```kotlin
val cacheDataSourceFactory = CacheDataSource.Factory()
    .setCache(downloadCache)
    .setUpstreamDataSourceFactory(httpDataSourceFactory)
val player = ExoPlayer.Builder(context)
    .setMediaSourceFactory(DefaultMediaSourceFactory(cacheDataSourceFactory))
    .build()
player.setMediaItem(MediaItem.fromUri(manifestUrl))
player.seekTo(savedPositionMs)
player.prepare()
```

## Bẫy & ranh giới
Ứng viên hay quên giải phóng bộ giải mã phần cứng (MediaCodec) khi app vào nền, gây tốn pin hoặc lỗi thiếu bộ giải mã. Bẫy thứ hai là gọi API lưu vị trí xem mỗi giây, gây bão yêu cầu. Hãy lưu cục bộ rồi đồng bộ mỗi 15 đến 30 giây. Nếu app cho người dùng tự đăng video, cần thêm luồng tải lên như bài [thiết kế app lưu trữ file](concept:system-design-case-file-storage).

## Câu hỏi thực chiến
**Hỏi:** Làm sao để bấm vào video là phát gần như ngay lập tức?
Tải trước (prefetch) manifest và 1 đến 2 đoạn đầu ở mức thấp khi người dùng dừng cuộn. Khi bấm xem, trình phát đọc ngay từ bộ đệm mà không chờ bắt tay mạng.

**Hỏi:** Đang xem phút thứ 12 thì mất mạng và tắt app, mở lại có nhớ không?
Có, nếu app lưu mốc `positionMs` xuống cơ sở dữ liệu cục bộ định kỳ và lúc vào `onStop`. Khi có mạng lại, app đồng bộ mốc mới nhất lên máy chủ.

**Hỏi:** Tải video offline làm sao không tải nhầm hết các mức 4K và 360p?
Dùng `DownloadHelper` đọc trước danh sách track từ manifest. Chỉ chọn đúng một mức độ phân giải và một luồng âm thanh trước khi tạo `DownloadRequest`.

**Hỏi:** Với luồng video ngắn dạng cuộn dọc, tạo mới ExoPlayer cho mỗi mục có ổn không?
Không, vì mỗi ExoPlayer giữ bộ giải mã phần cứng và bộ đệm lớn, dễ gây tràn RAM. Hãy dùng một nhóm nhỏ (pool) 1 đến 2 trình phát tái sử dụng cho màn hình đang hiện.

## Ý bắt buộc khi giải thích lại
- [ ] Nêu được sự giằng co giữa 3 chỉ số: thời gian mở phát, độ nét và tỷ lệ đứng hình.
- [ ] Ghép được đúng vai trò của phân trang, cache ảnh, phát thích ứng ABR và `DownloadManager` + `SimpleCache`.
- [ ] Giải thích được cách lưu tiến độ xem cục bộ rồi đồng bộ định kỳ, cùng lý do phải giải phóng hoặc tái sử dụng trình phát.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
