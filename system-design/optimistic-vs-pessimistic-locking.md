---
id: system-design-optimistic-vs-pessimistic-locking
title: Khoá lạc quan và khoá bi quan
domain: system design
tags: [system-design, concurrency, locking, http-etag]
collections: [system-design]
related: [system-design-sync-conflict-resolution, system-design-http-caching, jvm-race-condition-memory-model]
created: 2026-11-30
sources:
  - Optimistic Offline Lock — Martin Fowler | https://martinfowler.com/eaaCatalog/optimisticOfflineLock.html
  - Pessimistic Offline Lock — Martin Fowler | https://martinfowler.com/eaaCatalog/pessimisticOfflineLock.html
  - If-Match header — MDN | https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/If-Match
  - RFC 9110 HTTP Semantics (412 Precondition Failed) | https://www.rfc-editor.org/rfc/rfc9110
diagrams: [[Cơ chế|optimistic-vs-pessimistic-locking.png|Hai máy cùng tải bản ghi v1; máy A lưu thành công lên v2, máy B gửi If-Match v1 bị chặn bằng mã 412], [Đánh đổi|optimistic-vs-pessimistic-locking-tradeoff.png|So sánh lợi ích và cái giá phải trả của khoá lạc quan và khoá bi quan trên mobile]]
---

## Bản 30 giây
Hai điện thoại cùng sửa một bản ghi sẽ khiến người lưu sau đè mất phần sửa của người trước. Khoá bi quan chặn ngay từ đầu để chỉ một máy được sửa. Khoá lạc quan cho sửa tự do, rồi kiểm tra số phiên bản lúc lưu để chặn ghi đè âm thầm.

## Cần biết trước
- jvm-race-condition-memory-model

## Vấn đề buộc nó ra đời
Trong app thực tế, người dùng thường mở một bản ghi rồi mất nhiều phút nhập liệu trước khi bấm lưu. Năm 2002, Martin Fowler và David Rice chỉ ra trong *Patterns of Enterprise Application Architecture* rằng giữ khoá suốt lúc đó sẽ gây nghẽn.

Nếu bỏ khoá hoàn toàn, hai người cùng mở một đơn hàng rồi bấm lưu sẽ gây lỗi mất cập nhật (*lost update*). Bản lưu sau âm thầm đè lên bản lưu trước mà không ai hay biết. Để giải quyết trên HTTP, chuẩn RFC 9110 quy định tiêu đề `If-Match` và mã lỗi `412 Precondition Failed`.

## Nó thực sự là cái gì
Khoá lạc quan KHÔNG giữ quyền khoá tài nguyên trên máy chủ. Thực chất, nó kiểm tra số phiên bản hoặc `ETag` (mã phiên bản tài nguyên) lúc ghi để quyết định có cho lưu không.

Ngược lại, khoá bi quan cấp quyền độc quyền (*exclusive lock*) trước khi bạn bắt đầu sửa. Mọi yêu cầu sửa khác đều bị chặn hoặc đứng chờ cho tới khi khoá được nhả.

## Cơ chế
Máy A và máy B cùng tải bản ghi phiên bản `v1` kèm `ETag: "v1"`. Máy A sửa xong trước, gửi lệnh `PUT` kèm `If-Match: "v1"`, máy chủ thấy khớp nên lưu và tăng lên `v2`.

Vài giây sau, máy B gửi `PUT` với `If-Match: "v1"`, máy chủ so thấy lệch nên trả mã `412 Precondition Failed`. Lúc này máy B tải lại `v2` và chuyển sang bước [giải xung đột](concept:system-design-sync-conflict-resolution).

## Đánh đổi
Khoá lạc quan cho phép nhiều người đọc và sửa cùng lúc, rất hợp với app mobile mạng chập chờn. Cái giá phải trả là người lưu sau có thể bị từ chối ở phút chót và phải gộp lại dữ liệu.

Khoá bi quan đảm bảo đã vào sửa là chắc chắn lưu được, tránh công cốc khi tranh chấp cao. Đổi lại, nếu một máy giữ khoá rồi tắt app, người khác bị chặn tới khi khoá hết hạn (*timeout*).

## Nguyên lý gốc
Phát hiện xung đột ở bước ghi rẻ hơn việc chặn mọi người ở bước đọc, miễn là xác suất đụng độ thấp.

## Key insight
> Khoá lạc quan không ngăn hai máy cùng sửa, mà chặn bản cũ âm thầm ghi đè bản mới hơn.

## Ví von
Khoá bi quan giống như vào phòng họp rồi chốt cửa để người khác đứng ngoài đợi. Khoá lạc quan giống như hai người phô-tô tài liệu về sửa, lúc nộp thư ký kiểm tra xem bản gốc đã đổi chưa.

## Khuôn mẫu chuẩn
```kotlin
suspend fun updateNote(id: String, body: NoteBody, etag: String): UpdateResult {
    val response = noteApi.putNote(id = id, ifMatch = etag, body = body)
    return when (response.code()) {
        200 -> UpdateResult.Saved(response.headers()["ETag"].orEmpty())
        412 -> UpdateResult.Conflict
        else -> UpdateResult.Error(response.code())
    }
}
```

## Bẫy & ranh giới
Khoá bi quan trên mobile làm nghẽn hàng đợi máy chủ khi điện thoại mất sóng giữa chừng mà chưa kịp nhả khoá. Không dùng khoá lạc quan cho tồn kho hay số dư ví tranh chấp cao, vì lỗi `412` sẽ làm app thử lại liên tục. Nếu quên gửi `If-Match`, triệu chứng là mất dữ liệu âm thầm (*lost update*) mà không có crash log nào.

## Câu hỏi thực chiến
**Hỏi:** Có 2 thiết bị cùng gửi thay đổi lên cùng một bản ghi cùng lúc thì sao?
Tuỳ chiến lược khoá trên máy chủ. Với khoá lạc quan, máy tới trước nâng bản ghi lên `v2`, máy tới sau gửi `If-Match: "v1"` nhận mã `412`. App máy sau phải tải `v2` về rồi gộp hoặc hỏi người dùng.

**Hỏi:** Khi nhận mã 412, app có nên tự bỏ header If-Match rồi gửi lại luôn không?
Không, làm vậy là tự phá khoá lạc quan và gây mất cập nhật. Bạn phải tải bản mới nhất về, đối chiếu khác biệt rồi mới gửi lại kèm `ETag` mới.

**Hỏi:** Tại sao app mobile ít dùng khoá bi quan trực tiếp từ client?
Vì điện thoại dễ mất sóng, hết pin hoặc bị người dùng vuốt tắt app đột ngột. Nếu client không kịp nhả khoá, bản ghi bị treo cứng tới khi máy chủ tự hết hạn.

**Hỏi:** Dùng khoá lạc quan có cần giữ kết nối mạng liên tục lúc người dùng đang gõ không?
Không, bạn chỉ cần lưu lại chuỗi `ETag` hoặc số `version` lúc tải dữ liệu về. Người dùng có thể tắt mạng gõ cả tiếng rồi lúc có mạng mới gửi kèm `ETag` đó.

## Ý bắt buộc khi giải thích lại
- [ ] Phân biệt được cách khoá bi quan chặn từ đầu và khoá lạc quan kiểm tra phiên bản lúc ghi.
- [ ] Mô tả được luồng `ETag`, `If-Match` và mã `412 Precondition Failed` khi hai máy cùng sửa.
- [ ] Nêu được vì sao mobile ưu tiên khoá lạc quan và khi nào phải dùng khoá bi quan.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
