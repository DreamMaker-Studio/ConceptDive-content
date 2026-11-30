---
id: system-design-event-ordering-and-clocks
title: Thứ tự sự kiện và đồng hồ lệch
domain: system design
tags: [system-design, distributed-systems, clocks, lamport]
collections: [system-design]
related: [system-design-sync-conflict-resolution, system-design-optimistic-vs-pessimistic-locking]
created: 2026-11-30
sources:
  - Time, Clocks, and the Ordering of Events in a Distributed System — Leslie Lamport (1978) | https://lamport.azurewebsites.net/pubs/time-clocks.pdf
  - RFC 5905 Network Time Protocol Version 4 | https://www.rfc-editor.org/rfc/rfc5905
diagrams: [[Cơ chế|event-ordering-and-clocks.png|Đồng hồ vật lý lệch làm tin nhắn trả lời có giờ nhỏ hơn câu hỏi; đồng hồ logic Lamport tăng bộ đếm để giữ đúng thứ tự nhân quả], [Bẫy & ranh giới|event-ordering-and-clocks-traps.png|So sánh dùng currentTimeMillis gây đảo thứ tự chat với dùng elapsedRealtime và server sequence]]
---

## Bản 30 giây
Bạn gửi tin nhắn lúc 10:00:05 nhưng máy người nhận chậm 10 giây, nên câu trả lời lại mang mốc 10:00:00. Vì đồng hồ vật lý trên mỗi điện thoại luôn lệch nhau, giờ máy không thể cho biết việc nào xảy ra trước. Hệ thống phân tán dùng đồng hồ logic hoặc số thứ tự từ máy chủ để giữ đúng thứ tự.

## Cần biết trước
- system-design-sync-conflict-resolution

## Vấn đề buộc nó ra đời
Năm 1978, Leslie Lamport công bố bài báo *Time, Clocks, and the Ordering of Events in a Distributed System* trên *Communications of the ACM*. Ông chứng minh trong hệ thống nhiều máy nối mạng, không có đồng hồ chung nào đo chính xác tuyệt đối mọi nơi cùng lúc.

Ngay cả khi đồng bộ giờ bằng NTP (chuẩn RFC 5905), độ trễ mạng vẫn làm đồng hồ giữa các máy lệch hàng chục mili-giây. Trên điện thoại, tình hình còn tệ hơn vì người dùng có thể tự tay chỉnh lùi ngày giờ hoặc đổi múi giờ.

## Nó thực sự là cái gì
Thứ tự sự kiện KHÔNG phải là sắp xếp theo giờ đồng hồ treo tường (*wall-clock time*). Thực chất, nó là quan hệ nhân quả *happened-before*: nếu A gửi tin nhắn dẫn tới B, thì A luôn đứng trước B.

Để đo thứ tự này, Lamport đưa ra đồng hồ logic (*logical clock*): mỗi máy giữ một số nguyên tăng dần. Khi nhận tin nhắn có số đếm `T`, máy cập nhật bộ đếm thành `max(local, T) + 1`.

## Cơ chế
Giả sử máy A có bộ đếm là `1` khi gửi tin "Họp lúc 3h?" kèm nhãn `t = 1`. Máy B nhận tin này, dù giờ vật lý trên máy B chậm hơn 5 phút, nó vẫn nâng bộ đếm thành `max(local, 1) + 1 = 2`.

Khi máy B trả lời "OK", tin trả lời mang nhãn `t = 3`, luôn lớn hơn câu hỏi (`1`). Trên mobile, máy chủ thường cấp số thứ tự tăng dần (*sequence number*) cho phòng chat hoặc luồng [đồng bộ dữ liệu](concept:system-design-sync-conflict-resolution).

## Đánh đổi
Dùng số thứ tự từ máy chủ hoặc đồng hồ logic giữ đúng thứ tự nhân quả, miễn nhiễm với giờ máy sai. Đổi lại, bạn phải truyền thêm trường số đếm và xử lý các sự kiện xảy ra song song không có quan hệ nhân quả.

Nếu dùng giờ điện thoại để xếp tin nhắn hay chọn bản thắng, hội thoại sẽ bị đảo ngược và mất dữ liệu.

## Nguyên lý gốc
Trong hệ thống nhiều máy độc lập, thứ tự đúng nằm ở chuỗi thông điệp truyền qua lại, không nằm ở đồng hồ vật lý.

## Key insight
> Đồng bộ giờ qua NTP không xoá được đồng hồ lệch; muốn biết việc nào xảy ra trước phải dựa vào nhân quả.

## Ví von
Đừng nhìn đồng hồ đeo tay của hai người ở hai đầu dây để đoán ai nói trước. Hãy nhìn số thứ tự trên lá thư: thư nào trích dẫn lá thư số 4 thì chắc chắn viết sau lá thư số 4.

## Bẫy & ranh giới
Đồng hồ Lamport không phân biệt được hai sự kiện chạy song song; muốn phát hiện song song phải dùng *vector clock* tốn băng thông. Không dùng `System.currentTimeMillis()` để sắp xếp dữ liệu đa thiết bị hay đo thời lượng, vì NTP có thể kéo lùi giờ máy. Triệu chứng khi dùng sai là câu trả lời hiện nằm trên câu hỏi trong màn hình chat, hoặc bản cũ đè mất bản mới.

## Câu hỏi thực chiến
**Hỏi:** Điện thoại đã bật tự động cập nhật giờ theo mạng (NTP) rồi thì có tin được giờ máy không?
Không, vì NTP vẫn có sai số do độ trễ mạng và có thể nhảy lùi giờ (*clock step*). Ngoài ra người dùng vẫn có thể tắt chế độ tự động và tự chỉnh giờ tay.

**Hỏi:** Trong app chat, làm sao để tin nhắn luôn hiện đúng thứ tự trên mọi máy?
Hãy dùng số thứ tự tăng dần do máy chủ cấp (*server sequence*) làm chuẩn khi hiển thị. Tin mới gửi từ máy tạm xếp ở cuối rồi cập nhật lại vị trí khi máy chủ xác nhận.

**Hỏi:** Muốn đo thời gian chạy một tác vụ trên Android thì dùng hàm giờ nào?
Dùng đồng hồ đơn điệu (*monotonic clock*) như `SystemClock.elapsedRealtime()`, không dùng `System.currentTimeMillis()`. Đồng hồ đơn điệu chỉ tiến tới và không bị nhảy lùi khi hệ thống chỉnh giờ.

**Hỏi:** Hai sự kiện có Lamport clock lần lượt là 5 và 8 thì có chắc sự kiện 5 gây ra sự kiện 8 không?
Không chắc. Nếu A gây ra B thì `C(A) < C(B)`, nhưng chiều ngược lại có thể sai vì hai sự kiện chạy song song.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao đồng hồ vật lý trên các thiết bị luôn lệch dù có NTP.
- [ ] Trình bày được quan hệ nhân quả *happened-before* và cách cập nhật bộ đếm của đồng hồ logic Lamport.
- [ ] Phân biệt được lúc nào dùng `SystemClock.elapsedRealtime()` và lúc nào dùng số thứ tự máy chủ.

## Tôi đã gặp nó ở đâu
