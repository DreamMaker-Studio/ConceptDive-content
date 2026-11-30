---
id: system-design-sync-conflict-resolution
title: Giải xung đột khi đồng bộ
domain: system design
tags: [system-design, offline-sync, conflict-resolution, lww]
collections: [system-design]
related: [system-design-optimistic-vs-pessimistic-locking, system-design-event-ordering-and-clocks, architecture-offline-first-repository]
created: 2026-11-30
sources:
  - Build an offline-first app — Android Developers | https://developer.android.com/topic/architecture/data-layer/offline-first
  - Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007) | https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf
diagrams: [[Cơ chế|sync-conflict-resolution.png|Ba chiến lược giải xung đột khi bản offline lệch bản máy chủ: ghi sau thắng, gộp từng trường, và để ứng dụng tự gộp], [Bẫy & ranh giới|sync-conflict-resolution-traps.png|Luồng sai dùng LWW gây mất dữ liệu âm thầm đặt cạnh luồng đúng lưu bản base để gộp từng trường]]
---

## Bản 30 giây
Khi điện thoại mất mạng, người dùng vẫn sửa ghi chú ở máy trong lúc máy khác sửa cùng ghi chú trên máy chủ. Lúc có mạng lại, hai bản đã rẽ nhánh và không thể ghi đè mù quáng. Giải xung đột là chọn luật phân xử rõ ràng: bản sau thắng, gộp từng trường, hay để ứng dụng tự gộp.

## Cần biết trước
- system-design-optimistic-vs-pessimistic-locking
- architecture-offline-first-repository

## Vấn đề buộc nó ra đời
Trong app cho phép ghi lúc mất mạng, bạn không thể chặn người dùng chờ máy chủ xác nhận. Năm 2007, bài báo *Dynamo* của Amazon chỉ ra: muốn luôn nhận lệnh ghi khi mạng chia cắt, dữ liệu chắc chắn sẽ rẽ nhánh.

Nếu dùng luật "bản tới sau đè bản trước", thêm hàng trên điện thoại sẽ vô tình xoá món vừa thêm trên máy tính. Vì vậy, Dynamo đẩy việc giải xung đột lên tầng ứng dụng để gộp hai giỏ hàng thay vì vứt bỏ một bên.

## Nó thực sự là cái gì
Giải xung đột KHÔNG phải là cố ngăn hai bản ghi rẽ nhánh. Thực chất, nó là hàm quy tắc nhận bản gốc (*base*), bản máy (*local*) và bản máy chủ (*remote*) để ra một kết quả.

Tài liệu Offline-First của Android nhấn mạnh mọi chiến lược đều cần đánh số phiên bản (*versioning*) để phát hiện lệch pha. Tuỳ loại dữ liệu, bạn chọn *Last Write Wins* (ghi sau thắng), gộp từng trường (*field-level merge*), hay để người dùng chọn.

## Cơ chế
Khi nhận báo lệch phiên bản từ [khoá lạc quan](concept:system-design-optimistic-vs-pessimistic-locking), app tải bản `remote` về đối chiếu với bản `local`. Với *Last Write Wins*, máy chủ so mốc thời gian rồi giữ lại một bản và bỏ bản kia.

Với gộp từng trường, app so từng thuộc tính với `base`: máy A đổi tiêu đề, máy B đổi nội dung thì ghép an toàn. Nếu cả hai sửa cùng một trường, app tạo bản sao xung đột hoặc hỏi người dùng.

## Đánh đổi
*Last Write Wins* dễ viết và không làm phiền người dùng, nhưng dễ làm mất dữ liệu âm thầm. So sánh bằng giờ điện thoại cũng rất dễ sai do [đồng hồ lệch](concept:system-design-event-ordering-and-clocks).

Gộp từng trường hoặc gộp theo nghiệp vụ (như hợp nhất giỏ hàng) giữ được công sức người dùng. Đổi lại, bạn phải lưu thêm bản `base` trên máy, tốn dung lượng và tăng độ phức tạp kiểm thử.

## Nguyên lý gốc
Không có thuật toán gộp chung cho mọi dữ liệu; luật giải xung đột phải đi từ ý nghĩa nghiệp vụ.

## Key insight
> Chiến lược ghi sau thắng không giải quyết xung đột, mà chỉ hợp thức hoá việc xoá âm thầm một thay đổi.

## Ví von
Hai nhân viên cùng sửa một bản hợp đồng phô-tô. Ghi sau thắng là xé tờ nộp trước; gộp từng trường là chép điều khoản mỗi người sửa vào tờ mới.

## Khuôn mẫu chuẩn
```kotlin
fun mergeNote(base: Note, local: Note, remote: Note): Note {
    val title = if (local.title != base.title) local.title else remote.title
    val body = if (local.body != base.body) local.body else remote.body
    return remote.copy(title = title, body = body)
}
```

## Bẫy & ranh giới
Gộp từng trường buộc bạn lưu thêm bản `base` trong Room cho mỗi mục chờ đồng bộ, làm phình cơ sở dữ liệu máy. Không dùng *Last Write Wins* cho giỏ hàng hay ghi chú dài, vì người dùng sẽ mất dữ liệu mà không có cảnh báo. Triệu chứng khi làm sai là dữ liệu vừa sửa quay về bản cũ hoặc sinh ra bản ghi trùng lặp sau đồng bộ.

## Câu hỏi thực chiến
**Hỏi:** Có 2 thiết bị cùng gửi thay đổi lên cùng một bản ghi lúc offline rồi mới có mạng thì sao?
Máy có mạng trước đẩy lên thành công và tăng phiên bản trên máy chủ. Máy có mạng sau nhận lỗi xung đột, tải bản mới về rồi gộp từng trường hoặc hỏi người dùng.

**Hỏi:** Dùng giờ trên điện thoại để quyết định bản nào ghi sau trong Last Write Wins có ổn không?
Không, vì người dùng có thể chỉnh sai giờ máy hoặc đồng hồ bị lệch vài phút so với máy chủ. Nếu dùng LWW, hãy để máy chủ gắn mốc thời gian lúc nhận yêu cầu.

**Hỏi:** Khi nào thì Last Write Wins lại là lựa chọn hợp lý?
Khi dữ liệu chỉ mang tính trạng thái hiện tại, như vị trí GPS cuối cùng hoặc cài đặt giao diện tối. Mất trạng thái cũ hơn vài giây lúc này không gây hại cho người dùng.

**Hỏi:** Gộp từng trường có xử lý được mọi xung đột không?
Không, nó chỉ tự gộp được khi hai máy sửa hai trường khác nhau. Nếu cả hai sửa đúng một trường tiêu đề, bạn vẫn phải chọn một bên thắng hoặc cho người dùng tự ghép.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao hệ thống offline-first bắt buộc phải đối mặt với dữ liệu rẽ nhánh.
- [ ] So sánh được ba cách giải xung đột: Last Write Wins, gộp từng trường và gộp theo nghiệp vụ.
- [ ] Nêu được rủi ro mất dữ liệu âm thầm của LWW và lý do không tin giờ trên điện thoại.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
