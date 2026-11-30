---
id: system-design-resumable-upload
title: Tải file lớn theo từng phần
domain: system design
tags: [system-design, upload, network, mobile, resilience]
collections: [system-design]
related: [system-design-retry-backoff-jitter, system-design-idempotency-key, system-design-offline-outbox-queue, system-design-case-file-storage]
created: 2026-11-30
sources:
  - tus Resumable Upload Protocol 1.0.0 | https://tus.io/protocols/resumable-upload
  - Resumable uploads — Google Cloud Storage | https://cloud.google.com/storage/docs/resumable-uploads
diagrams: [[Cơ chế|resumable-upload-flow.png|Quy trình tạo phiên tải lên, gửi từng mảnh theo offset và hỏi lại vị trí byte khi rớt mạng], [Bẫy & ranh giới|resumable-upload-offset-conflict.png|So sánh gửi mảnh có kiểm tra offset và gửi mù gây lệch dữ liệu hoặc lỗi 409 Conflict]]
---

## Bản 30 giây
Gửi nguyên video vài trăm megabyte qua một yêu cầu duy nhất sẽ mất trắng nếu rớt mạng. Giải pháp là cắt file thành nhiều mảnh và đánh dấu vị trí byte trên máy chủ. Khi có mạng lại, app hỏi máy chủ đã lưu tới đâu rồi gửi tiếp.

## Cần biết trước
- system-design-retry-backoff-jitter
- system-design-idempotency-key

## Vấn đề buộc nó ra đời
Trước đây, tải file trên mobile chủ yếu dùng một yêu cầu HTTP POST duy nhất. Nếu kết nối đứt khi file đã lên được 95%, người dùng phải gửi lại từ đầu.

Năm 2013, Transloadit khởi xướng giao thức mở tus và chốt bản 1.0.0 vào năm 2016. Google Cloud Storage cũng dùng mã 308 Resume Incomplete để ghi nhận từng dải byte đã lưu.

Cả hai đều xem tiến trình tải lên là tài nguyên có trạng thái bền vững thay vì kết nối tạm.

## Nó thực sự là cái gì
Tải lên nối tiếp KHÔNG phải là cắt file rồi gửi song song mù quáng nhiều yêu cầu độc lập. Thực chất, nó là máy trạng thái giữ phiên (session) trên máy chủ với con trỏ byte `Upload-Offset`.

Mỗi mảnh gửi đi đều mang vị trí bắt đầu dự kiến để máy chủ đối chiếu. Nhờ đó, app không bao giờ ghi đè hay bỏ sót byte khi rớt mạng.

## Cơ chế
Bước một, app gọi POST kèm tổng dung lượng để tạo phiên và nhận đường dẫn phiên. Bước hai, app gửi từng mảnh (1 đến 8 MB) bằng PATCH kèm `Upload-Offset` hoặc PUT kèm `Content-Range`. Bước ba, nếu rớt mạng, app dùng [thử lại có backoff](concept:system-design-retry-backoff-jitter) rồi gọi HEAD hỏi `Upload-Offset` thật. Bước bốn, app gửi tiếp từ byte đó, kèm [idempotency key](concept:system-design-idempotency-key) khi tạo phiên cho [app lưu trữ file](concept:system-design-case-file-storage).

## Đánh đổi
Chia mảnh giúp chịu lỗi mạng tốt, tiết kiệm băng thông và dễ chạy nền qua [hàng đợi gửi khi offline](concept:system-design-offline-outbox-queue). Đổi lại, máy chủ phải giữ trạng thái phiên, dọn rác phiên quá hạn và chịu thêm tiêu đề HTTP.

## Nguyên lý gốc
Lưu điểm kiểm tra (checkpointing): chia việc dài thành bước nhỏ có trạng thái bền vững để giảm thiệt hại khi lỗi.

## Key insight
> Cốt lõi của tải lên nối tiếp không phải cắt file, mà là hỏi lại máy chủ vị trí byte trước khi gửi tiếp.

## Ví von
Gửi cả file một lần giống đọc thuộc bài diễn văn dài: vấp một chữ là phải đọc lại từ đầu. Tải từng phần giống ghi âm theo đoạn để nối tiếp ngay chỗ dừng.

## Khuôn mẫu chuẩn
```kotlin
suspend fun uploadChunk(sessionUrl: String, file: RandomAccessFile, offset: Long, size: Int): Long {
    val buffer = ByteArray(size)
    file.seek(offset)
    val bytesRead = file.read(buffer)
    val response = api.patchChunk(
        url = sessionUrl,
        offset = offset,
        body = buffer.toRequestBody(contentType, 0, bytesRead)
    )
    return response.headers()["Upload-Offset"]?.toLong() ?: (offset + bytesRead)
}
```

## Bẫy & ranh giới
Mảnh quá nhỏ làm tốn nhiều vòng mạng và hao pin; mảnh quá lớn dễ mất nhiều công khi rớt sóng. Không dùng cho file nhỏ dưới vài trăm kilobyte vì thừa một vòng POST tạo phiên. Triệu chứng làm sai là gửi lại mảnh cũ mà không hỏi offset, gây lỗi 409 Conflict hoặc hỏng file.

## Câu hỏi thực chiến
**Hỏi:** Chọn kích thước mỗi mảnh (chunk size) bao nhiêu là hợp lý trên mobile?
Tuỳ chất lượng mạng, thường từ 256 KB đến 8 MB. Mạng di động yếu nên chọn mảnh 256 KB đến 1 MB để giảm phần gửi lại.

**Hỏi:** Nếu người dùng tắt hẳn app giữa lúc tải lên thì có tải tiếp được không?
Có, nếu app lưu đường dẫn phiên và đường dẫn file vào cơ sở dữ liệu cục bộ. Khi mở lại hoặc chạy nền, app gọi HEAD để lấy offset mới nhất.

**Hỏi:** Làm sao đảm bảo file ghép xong trên máy chủ không bị hỏng byte?
Tính mã băm (checksum như SHA-256) của mảnh hoặc cả file rồi gửi qua header `Upload-Checksum`. Máy chủ kiểm tra khớp mã băm trước khi xác nhận xong.

**Hỏi:** Nếu người dùng bỏ dở việc tải lên và không bao giờ mở app nữa thì sao?
Máy chủ gắn thời hạn hết hạn (TTL) cho mỗi phiên tải lên. Quá hạn đó, tác vụ nền sẽ xoá các mảnh tạm để giải phóng đĩa.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được 3 bước: tạo phiên (POST), gửi mảnh kèm offset (PATCH/PUT), và hỏi lại vị trí khi đứt mạng (HEAD).
- [ ] Nêu được lý do phải đối chiếu `Upload-Offset` trên máy chủ thay vì tin bộ đếm máy khách.
- [ ] Chỉ ra được đánh đổi khi chọn kích thước mảnh quá nhỏ hoặc quá lớn.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
