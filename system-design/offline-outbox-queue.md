---
id: system-design-offline-outbox-queue
title: Hàng đợi gửi khi offline
domain: system design
tags: [system-design, offline-first, outbox, workmanager, persistence]
collections: [system-design]
related: [system-design-optimistic-ui, system-design-idempotency-key, system-design-outbox-and-saga, android-workmanager]
created: 2026-11-30
sources:
  - Pattern: Transactional outbox — Chris Richardson (microservices.io) | https://microservices.io/patterns/data/transactional-outbox.html
  - Build an offline-first app — Android Developers | https://developer.android.com/topic/architecture/data-layer/offline-first
  - Guide to background work — Android Developers | https://developer.android.com/develop/background-work/background-tasks/persistent
diagrams: [[Cơ chế|offline-outbox-queue-flow.png|Thao tác được ghi vào bảng outbox trong cùng giao dịch Room rồi WorkManager đẩy dần lên máy chủ khi có mạng], [Bẫy & ranh giới|offline-outbox-queue-traps.png|So sánh bẫy thiếu idempotency key và lỗi 400 tắc hàng đợi với cách gắn mã duy nhất và đánh dấu FAILED]]
---

## Bản 30 giây
Khi bạn soạn ghi chú trong thang máy mất sóng rồi đóng app, dữ liệu chỉ giữ trong RAM sẽ mất sạch. Hàng đợi gửi khi offline (*offline outbox queue*) lưu thao tác thành một dòng trong cơ sở dữ liệu máy trước. Khi có sóng lại, tác vụ nền sẽ lần lượt đẩy hàng đợi đó lên máy chủ.

## Cần biết trước
- android-workmanager
- architecture-offline-first-repository

## Vấn đề buộc nó ra đời
Chris Richardson (microservices.io) mô tả bài toán [ghi kép](concept:system-design-outbox-and-saga) (*dual-write*): app vừa phải lưu vào máy, vừa phải gửi qua mạng. Nếu lưu xong vào máy rồi sập nguồn trước khi gửi mạng, dữ liệu máy và máy chủ sẽ lệch nhau vĩnh viễn.

Trên Android, tình huống này xảy ra hàng ngày khi vào hầm xe hoặc bị hệ điều hành thu hồi tiến trình. Tài liệu Offline-First của Android khuyên dùng bảng hàng đợi cục bộ cùng [WorkManager](concept:android-workmanager) để không làm rơi thao tác ghi.

## Nó thực sự là cái gì
Hàng đợi outbox trên mobile không phải một `MutableList` nằm trong `ViewModel`. Thực chất, nó là bảng bền vững trong SQLite (Room) được ghi **trong cùng một giao dịch** (*database transaction*) với dữ liệu chính. Nhờ tính nguyên tử, dữ liệu hiển thị và lệnh chờ gửi hoặc cùng được lưu, hoặc cùng không tồn tại.

## Cơ chế
Khi người dùng bấm lưu, `Repository` mở giao dịch Room cập nhật bảng chính cho [Optimistic UI](concept:system-design-optimistic-ui) và chèn một dòng vào `outbox`. Sau đó, app gọi `WorkManager.enqueueUniqueWork` với điều kiện có mạng (`NetworkType.CONNECTED`). Khi có sóng, `Worker` đọc từng dòng `PENDING` theo thứ tự tạo, gọi API rồi xoá dòng đó khi thành công. Nếu mạng rớt giữa chừng, `Worker` trả `Result.retry()` để hệ điều hành tự thử lại.

## Đánh đổi
App hoạt động liền mạch khi mất mạng và bảo toàn dữ liệu qua cả lúc tắt máy. Đổi lại, bạn phải quản lý thêm bảng `outbox` và xử lý thứ tự gửi phụ thuộc nhau. Bạn cũng phải giải quyết xung đột nếu dữ liệu trên máy chủ đã đổi lúc máy bạn offline.

## Nguyên lý gốc
Biến lời gọi mạng mong manh thành bản ghi bền vững trên đĩa trước khi truyền đi. Tách rời thời điểm người dùng ra lệnh khỏi thời điểm mạng sẵn sàng thực thi.

## Key insight
> Hàng đợi offline chỉ thật sự an toàn khi lệnh chờ gửi được ghi trong cùng một giao dịch SQLite với dữ liệu hiển thị.

## Ví von
Giống hộp thư đi (*Outbox*) của ứng dụng email trên máy bay. Bạn cứ viết và bấm gửi bình thường, thư nằm yên trong hộp thư đi. Lúc máy bay hạ cánh và mở mạng, điện thoại tự đẩy từng bức thư đi.

## Khuôn mẫu chuẩn
```kotlin
@Transaction
suspend fun saveNoteOffline(note: NoteEntity) {
    noteDao.upsert(note)
    outboxDao.insert(
        OutboxEntity(id = UUID.randomUUID().toString(), payload = note.toJson())
    )
    workManager.enqueueUniqueWork(
        "sync_outbox", ExistingWorkPolicy.APPEND_OR_REPLACE, syncRequest
    )
}
```

## Bẫy & ranh giới
Nếu mạng đứt lúc máy chủ vừa xử lý xong, `Worker` gửi lại sẽ tạo trùng; mỗi dòng `outbox` cần gắn [idempotency key](concept:system-design-idempotency-key). Bẫy thứ hai là một dòng lỗi vĩnh viễn (như HTTP 400) nằm đầu hàng đợi làm tắc mọi dòng sau (*head-of-line blocking*). Triệu chứng là hàng đợi phình to không giảm, pin tụt nhanh vì `Worker` thử lại vô ích liên tục.

## Câu hỏi thực chiến
**Hỏi:** Tại sao phải ghi bảng dữ liệu chính và bảng `outbox` trong cùng một `@Transaction`?
Để tránh lỗi ghi kép. Nếu app tắt giữa hai lệnh ghi rời nhau, người dùng thấy đã lưu trên máy nhưng lệnh không bao giờ lên máy chủ.

**Hỏi:** Nếu dòng đầu tiên trong hàng đợi bị máy chủ trả lỗi 400 thì có nên thử lại mãi không?
Không. Lỗi 400 là lỗi dữ liệu không thể tự khỏi, nên bạn phải đánh dấu dòng đó là `FAILED` và bỏ qua. Làm vậy giúp các dòng hợp lệ phía sau không bị tắc.

**Hỏi:** Người dùng tạo ghi chú lúc offline rồi sửa 3 lần trước khi có mạng thì gửi mấy lần?
Tuỳ cách thiết kế hàng đợi. Cách đơn giản là gửi lần lượt cả 4 lệnh theo thứ tự tạo. Cách tối ưu hơn là gộp các lệnh sửa cùng một mục thành một lệnh mới nhất.

**Hỏi:** Có nên dùng `outbox` cho thao tác chuyển tiền ngân hàng không?
Không nên tự gửi ngầm sau nhiều giờ. Khi mất mạng lúc chuyển tiền, người dùng cần biết rõ giao dịch chưa đi chứ không muốn 3 tiếng sau tiền tự trừ.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được bài toán ghi kép (dual-write) và lý do phải ghi bảng nghiệp vụ cùng bảng outbox trong một giao dịch SQLite.
- [ ] Trình bày được luồng phối hợp giữa bảng outbox trong Room và `WorkManager` khi có mạng trở lại.
- [ ] Nêu được hai bẫy lớn: thiếu idempotency key gây trùng dữ liệu và lỗi 400 làm tắc đầu hàng đợi.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
