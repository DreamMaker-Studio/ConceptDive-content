---
id: system-design-case-file-storage
title: Thiết kế app lưu trữ file kiểu Drive
domain: system design
tags: [system-design, case-study, file-storage, sync, upload]
collections: [system-design, interview-fundamental]
related: [system-design-resumable-upload, system-design-sync-conflict-resolution, system-design-offline-outbox-queue, system-design-case-video-streaming]
created: 2026-11-30
sources:
  - Rewriting the heart of our sync engine — Dropbox Tech Blog | https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine
  - Upload file data — Google Drive API | https://developers.google.com/workspace/drive/api/guides/manage-uploads
  - Retrieve changes — Google Drive API | https://developers.google.com/workspace/drive/api/guides/manage-changes
diagrams: [[Cơ chế|case-file-storage-arch.png|Kiến trúc app lưu trữ file gồm UI, Repository, Room, WorkManager và lớp tải theo từng phần], [Cơ chế|case-file-storage-upload-seq.png|Trình tự tải file lớn bị rớt mạng giữa chừng rồi hỏi offset và gửi tiếp], [Đánh đổi|case-file-storage-three-trees.png|Mô hình ba cây Local, Synced và Remote giúp phát hiện chính xác hướng sửa và xung đột]]
---

## Bản 30 giây
Đề bài yêu cầu thiết kế app lưu trữ đám mây kiểu Google Drive trên di động. Ba thách thức lớn là tải file hàng trăm megabyte qua mạng yếu, đồng bộ nhiều máy, và xử lý xung đột sửa file. Lời giải ghép hàng đợi cục bộ, tải tiếp theo phần và đồng bộ theo con trỏ.

## Cần biết trước
- system-design-resumable-upload
- system-design-sync-conflict-resolution
- system-design-offline-outbox-queue
- system-design-mobile-interview-framework

## Vấn đề buộc nó ra đời
Quản lý file đám mây ngoài đời thật phức tạp hơn nhiều so với hai API tải lên và tải xuống. Nếu điện thoại đổi tên thư mục lúc mất mạng, còn máy tính xoá file bên trong, hệ thống đồng bộ đơn giản dễ kẹt.

Năm 2020, Sujay Jayakar công bố hành trình 4 năm Dropbox viết lại lõi đồng bộ Nucleus bằng Rust. Bản cũ hỏng vì chỉ so sánh trực tiếp đĩa cục bộ với máy chủ mà thiếu mốc đối chiếu chung. Tương tự, Google Drive API bắt tải file lớn theo khối bội số 256 KiB và dùng `changes.list` kèm `startPageToken` để đồng bộ dần.

## Nó thực sự là cái gì
App lưu trữ file KHÔNG phải trình duyệt thư mục gắn nút tải lên. Thực chất, nó tách hai luồng độc lập: đồng bộ siêu dữ liệu (tên, thư mục, phiên bản) và vận chuyển khối byte nhị phân.

## Cơ chế
Theo [khung trả lời phỏng vấn](concept:system-design-mobile-interview-framework), ta chốt phạm vi: duyệt thư mục, tải file lớn, xem offline và đồng bộ đa máy. UI đọc từ Room làm nguồn chân lý; mọi lệnh sửa hay tải lên đều vào [hàng đợi gửi khi offline](concept:system-design-offline-outbox-queue) chạy bằng WorkManager. Với file lớn, lớp mạng dùng [tải file theo từng phần](concept:system-design-resumable-upload): lấy `sessionUri`, gửi từng khối kèm `Content-Range`, rồi hỏi lại byte khi đứt mạng. Khi kéo thay đổi, app gửi `startPageToken` lên `GET /changes` rồi áp dụng [giải xung đột khi đồng bộ](concept:system-design-sync-conflict-resolution) theo `revision`.

## Đánh đổi
Chia khối tính mã băm (chunk hashing) tiết kiệm băng thông khi sửa ít trong file lớn, nhưng tốn CPU và pin. Trên di động, nên chỉ chia khối cố định khi tải lên và tải nguyên file khi đọc. Khi hai máy cùng sửa một file, giữ thêm bản sao xung đột giúp không mất dữ liệu. Đổi lại, người dùng phải tự kiểm tra và xoá bản thừa.

## Key insight
> Luồng đồng bộ cây thư mục phải tách khỏi luồng tải byte file, nếu không một file nặng sẽ chặn đứng toàn bộ app.

## Khuôn mẫu chuẩn
```kotlin
@Entity(tableName = "upload_tasks")
data class UploadTaskEntity(
    @PrimaryKey val taskId: String,
    val localUri: String,
    val sessionUri: String?,
    val uploadedBytes: Long,
    val totalBytes: Long,
    val state: String // PENDING, UPLOADING, PAUSED, DONE
)
```

## Bẫy & ranh giới
Ứng viên hay gửi cả file qua một lệnh `POST`, gây tràn bộ nhớ (OutOfMemoryError) và phải gửi lại từ đầu khi rớt mạng. Bẫy thứ hai là dùng giờ điện thoại để chọn bản mới hơn, dễ ghi đè mất dữ liệu do đồng hồ lệch. Nếu app cần phát video lưu trong Drive, hãy ghép thêm kiến trúc ở bài [thiết kế app xem video](concept:system-design-case-video-streaming).

## Câu hỏi thực chiến
**Hỏi:** Đang tải file 500 MB tới 70% thì tắt app hoặc mất mạng, xử lý sao?
Lưu `sessionUri` và `uploadedBytes` trong Room kết hợp WorkManager. Khi có mạng lại, app hỏi máy chủ vị trí byte đã nhận rồi gửi tiếp từ 70%.

**Hỏi:** Hai thiết bị cùng sửa một file lúc mất mạng rồi mở mạng lại thì sao?
Không tự ghi đè im lặng vì sẽ mất dữ liệu một bên. Máy chủ báo lệch `revision`, app lưu bản cục bộ thành file mới có hậu tố xung đột để người dùng tự gộp.

**Hỏi:** Làm sao biết trên máy chủ có file mới mà không tải lại 10.000 file?
Dùng đồng bộ gia tăng với `startPageToken`. App gửi mốc cuối lên `GET /changes`, máy chủ chỉ trả về các mục vừa thêm, sửa hoặc xoá.

**Hỏi:** Bộ nhớ điện thoại sắp đầy khi xem nhiều file offline thì sao?
Tách file người dùng ghim offline với vùng đệm tạm (cache). Đặt trần dung lượng cố định và áp dụng LRU (xoá file lâu không mở trước) cho vùng đệm tạm.

## Ý bắt buộc khi giải thích lại
- [ ] Tách bạch được luồng siêu dữ liệu (metadata sync theo `pageToken`) và luồng dữ liệu nhị phân (resumable chunked upload).
- [ ] Giải thích được vai trò của Room, hàng đợi offline và WorkManager để sống sót qua việc tắt app hoặc mất mạng.
- [ ] Trình bày được cách phát hiện và giữ bản sao xung đột thay vì dựa vào đồng hồ máy để ghi đè.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
