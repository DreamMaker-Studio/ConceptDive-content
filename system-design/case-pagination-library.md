---
id: system-design-case-pagination-library
title: Thiết kế thư viện phân trang
domain: system design
tags: [system-design, case-study, pagination, architecture, android]
collections: [system-design, interview-fundamental]
related: [system-design-pagination, system-design-retry-backoff-jitter, system-design-http-caching, system-design-case-news-feed]
created: 2026-11-30
sources:
  - Paging library overview — Android Developers | https://developer.android.com/topic/libraries/architecture/paging/v3-overview
  - Page from network and database — Android Developers | https://developer.android.com/topic/libraries/architecture/paging/v3-network-db
diagrams: [[Cơ chế|case-pagination-lib-arch.png|Kiến trúc ba tầng của thư viện phân trang từ nguồn dữ liệu cục bộ và mạng tới giao diện], [Cơ chế|case-pagination-lib-sequence.png|Trình tự tải trang tiếp theo khi cuộn tới ngưỡng tải trước và xử lý lỗi mạng], [Đánh đổi|case-pagination-lib-tradeoff.png|So sánh phân trang chỉ dùng mạng với mô hình dùng cơ sở dữ liệu cục bộ làm nguồn chân lý]]
---

## Bản 30 giây
Đề bài yêu cầu thiết kế thư viện phân trang dùng lại được cho mọi danh sách trong app. Thách thức cốt lõi là tải trước đúng lúc mà không gọi trùng. Thư viện cũng phải đồng bộ mạng với cache cục bộ và báo trạng thái lỗi rõ ràng.

## Cần biết trước
- system-design-pagination
- system-design-retry-backoff-jitter
- system-design-mobile-interview-framework

## Vấn đề buộc nó ra đời
Trước khi có thư viện chung, mỗi màn hình tự viết bộ lắng nghe cuộn để gọi API ở đáy. Khi cuộn nhanh, màn hình bắn nhiều yêu cầu trùng một trang, gây lặp mục và nhấp nháy.

Android Paging 3 ra đời trên nền Coroutines và Flow để tách hẳn nguồn dữ liệu (`PagingSource`). Nó bổ sung `RemoteMediator` đồng bộ mạng vào cơ sở dữ liệu và luồng bất biến `PagingData`.

Thiết kế thư viện chuẩn xoá bỏ việc lặp lại logic trạng thái tải ở hàng chục màn hình.

## Nó thực sự là cái gì
Thư viện phân trang KHÔNG phải hàm tiện ích cộng `page++` khi cuộn chạm đáy. Thực chất, nó là máy trạng thái điều phối vòng đời trang dữ liệu gắn với vị trí cuộn.

Nó giấu độ phức tạp của việc huỷ yêu cầu cũ, chống gọi trùng và giữ cache qua xoay màn hình. Nhờ đó, giao diện chỉ cần hiển thị danh sách và trạng thái tải.

## Cơ chế
Theo [khung trả lời system design](concept:system-design-mobile-interview-framework), ta chia ba tầng. Tầng dữ liệu gồm `PagingSource` đọc theo [phân trang bằng con trỏ](concept:system-design-pagination) và `RemoteMediator` ghi vào Room cùng bảng `RemoteKeys`. Tầng ViewModel dùng `Pager` cấu hình `pageSize`, `prefetchDistance` và giữ RAM qua `cachedIn(viewModelScope)`. Khi cuộn tới `prefetchDistance`, thư viện tải trang kế kèm [thử lại có backoff](concept:system-design-retry-backoff-jitter), phục vụ tốt [app bảng tin](concept:system-design-case-news-feed).

## Đánh đổi
Chọn tải thẳng từ mạng giúp code gọn nhưng mất khả năng đọc offline và khó cập nhật mục đã sửa. Dùng cơ sở dữ liệu làm nguồn chân lý giải quyết được nhưng tốn công quản lý `RemoteMediator` và `RemoteKeys`. Tương tự, giữ hết trang trong RAM giúp cuộn ngược mượt nhưng dễ tràn bộ nhớ (OOM) nếu thiếu `maxSize`.

## Nguyên lý gốc
Tách biệt mối quan tâm: tách cơ chế điều phối tải trang khỏi nguồn dữ liệu và cách vẽ giao diện.

## Key insight
> Thư viện phân trang tốt không chỉ tải trang kế, mà phải chống gọi trùng và giữ đúng vị trí cuộn.

## Ví von
Nó giống người thủ thư đứng sau quầy. Bạn đọc gần hết tập hồ sơ hiện tại thì thủ thư đã đặt sẵn tập kế tiếp lên bàn.

## Khuôn mẫu chuẩn
```kotlin
interface PageSource<Key : Any, Value : Any> {
    suspend fun load(key: Key?, loadSize: Int): LoadResult<Key, Value>
}

sealed class LoadResult<Key, Value> {
    data class Page<Key, Value>(
        val items: List<Value>,
        val prevKey: Key?,
        val nextKey: Key?
    ) : LoadResult<Key, Value>()
    data class Error<Key, Value>(val throwable: Throwable) : LoadResult<Key, Value>()
}
```

## Bẫy & ranh giới
Trả giá của thư viện quá tổng quát là tăng độ phức tạp khi debug luồng dữ liệu bất đồng bộ. Không dùng cho danh sách nhỏ dưới vài chục mục vì thừa chi phí cấu hình. Triệu chứng làm sai là gọi trùng khi cuộn nhanh, trộn lỗi trang đầu với trang kế, hoặc quên huỷ tải cũ khi đổi lọc.

## Câu hỏi thực chiến
**Hỏi:** Người dùng cuộn xuống đáy rất nhanh làm kích hoạt tải trang nhiều lần cùng lúc thì sao?
Thư viện phải khoá trạng thái theo hướng tải (như cờ `isAppending` hoặc luồng tuần tự). Mọi tín hiệu cuộn thêm bị bỏ qua tới khi yêu cầu hiện tại xong.

**Hỏi:** Người dùng đổi từ khoá tìm kiếm khi trang 2 của từ khoá cũ đang tải thì sao?
Phải huỷ ngay coroutine tải cũ (bằng `flatMapLatest`) và tạo `PagingSource` mới. Nếu không huỷ, kết quả cũ về sau sẽ ghi đè danh sách mới.

**Hỏi:** Làm sao xử lý khi người dùng xoá một mục ở giữa danh sách?
Nếu dùng Room làm nguồn chân lý, chỉ cần xoá dòng đó và giao diện tự cập nhật. Nếu chỉ dùng mạng, phải phát sự kiện cục bộ để lọc mục đó khỏi `PagingData`.

**Hỏi:** Chọn `prefetchDistance` (ngưỡng tải trước) bao nhiêu thì hợp lý?
Thường bằng 1 đến 2 lần số mục hiển thị trên màn hình. Quá nhỏ sẽ hay thấy vòng xoay chờ; quá lớn sẽ tải thừa dữ liệu không dùng.

## Ý bắt buộc khi giải thích lại
- [ ] Vẽ được kiến trúc 3 tầng: nguồn dữ liệu (`PagingSource`/`RemoteMediator`), bộ điều phối (`Pager`), và giao diện.
- [ ] Giải thích được cách chống gọi trùng, huỷ tải khi đổi bộ lọc, và tách lỗi trang đầu với trang kế.
- [ ] Trình bày được đánh đổi giữa tải thẳng từ mạng và dùng cơ sở dữ liệu cục bộ.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
