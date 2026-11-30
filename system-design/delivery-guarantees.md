---
id: system-design-delivery-guarantees
title: At-least-once và exactly-once
domain: system design
tags: [system-design, distributed-systems, delivery, messaging]
collections: [system-design]
related: [system-design-idempotency-key, system-design-payment-state-machine, system-design-outbox-and-saga]
created: 2026-11-30
sources:
  - Making retries safe with idempotent APIs — Amazon Builders' Library | https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/
  - Two Generals' Problem — Wikipedia | https://en.wikipedia.org/wiki/Two_Generals%27_Problem
diagrams: [[Vấn đề buộc nó ra đời|delivery-guarantees-two-generals.png|Mất gói tin lúc đi và mất phản hồi lúc về đều hiện giống hệt nhau là hết giờ chờ trên máy khách], [Cơ chế|delivery-guarantees.png|Mạng chỉ đạt at-least-once khi thử lại, còn hiệu ứng exactly-once được dựng bằng chống trùng ở phía nhận]]
---

## Bản 30 giây
Khi gửi lệnh thanh toán qua mạng, bạn không biết gói tin bị mất lúc đi hay lúc phản hồi quay về. Vì vậy, mạng không thể tự đảm bảo gói tin tới "đúng một lần". Hệ thống thực tế chấp nhận gửi lại để tin "tới ít nhất một lần", rồi phía nhận tự lọc bỏ bản trùng.

## Cần biết trước
- system-design-idempotency-key

## Vấn đề buộc nó ra đời
Năm 1975, Akkoyunlu, Ekanadham và Huber công bố chứng minh bất khả thi về đồng thuận qua kênh truyền không tin cậy. Năm 1978, Jim Gray phổ biến bài toán này dưới tên `Two Generals' Problem` (bài toán hai vị tướng).

Hai bên qua đường truyền dễ mất tin không bao giờ chắc 100% bên kia đã nhận xác nhận cuối cùng. Nếu cố gửi thêm tin xác nhận, chính tin xác nhận đó lại có thể bị mất.

Trên ứng dụng di động, nỗi đau này hiện ra mỗi khi gọi API bị hết giờ chờ. Máy khách không biết máy chủ chưa nhận được lệnh, hay đã chạy xong rồi mới rớt gói tin trả về.

## Nó thực sự là cái gì
`Exactly-once delivery` (giao tin đúng một lần) ở tầng mạng thuần tuý là điều không tồn tại. Thực chất, thứ các hệ thống lớn dựng được là `effectively-once` (hiệu ứng như đúng một lần). Công thức gồm hai phần: tầng truyền chạy `at-least-once` (gửi lặp tới khi có xác nhận) cộng phía nhận chống trùng.

## Cơ chế
Khi chọn `at-most-once` (tối đa một lần), máy khách gửi một lần rồi thôi, chấp nhận mất dữ liệu nếu rớt mạng. Khi chọn `at-least-once` (ít nhất một lần), máy khách gửi lại liên tục cho tới khi nhận được mã xác nhận từ máy chủ. Vì gửi lại có thể tạo ra bản sao, máy chủ phải dùng [Idempotency key](concept:system-design-idempotency-key) để lưu vết các mã đã xử lý. Nhờ kết hợp hai bước này, gói tin có thể đi qua mạng nhiều lần nhưng dữ liệu chỉ bị thay đổi đúng một lần.

## Đánh đổi
`At-most-once` nhẹ, tốn ít băng thông và không cần lưu trạng thái chống trùng, nhưng dễ làm mất đơn hàng hay tin nhắn. Ngược lại, `at-least-once` kèm chống trùng bảo vệ dữ liệu trọn vẹn. Đổi lại, bạn tốn bộ nhớ lưu mã đã xử lý, tăng độ trễ tra cứu và thêm code xử lý bản trùng.

## Nguyên lý gốc
Trên kênh truyền không tin cậy, độ tin cậy đầu cuối phải dựng ở tầng ứng dụng bằng gửi lặp và khử trùng.

## Key insight
> Không có đường mạng nào giao tin đúng một lần; "đúng một lần" là gửi ít nhất một lần cộng lọc trùng.

## Ví von
Giống như dặn shipper giao kiện hàng quan trọng bằng cách gọi điện nhắc lại nếu chưa thấy báo đã giao. Người nhận ký sổ theo mã vận đơn nên dù thấy hai lần thông báo cũng chỉ nhận một kiện.

## Bẫy & ranh giới
Bẫy phổ biến là tin quảng cáo "hỗ trợ exactly-once" của hàng đợi mà quên viết code chống trùng ở phía nhận. Chỉ cần máy chủ xử lý xong rồi sập trước khi xác nhận, tin nhắn sẽ được đẩy lại lần hai. Với dữ liệu như toạ độ GPS hay log đo hiệu năng, đừng ép `at-least-once` vì tốn pin vô ích. Triệu chứng khi chọn sai là gửi trùng [thông báo đẩy](concept:system-design-realtime-polling-websocket-push) cho người dùng hoặc trừ kho hàng hai lần.

## Câu hỏi thực chiến
**Hỏi:** Giao thức TCP có đảm bảo tin nhắn tới đúng một lần ở tầng ứng dụng không?
Không. TCP chỉ bảo vệ gói tin trong một kết nối còn sống. Khi kết nối đứt lúc máy chủ đang trả lời, ứng dụng không biết máy chủ đã lưu chưa và phải tự xử lý.

**Hỏi:** Khi nào ứng dụng mobile nên chấp nhận `at-most-once` thay vì cố thử lại?
Khi dữ liệu cũ nhanh chóng bị thay thế bởi dữ liệu mới, hoặc mất một gói không gây hậu quả. Ví dụ như gửi sự kiện phân tích hành vi người dùng hoặc vị trí xe chạy mỗi giây.

**Hỏi:** Vì sao Amazon Builders' Library khuyên luôn thiết kế API theo hướng `at-least-once` cộng idempotency?
Vì máy khách không bao giờ phân biệt được yêu cầu chưa tới máy chủ với phản hồi bị rớt trên đường về. Thử lại an toàn bằng mã chống trùng là cách duy nhất để tiến tới kết quả chắc chắn.

**Hỏi:** Nếu máy chủ nhận dùng `at-least-once` mà không lọc trùng thì chuyện gì xảy ra?
Mọi thao tác không idempotent sẽ bị chạy lặp mỗi khi mạng lag. Người dùng có thể nhận hai tin nhắn giống hệt nhau, tạo hai đơn hàng trùng hoặc bị cộng dồn điểm thưởng sai lệch.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được bài toán hai vị tướng (Two Generals' Problem) chứng minh không thể đạt giao tin đúng một lần chỉ bằng tầng mạng.
- [ ] Phân biệt được ba mức at-most-once, at-least-once và hiệu ứng effectively-once.
- [ ] Trình bày được công thức dựng hiệu ứng đúng một lần: gửi lại at-least-once kết hợp chống trùng bằng Idempotency key.

## Tôi đã gặp nó ở đâu
