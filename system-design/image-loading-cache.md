---
id: system-design-image-loading-cache
title: Tải và cache ảnh
domain: system design
tags: [system-design, image-loading, caching, memory, android]
collections: [system-design]
related: [system-design-http-caching, system-design-pagination, system-design-case-news-feed]
created: 2026-11-30
sources:
  - Loading Large Bitmaps Efficiently — Android Developers | https://developer.android.com/topic/performance/graphics/load-bitmap
  - Caching Bitmaps — Android Developers | https://developer.android.com/topic/performance/graphics/cache-bitmap
  - Coil Overview & Caching — Coil | https://coil-kt.github.io/coil/
diagrams: [[Cơ chế|image-loading-pipeline.png|Luồng tải ảnh hai tầng cache từ RAM tới đĩa và mạng kèm giải mã theo kích thước khung nhìn], [Bẫy & ranh giới|image-downsampling-memory.png|So sánh lượng RAM giữa giải mã ảnh gốc 4000x3000 và ảnh đã thu nhỏ bằng inSampleSize]]
---

## Bản 30 giây
Một tấm ảnh chụp có thể tốn hàng chục megabyte RAM khi bung ra màn hình. Để danh sách ảnh không giật hay văng app, ta giải mã vừa cỡ ô hiển thị. Kết hợp lưu đệm hai tầng (RAM, đĩa) và huỷ tải khi cuộn qua.

## Cần biết trước
- system-design-http-caching

## Vấn đề buộc nó ra đời
Một tấm ảnh 4000x3000 pixel ở định dạng ARGB_8888 (4 byte mỗi điểm ảnh) chiếm khoảng 48 MB RAM. Trong khi đó, mỗi app Android chỉ có hạn mức bộ nhớ chặt chẽ.

Tài liệu Android Developers chỉ ra giải mã ảnh gốc vào ô nhỏ dễ gây tràn bộ nhớ OutOfMemoryError. Đọc lại từ mạng hoặc giải mã trên luồng chính còn làm rớt khung hình.

Hệ thống tải ảnh ra đời để tách tải mạng, thu nhỏ ảnh và giữ bản sao trong bộ nhớ. Các thư viện như Glide và Coil chuẩn hoá toàn bộ đường ống này.

## Nó thực sự là cái gì
Tải ảnh KHÔNG phải gọi HTTP rồi gắn kết quả lên giao diện. Nó là đường ống quản lý bộ nhớ chặt chẽ. Ảnh đi qua cache RAM, cache đĩa, mạng rồi thu nhỏ trước khi tạo Bitmap (bản đồ điểm ảnh).

## Cơ chế
Khi ô ảnh hiện lên, bộ tải tìm theo URL và kích thước trong LruCache (đệm RAM đẩy mục ít dùng nhất). Nếu thiếu, nó đọc cache đĩa và dùng [cache HTTP](concept:system-design-http-caching) khi gọi mạng. Bộ giải mã đọc kích thước thật rồi đặt `inSampleSize` (hệ số thu nhỏ luỹ thừa 2) khớp khung nhìn. Khi ô ảnh cuộn khuất, yêu cầu cũ bị huỷ ngay để nhường luồng.

## Đánh đổi
Cache RAM lớn giúp cuộn ngược tức thì, nhưng tốn bộ nhớ và dễ làm hệ điều hành giết app nền. Tài liệu Android gợi ý dành khoảng 1/8 bộ nhớ khả dụng cho LruCache. Cache đĩa giảm cước mạng và hỗ trợ offline, nhưng tốn dung lượng máy và cần giới hạn trần.

## Nguyên lý gốc
Phân tầng lưu trữ theo tốc độ: dữ liệu nóng nằm gần CPU nhất, dữ liệu lạnh đẩy xuống đĩa hoặc mạng.

## Key insight
> Tệp JPEG nhẹ trên mạng không đồng nghĩa với nhẹ RAM; độ phân giải điểm ảnh mới quyết định bộ nhớ.

## Ví von
Đặt ảnh 4K vào ô avatar giống in áp phích khổ lớn rồi gấp nhỏ nhét vào ví. Thu nhỏ trước khi giải mã giống rửa đúng cỡ ảnh thẻ ngay từ đầu.

## Khuôn mẫu chuẩn
```kotlin
val imageLoader = ImageLoader.Builder(context)
    .memoryCache {
        MemoryCache.Builder(context).maxSizePercent(0.25).build()
    }
    .diskCache {
        DiskCache.Builder()
            .directory(context.cacheDir.resolve("image_cache"))
            .maxSizeBytes(256L * 1024 * 1024)
            .build()
    }
    .build()
```

## Bẫy & ranh giới
Bỏ qua thu nhỏ ảnh làm RAM tăng theo bình phương độ phân giải, gây dọn rác liên tục và OutOfMemoryError. Không giải mã ảnh trên luồng chính hoặc giữ tham chiếu mạnh tới Bitmap ngoài vòng đời màn hình. Triệu chứng lỗi là [bảng tin](concept:system-design-case-news-feed) giật khi cuộn, ảnh chớp nhầm ô cũ vì quên huỷ yêu cầu.

## Câu hỏi thực chiến
**Hỏi:** Tệp ảnh chỉ nặng 200 KB trên mạng, sao mở lên vẫn gây tràn RAM?
Có thể xảy ra vì 200 KB là kích thước đã nén JPEG. Khi bung thành Bitmap ARGB_8888, bộ nhớ bằng rộng nhân cao nhân 4 byte, dễ lên hàng chục megabyte.

**Hỏi:** Tại sao cần cả cache RAM lẫn cache đĩa, dùng mỗi cache đĩa được không?
Không nên vì đọc đĩa và giải mã lại mỗi lần cuộn vẫn tốn CPU và rớt khung hình. Cache RAM giữ sẵn Bitmap để vẽ ngay trong khung hình 16 ms.

**Hỏi:** Người dùng cuộn nhanh qua 50 ảnh, chuyện gì xảy ra nếu không huỷ yêu cầu cũ?
Các yêu cầu cũ tranh băng thông và luồng giải mã với ảnh đang hiển thị. Ảnh trước mắt phải chờ hàng loạt ảnh đã khuất tải xong mới hiện ra.

**Hỏi:** Vì sao ảnh trong danh sách hay bị nháy sang ảnh của mục khác khi cuộn?
Do cơ chế tái sử dụng ô hiển thị trong danh sách. Nếu không huỷ yêu cầu tải cũ khi tái sử dụng, kết quả cũ về sau sẽ ghi đè ô mới.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao dung lượng RAM của Bitmap phụ thuộc độ phân giải chứ không phải dung lượng tệp nén.
- [ ] Mô tả được luồng kiểm tra 3 tầng: cache RAM (LruCache), cache đĩa, rồi mạng.
- [ ] Nêu được vai trò của thu nhỏ ảnh (`inSampleSize`) và huỷ yêu cầu khi cuộn khỏi màn hình.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
