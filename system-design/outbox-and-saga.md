---
id: system-design-outbox-and-saga
title: Outbox và Saga
domain: system design
tags: [system-design, outbox, saga, distributed-transactions, microservices]
collections: [system-design]
related: [system-design-delivery-guarantees, system-design-offline-outbox-queue, system-design-payment-state-machine]
created: 2026-11-30
sources:
  - Transactional outbox pattern — microservices.io | https://microservices.io/patterns/data/transactional-outbox.html
  - Saga pattern — microservices.io | https://microservices.io/patterns/data/saga.html
diagrams: [[Vấn đề buộc nó ra đời|outbox-dual-write-gap.png|Sập máy ở khe hở giữa bước ghi DB và bước gửi hàng đợi tạo ra đơn hàng ma không ai xử lý], [Cơ chế|outbox-and-saga.png|Outbox ghi sự kiện cùng giao dịch DB cục bộ, còn Saga nối nhiều bước qua các dịch vụ và chạy bước bù trừ khi hỏng]]
---

## Bản 30 giây
Khi đặt hàng phải trừ tiền ở dịch vụ thanh toán rồi giữ kho ở nơi khác, bạn không thể dùng chung giao dịch. Nếu bước sau hỏng mà bước trước đã xong, dữ liệu hai nơi sẽ lệch nhau. Giải pháp là dùng `Outbox` phát sự kiện chắc chắn và `Saga` chạy bước bù trừ hoàn tiền khi hỏng.

## Cần biết trước
- system-design-delivery-guarantees
- system-design-offline-outbox-queue

## Vấn đề buộc nó ra đời
Năm 1987, Hector Garcia-Molina và Kenneth Salem công bố bài báo *Sagas* trên *ACM SIGMOD Record* cho giao dịch kéo dài. Trong cơ sở dữ liệu cũ, giữ khoá tài nguyên quá lâu làm toàn bộ hệ thống bị nghẽn.

Khi kiến trúc microservices tách mỗi dịch vụ dùng một cơ sở dữ liệu riêng, bài toán càng nặng hơn. Hai dịch vụ không thể gom chung giao dịch ACID, còn giao dịch hai pha (`2PC`) lại khoá tài nguyên rất nặng.

Ngoài ra, nếu dịch vụ vừa ghi bảng đơn hàng vừa gửi tin sang hàng đợi, sập máy giữa hai bước sẽ tạo đơn ma. Mô hình `Transactional Outbox` ra đời để bịt đúng lỗ hổng này.

## Nó thực sự là cái gì
`Outbox` và `Saga` không phải là cách giả lập giao dịch nguyên tử tức thời trên nhiều máy chủ. Thực chất, `Transactional Outbox` ghi dữ liệu nghiệp vụ và sự kiện vào chung một giao dịch cục bộ để khỏi rơi tin. Còn `Saga` là chuỗi giao dịch cục bộ nối tiếp, kèm giao dịch bù trừ chạy ngược lại khi có bước hỏng.

## Cơ chế
Ở bước một, dịch vụ đơn hàng ghi đơn mới và ghi sự kiện vào bảng `outbox` trong cùng giao dịch cục bộ. Một tiến trình trung gian (`Message Relay`) đọc bảng `outbox` rồi đẩy sự kiện sang hàng đợi theo kiểu [at-least-once](concept:system-design-delivery-guarantees). Các dịch vụ khác nhận sự kiện để chạy bước kế tiếp theo kiểu tự phối hợp (*Choreography*) hoặc có bộ điều phối (*Orchestration*). Nếu bước giữ kho báo hết hàng, `Saga` kích hoạt giao dịch bù trừ để huỷ đơn và hoàn tiền lại cho khách.

## Đánh đổi
Hệ thống vẫn hoạt động trơn tru và chịu tải cao mà không cần khoá cứng nhiều cơ sở dữ liệu cùng lúc. Đổi lại, dữ liệu chỉ nhất quán sau cùng (*eventual consistency*), nên người dùng có thể thấy trạng thái "đang xử lý". Bạn cũng phải viết thêm mã bù trừ cho từng bước và chấp nhận độ phức tạp khi gỡ lỗi luồng phân tán.

## Nguyên lý gốc
Thay vì khoá toàn cục để mọi thứ xong cùng lúc, hãy chia thành các bước cục bộ bền vững và chuẩn bị đường lùi.

## Key insight
> `Saga` không xoá dấu vết như `rollback` cơ sở dữ liệu, mà chạy một giao dịch mới ngược chiều để bù trừ.

## Ví von
Giống như bạn đặt vé máy bay và [phòng khách sạn](concept:system-design-case-hotel-reservation) ở hai hãng khác nhau. Nếu khách sạn hết phòng, hãng bay không quay ngược thời gian được mà phải làm thủ tục hoàn vé và trả lại tiền.

## Bẫy & ranh giới
Bẫy lớn nhất là ghi vào cơ sở dữ liệu xong rồi mới gọi thẳng hàng đợi tin nhắn mà bỏ qua bảng `outbox`. Chỉ cần máy chủ sập đúng khe hở vài mili giây đó, sự kiện sẽ mất và `Saga` bị treo. Vì `Message Relay` có thể đẩy trùng tin, mọi bước trong `Saga` và bước bù trừ phải dùng [Idempotency key](concept:system-design-idempotency-key). Triệu chứng khi sai là đơn hàng kẹt mãi ở trạng thái chờ, hoặc khách được hoàn tiền hai lần.

## Câu hỏi thực chiến
**Hỏi:** Vì sao ứng dụng mobile cần hiểu `Outbox` và `Saga` dù chúng chạy ở backend?
Vì giao diện mobile phải phản ánh đúng tính nhất quán sau cùng của hệ thống. Thay vì chờ một request trả về "xong hết", ứng dụng nhận trạng thái "đã tiếp nhận" rồi cập nhật dần.

**Hỏi:** `Transactional Outbox` ở backend khác gì với [hàng đợi offline](concept:system-design-offline-outbox-queue) trên điện thoại?
Cùng chung nguyên lý ghi ý định vào cơ sở dữ liệu cục bộ trước khi gửi đi để chống mất việc. Trên điện thoại nó chống mất thao tác khi rớt mạng, còn ở backend nó chống lệch giữa DB và hàng đợi.

**Hỏi:** Nên chọn `Choreography` (tự phát sự kiện) hay `Orchestration` (bộ điều phối trung tâm) cho `Saga`?
Tuỳ vào số bước trong quy trình. Nếu chỉ có 2–3 dịch vụ đơn giản, `Choreography` gọn nhẹ và ít phụ thuộc. Nếu quy trình có nhiều bước rẽ nhánh phức tạp, `Orchestration` giúp bạn nhìn rõ toàn bộ trạng thái tại một chỗ.

**Hỏi:** Giao dịch bù trừ trong `Saga` bị lỗi mạng thì xử lý thế nào?
Phải thử lại cho tới khi thành công, không được bỏ qua. Do đó mọi giao dịch bù trừ bắt buộc phải có tính idempotent để chạy lại nhiều lần mà không gây hoàn tiền đúp.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được vì sao không thể vừa ghi DB vừa gửi message broker trực tiếp mà cần bảng Outbox trong cùng giao dịch cục bộ.
- [ ] Nêu được cách Saga chia thao tác đa dịch vụ thành các giao dịch cục bộ kèm giao dịch bù trừ khi có bước hỏng.
- [ ] Phân biệt được Choreography với Orchestration và nêu được vì sao mọi bước bù trừ phải có tính idempotent.

## Tôi đã gặp nó ở đâu
