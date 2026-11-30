---
id: system-design-case-news-feed
title: Thiết kế app bảng tin
domain: system design
tags: [system-design, case-study, news-feed, pagination, offline-first]
collections: [system-design, interview-fundamental]
related: [system-design-pagination, system-design-image-loading-cache, system-design-http-caching, system-design-case-chat]
created: 2026-11-30
sources:
  - Page from network and database (Paging 3) — Android Developers | https://developer.android.com/topic/libraries/architecture/paging/v3-network-db
  - Build an offline-first app — Android Developers | https://developer.android.com/topic/architecture/data-layer/offline-first
  - Caching Bitmaps — Android Developers | https://developer.android.com/topic/performance/graphics/cache-bitmap
diagrams: [[Cơ chế|case-news-feed-arch.png|Kiến trúc app bảng tin với Room làm nguồn chân lý, RemoteMediator tải trang mạng và bộ cache ảnh hai tầng], [Cơ chế|case-news-feed-refresh.png|Trình tự xử lý bài mới về khi người dùng đang cuộn dở mà không làm nhảy vị trí đọc], [Đánh đổi|case-news-feed-tradeoff.png|So sánh phân trang theo con trỏ với phân trang theo số trang khi bài mới chen vào đầu danh sách]]
---

## Bản 30 giây
Đề bài yêu cầu thiết kế bảng tin cuộn vô tận có nhiều ảnh, đọc offline và cập nhật bài mới mượt. Ba thách thức lõi là phân trang không trùng, kiểm soát RAM ảnh và giữ yên vị trí cuộn.

## Cần biết trước
- system-design-pagination
- system-design-image-loading-cache
- system-design-http-caching
- system-design-mobile-interview-framework

## Vấn đề buộc nó ra đời
Bảng tin là màn hình mở đầu tiên, nhưng dữ liệu máy chủ đổi từng giây. Tài liệu kiến trúc Android chỉ ra đọc thẳng từ mạng làm màn hình trắng xoá khi mất sóng.

Khi bài mới chèn vào đầu danh sách, phân trang theo số trang (offset) đẩy bài cũ lùi xuống. Người dùng cuộn sang trang sau sẽ thấy lặp bài vừa đọc hoặc sót bài.

Ngoài ra, tải nhiều ảnh độ phân giải cao khi cuộn nhanh dễ gây rớt khung hình và tràn RAM. Bảng tin buộc phải ghép cơ sở dữ liệu cục bộ, phân trang con trỏ và quản lý bộ nhớ ảnh.

## Nó thực sự là cái gì
Bảng tin KHÔNG phải mảng dữ liệu trên RAM gọi API nối thêm vào cuối. Nó là cửa sổ trượt đọc từ DB cục bộ, đồng bộ bằng con trỏ và giải mã ảnh theo khung nhìn.

## Cơ chế
Theo [khung trả lời mobile](concept:system-design-mobile-interview-framework), giao diện chỉ quan sát dữ liệu từ Room (cơ sở dữ liệu SQLite cục bộ). Khi cuộn gần cuối, RemoteMediator (bộ điều phối tải mạng của Paging 3) gọi `GET /feed?cursor=<id>` theo [phân trang con trỏ](concept:system-design-pagination) và lưu vào Room. Yêu cầu mạng tận dụng [cache HTTP](concept:system-design-http-caching) để giảm tải dữ liệu lặp. Ảnh đi qua đường ống [tải và cache ảnh](concept:system-design-image-loading-cache) để thu nhỏ và huỷ khi cuộn qua.

## Đánh đổi
Dùng Room làm nguồn chân lý giúp mở app thấy bài ngay cả khi offline, nhưng phải đồng bộ bảng bài với bảng con trỏ. Hiện nút "Có bài mới" thay vì tự chèn lên đầu giữ yên vị trí cuộn, đổi lại người dùng phải bấm thêm một nhịp.

## Nguyên lý gốc
Nguồn chân lý duy nhất: giao diện chỉ đọc từ một kho cục bộ, mọi luồng mạng chỉ cập nhật vào kho đó.

## Key insight
> Chèn thẳng bài mới vào đầu bảng tin khi đang đọc không làm app tức thì hơn, mà phá hỏng vị trí cuộn.

## Ví von
Bảng tin giống đọc báo trên bàn. Nhân viên đặt chồng báo mới sang góc bàn, không rút tờ bạn đang đọc để nhét tờ mới lên.

## Khuôn mẫu chuẩn
```kotlin
@Entity(tableName = "feed_posts")
data class FeedPostEntity(
    @PrimaryKey val postId: String,
    val authorName: String,
    val imageUrl: String?,
    val createdAtEpochMs: Long,
    val likedByMe: Boolean
)
```

## Bẫy & ranh giới
Lưu bảng tin vô hạn vào Room làm tệp DB phình to và truy vấn chậm dần. Không dùng phân trang offset cho bảng tin biến động liên tục, cũng không giữ hàng nghìn bài trên ViewModel. Triệu chứng lỗi là lặp bài khi cuộn, rớt khung hình hoặc văng OutOfMemoryError.

## Câu hỏi thực chiến
**Hỏi:** Người dùng đang đọc ở bài thứ 30, có 10 bài mới về thì xử lý thế nào?
Lưu bài mới vào bộ đệm tạm rồi hiện nút nổi "Có bài mới" ở đầu màn hình. Chỉ cuộn lên đầu và nạp mới khi người dùng bấm hoặc kéo làm mới.

**Hỏi:** Người dùng bấm thả tim khi đang mất mạng thì giao diện nên phản ứng ra sao?
Cập nhật ngay `likedByMe` trong Room để nút tim đổi màu tức thì. Đồng thời đưa thao tác vào hàng đợi gửi nền giống [app chat](concept:system-design-case-chat).

**Hỏi:** Dùng app nhiều tháng, dữ liệu bảng tin lưu trong Room phình to thì làm sao?
Áp dụng chính sách dọn dẹp khi làm mới, ví dụ chỉ giữ 200 bài gần nhất. Kết hợp giới hạn dung lượng cache ảnh trên đĩa để tránh đầy bộ nhớ.

**Hỏi:** Làm sao để ảnh hiện nhanh hơn khi người dùng cuộn đều xuống dưới?
Bật tải trước (prefetch) cho 3 đến 5 bài sắp vào khung nhìn với kích thước đã thu nhỏ. Dừng tải trước khi người dùng vuốt quá nhanh để tránh tốn băng thông.

## Ý bắt buộc khi giải thích lại
- [ ] Vẽ được luồng dữ liệu một chiều: Mạng → RemoteMediator → Room → ViewModel → UI.
- [ ] Giải thích được vì sao phải dùng phân trang con trỏ thay vì offset cho bảng tin.
- [ ] Nêu được cách xử lý bài mới về mà không làm nhảy vị trí cuộn.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
