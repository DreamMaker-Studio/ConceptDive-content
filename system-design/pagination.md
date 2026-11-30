---
id: system-design-pagination
title: Phân trang và tải dần
domain: system design
tags: [system-design, pagination, cursor, paging3, list]
collections: [system-design]
related: [compose-layout-basics, architecture-offline-first-repository, system-design-realtime-polling-websocket-push, system-design-http-caching]
created: 2026-11-30
sources:
  - Paging 3 library overview — Android | https://developer.android.com/topic/libraries/architecture/paging/v3-overview
  - Pagination — Stripe API | https://docs.stripe.com/api/pagination
diagrams: [[Vấn đề buộc nó ra đời|cursor-vs-offset-pagination.png|So sánh offset bị lặp mục khi có dữ liệu mới chen vào với cursor neo chắc vào mã mục cuối], [Cơ chế|paging3-remote-mediator-flow.png|Luồng Paging 3 kết hợp RemoteMediator ghi mạng vào Room và PagingSource phát lên UI]]
---

## Bản 30 giây
Nếu danh sách có mười nghìn bài mà app tải hết một lần, màn hình sẽ treo và tràn RAM. Phân trang chia danh sách thành từng trang nhỏ để tải dần khi người dùng cuộn. Hệ thống hiện đại dùng con trỏ neo vào mục cuối (cursor) để không bị lặp hay sót mục.

## Cần biết trước
- compose-layout-basics

## Vấn đề buộc nó ra đời
Các API thời đầu thường phân trang bằng số thứ tự (offset), ví dụ bỏ qua 20 mục đầu rồi lấy 20 mục kế. Kiểu này chạy ổn trên bảng tĩnh, nhưng gãy ngay trên bảng tin có bài mới thêm liên tục.

Bạn đang xem trang 1 gồm 20 bài mới nhất, rồi có 3 bài mới chen lên đầu danh sách. Khi bạn xin trang 2 (bỏ qua 20 bài), 3 bài cuối trang 1 bị đẩy xuống và hiện lặp lại. Ngược lại, nếu có bài bị xoá, vài bài sẽ nhảy lên trên và biến mất.

Các API lớn như Stripe chọn phân trang bằng con trỏ (cursor) như tham số `starting_after` gắn với mã mục cuối. Trên Android, Google tạo [thư viện](concept:system-design-case-pagination-library) Paging 3 để chuẩn hoá luồng tải dần và ghép với cơ sở dữ liệu máy.

## Nó thực sự là cái gì
Phân trang bằng con trỏ không phải là đổi tên tham số `page` thành `cursor`. Nó đổi cách định vị từ "vị trí thứ N" sang "lấy tiếp mục đứng ngay sau mã X". Vì neo vào chính dữ liệu, việc thêm hay xoá ở trên không làm xô lệch trang sau.

## Cơ chế
Khi nhận trang đầu, máy chủ trả về danh sách, cờ còn dữ liệu (`has_more`) và mã con trỏ mục cuối. Khi người dùng cuộn gần đáy, app gửi mã con trỏ đó để xin trang tiếp theo. Trên Android, Paging 3 dùng `PagingSource` cho một nguồn, hoặc `RemoteMediator` tải mạng ghi vào Room. Nhờ vậy, app vừa cuộn mượt vừa xem được dữ liệu offline như [mô hình offline-first](concept:architecture-offline-first-repository).

## Đánh đổi
Phân trang bằng con trỏ tránh lặp hay sót mục và giúp truy vấn nhanh vì không phải đếm bỏ qua hàng nghìn dòng. Đổi lại, bạn không thể nhảy thẳng tới trang số 7 bất kỳ vì không biết con trỏ của nó. Nếu mục làm con trỏ bị xoá đúng lúc chuyển trang, máy chủ phải neo bằng cặp mốc thời gian và mã mục.

## Nguyên lý gốc
Định vị theo danh tính (identity-based): khi tập dữ liệu biến động, hãy neo vào bản thân phần tử thay vì số thứ tự.

## Key insight
> Lỗi lặp bài khi cuộn không phải lỗi của Compose, mà là hệ quả của phân trang theo số thứ tự trên dữ liệu sống.

## Ví von
Đếm số thứ tự giống bảo "đọc từ người thứ 21", ai chen lên đầu là đọc nhầm người cũ. Dùng con trỏ giống bảo "đọc tiếp sau anh Minh", ai chen phía trước cũng không sao.

## Khuôn mẫu chuẩn
```kotlin
class FeedPagingSource(private val api: FeedApi) : PagingSource<String, Post>() {
    override suspend fun load(params: LoadParams<String>): LoadResult<String, Post> {
        return try {
            val res = api.getPosts(startingAfter = params.key, limit = params.loadSize)
            LoadResult.Page(res.items, prevKey = null, nextKey = res.nextCursor)
        } catch (e: Exception) {
            LoadResult.Error(e)
        }
    }
    override fun getRefreshKey(state: PagingState<String, Post>): String? = null
}
```

## Bẫy & ranh giới
Trả giá nếu tải trang quá lớn là tốn RAM và chậm khung hình đầu; trang quá nhỏ lại gọi mạng liên tục. Không dùng phân trang số thứ tự (offset) cho bảng tin, lịch sử chat hay giao dịch đổi liên tục. Triệu chứng khi sai là cuộn thấy bài cũ lặp lại, hoặc app văng lỗi trùng khoá (duplicate key) trong `LazyColumn`.

## Câu hỏi thực chiến
**Hỏi:** Danh sách 50 tỉnh thành cố định có cần phân trang bằng con trỏ không?
Không cần. Dữ liệu nhỏ và ít đổi thì tải một lần rồi lưu đệm bằng [cache HTTP](concept:system-design-http-caching) sẽ đơn giản hơn.

**Hỏi:** Tại sao `LazyColumn` hay văng lỗi trùng khoá khi phân trang bằng offset?
Vì bài mới chen vào đầu đẩy mục cuối trang 1 sang đầu trang 2. Khi truyền `id` làm `key`, Compose thấy hai phần tử trùng khoá và ném ngoại lệ ngay.

**Hỏi:** Khi nào nên dùng `RemoteMediator` thay vì chỉ dùng `PagingSource` gọi mạng?
Khi app cần xem danh sách lúc mất mạng hoặc đồng bộ nhiều màn hình. `RemoteMediator` ghi trang mới vào Room để Room làm nguồn chân lý duy nhất.

**Hỏi:** Người dùng cuộn nhanh xuống đáy thì app có gọi trùng API trang kế không?
Có nếu bạn tự viết cờ `isLoading` sơ sài. Paging 3 hoặc cơ chế chống gọi trùng theo khoá trang sẽ chặn yêu cầu thừa khi trang đang tải.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao phân trang theo số thứ tự (offset) gây lặp hoặc sót mục khi dữ liệu thêm xoá liên tục.
- [ ] Trình bày được cách phân trang bằng con trỏ (cursor) neo vào mã mục cuối và đánh đổi không nhảy trang bất kỳ được.
- [ ] Phân biệt được vai trò của `PagingSource` và `RemoteMediator` trong Paging 3.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
