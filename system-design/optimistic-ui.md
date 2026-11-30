---
id: system-design-optimistic-ui
title: Optimistic UI
domain: system design
tags: [system-design, mobile-ux, optimistic-ui, state-management]
collections: [system-design]
related: [system-design-offline-outbox-queue, system-design-retry-backoff-jitter, architecture-state-vs-event]
created: 2026-11-30
sources:
  - Response Times: The 3 Important Limits — Jakob Nielsen (1993) | https://www.nngroup.com/articles/response-times-3-important-limits/
  - Build an offline-first app — Android Developers | https://developer.android.com/topic/architecture/data-layer/offline-first
diagrams: [[Cơ chế|optimistic-ui-rollback.png|Giao diện đổi ngay lập tức khi bấm, gửi mạng chạy ngầm và hoàn tác về trạng thái cũ nếu máy chủ từ chối], [Bẫy & ranh giới|optimistic-ui-traps.png|So sánh thao tác cấm dùng Optimistic UI như thanh toán với thao tác phù hợp như thả tim kèm debounce]]
---

## Bản 30 giây
Khi bấm thả tim trên mạng 3G chậm mà phải chờ vòng xoay 2 giây, app sẽ có cảm giác rất đơ. Optimistic UI (giao diện lạc quan) đổi màu nút tim ngay khi ngón tay vừa chạm. Nếu yêu cầu chạy ngầm bị máy chủ từ chối, app mới trả nút về trạng thái cũ và báo nhẹ cho bạn.

## Cần biết trước
- system-design-retry-backoff-jitter
- architecture-state-vs-event

## Vấn đề buộc nó ra đời
Năm 1993, Jakob Nielsen công bố 3 ngưỡng phản hồi của con người. Mốc 0.1 giây là tức thì, 1 giây ngắt mạch suy nghĩ, còn 10 giây làm mất tập trung.

Trên mạng di động, một vòng gọi API thường mất 300ms đến vài giây, vượt xa ngưỡng 0.1 giây. Cách làm cũ là khoá nút và hiện vòng xoay chờ máy chủ xác nhận, khiến mọi thao tác nhỏ đều nặng nề.

## Nó thực sự là cái gì
Optimistic UI không phải lừa người dùng rằng dữ liệu đã lên máy chủ trong khi chưa. Thực chất, nó là chiến lược quản lý trạng thái hai pha. App ghi trước trạng thái dự đoán để màn hình vẽ ngay, đồng thời giữ ảnh chụp cũ (*snapshot*) để hoàn tác (*rollback*) khi lỗi.

## Cơ chế
Khi người dùng bấm nút, `ViewModel` lưu giá trị cũ rồi cập nhật ngay `StateFlow` sang trạng thái mới. Giao diện vẽ lại trong dưới 16ms nên người dùng thấy mượt tức thì. Song song đó, yêu cầu mạng gửi ngầm kèm [thử lại kèm backoff](concept:system-design-retry-backoff-jitter) nếu rớt mạng thoáng qua. Nếu máy chủ từ chối, app khôi phục ảnh chụp cũ và phát một sự kiện báo lỗi.

## Đánh đổi
Bạn đạt phản hồi dưới 0.1 giây đúng ngưỡng tức thì của Nielsen, giúp app mượt kể cả khi sóng yếu. Đổi lại, code quản lý trạng thái phức tạp hơn vì phải lo hoàn tác và xử lý bấm liên tục. Nếu mạng lỗi thường xuyên, cảnh nút bật xong tự tắt lại sẽ gây khó chịu.

## Nguyên lý gốc
Tách cảm nhận tức thì của người dùng khỏi độ trễ vật lý của đường truyền mạng. Khi tỷ lệ thành công trên 99%, tối ưu cho nhánh thành công sẽ cho trải nghiệm vượt trội.

## Key insight
> Optimistic UI không bỏ qua xác nhận của máy chủ, mà chỉ đổi thứ tự: vẽ kết quả trước và sẵn sàng hoàn tác sau.

## Ví von
Giống bạn tự ghi vào sổ tay rằng mình đã mượn sách xong, thay vì đứng đợi thủ thư nhập máy tính chậm. Chỉ khi thủ thư gọi báo sách không được mượn, bạn mới gạch dòng đó đi.

## Khuôn mẫu chuẩn
```kotlin
fun toggleLike(postId: String) = viewModelScope.launch {
    val previous = _uiState.value
    _uiState.update { it.copy(isLiked = !it.isLiked) }
    runCatching { api.setLike(postId, !previous.isLiked) }
        .onFailure {
            _uiState.value = previous
            _events.emit(UiEvent.ShowError("Không lưu được, thử lại sau"))
        }
}
```

## Bẫy & ranh giới
Cấm dùng Optimistic UI cho thao tác không thể đảo ngược hoặc nhạy cảm như chuyển tiền, thanh toán hay xoá tài khoản. Người dùng thấy báo "Chuyển tiền thành công" rồi 3 giây sau hoàn tác thành lỗi sẽ mất hết niềm tin. Ngoài ra, bấm thích rồi bỏ thích liên tục có thể làm hai phản hồi về sai thứ tự gây nhấp nháy (*race condition*).

## Câu hỏi thực chiến
**Hỏi:** Mạng không ổn định thì làm gì để người dùng vẫn thấy mượt?
Kết hợp Optimistic UI với [hàng đợi gửi khi offline](concept:system-design-offline-outbox-queue). Bạn đổi giao diện ngay trên máy và cất thao tác vào cơ sở dữ liệu cục bộ để gửi ngầm khi có sóng.

**Hỏi:** Có nên dùng Optimistic UI cho nút "Thanh toán" không?
Không. Thanh toán có thể bị ngân hàng từ chối vì hết số dư hoặc lỗi bảo mật. Hãy hiện trạng thái "Đang xử lý" rõ ràng cho tới khi máy chủ xác nhận.

**Hỏi:** Người dùng bấm thả tim rồi bỏ tim ngay khi mạng chậm, làm sao tránh trạng thái nhảy loạn?
Huỷ yêu cầu mạng cũ trước khi gửi yêu cầu mới, hoặc dùng `debounce` (chờ ngừng bấm 300ms rồi mới gửi trạng thái cuối). Cách này tránh phản hồi cũ ghi đè trạng thái mới.

**Hỏi:** Khi hoàn tác trạng thái cũ, có cần báo cho người dùng biết không?
Có. Nếu nút tự đổi lại mà không giải thích, người dùng sẽ tưởng app bị lỗi hiển thị. Hãy hiện một thanh `Snackbar` ngắn kèm nút thử lại.

## Ý bắt buộc khi giải thích lại
- [ ] Nêu được 3 ngưỡng thời gian phản hồi 0.1s, 1s, 10s của Jakob Nielsen (1993) làm cơ sở cho Optimistic UI.
- [ ] Giải thích được cơ chế hai pha: cập nhật trạng thái trước, giữ ảnh chụp cũ để hoàn tác khi máy chủ từ chối.
- [ ] Phân biệt được thao tác phù hợp (thả tim, đánh dấu công việc) và thao tác cấm dùng (thanh toán, xoá tài khoản).
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
