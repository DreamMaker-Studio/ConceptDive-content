---
id: system-design-mobile-interview-framework
title: Khung trả lời system design cho mobile
domain: system design
tags: [system-design, interview, architecture, mobile, framework]
collections: [system-design, interview-fundamental]
related: [system-design-sync-conflict-resolution, system-design-offline-outbox-queue, system-design-idempotency-key, system-design-mobile-observability]
created: 2026-11-30
sources:
  - Guide to App Architecture — Android | https://developer.android.com/topic/architecture
  - Build an offline-first app — Android | https://developer.android.com/topic/architecture/data-layer/offline-first
  - Monitoring Distributed Systems — Google SRE Book | https://sre.google/sre-book/monitoring-distributed-systems/
diagrams: [[Cơ chế|mobile-system-design-flow.png|Năm bước dẫn dắt buổi phỏng vấn thiết kế hệ thống di động từ chốt phạm vi đến xử lý lỗi và đánh đổi], [Bẫy & ranh giới|mobile-interview-trap.png|So sánh trả lời dàn trải kể tên thư viện với trả lời bám ràng buộc và chủ động bóc trần điểm gãy]]
---

## Bản 30 giây
Khi phỏng vấn thiết kế hệ thống mobile, ứng viên hay vội vẽ màn hình hoặc kể tên thư viện rồi bị kẹt. Một khung chuẩn đi qua năm bước: chốt phạm vi, kiến trúc và API, offline, xử lý lỗi mạng, rồi chốt đánh đổi. Cách này giúp bạn chủ động dẫn dắt trọn vẹn 45 phút.

## Cần biết trước
- system-design-sync-conflict-resolution
- system-design-offline-outbox-queue
- system-design-idempotency-key

## Vấn đề buộc nó ra đời
Phỏng vấn thiết kế hệ thống vốn sinh ra cho kỹ sư backend, xoay quanh cân bằng tải và chia mảnh dữ liệu. Đem nguyên khung đó hỏi kỹ sư mobile sẽ lệch trọng tâm vì bỏ qua pin, mạng yếu và bộ nhớ máy.

Khi app phức tạp hơn, tài liệu Hướng dẫn kiến trúc Android chuẩn hoá việc tách tầng giao diện và tầng dữ liệu offline-first. Sách SRE của Google cũng đặt yêu cầu nghĩ tới đo đạc và xử lý sự cố ngay từ lúc thiết kế.

Khung trả lời riêng cho mobile ra đời để ứng viên không sa lầy vào chi tiết nhỏ. Thay vào đó, bạn chứng minh tư duy hệ thống dưới các ràng buộc thật của điện thoại.

## Nó thực sự là cái gì
Khung này không phải kịch bản học thuộc lòng để đọc vanh vách theo thứ tự cứng nhắc. Nó là danh sách kiểm tra giúp phân bổ thời gian giữa yêu cầu, hợp đồng API, trạng thái máy và kịch bản lỗi.

## Cơ chế
Bước một, dành 5 phút hỏi rõ phạm vi tính năng và ràng buộc (offline, độ trễ, pin). Bước hai, vẽ dòng dữ liệu một chiều, bảng cục bộ và hợp đồng API kèm [phân trang bằng con trỏ](concept:system-design-pagination). Bước ba, đào sâu phần khó nhất: lưu đệm, hàng đợi nền và giải xung đột. Bước bốn, chỉ ra điểm gãy như mất mạng, trùng giao dịch, làm mới token, rồi nêu [hệ thống quan sát](concept:system-design-mobile-observability) và chốt đánh đổi.

## Đánh đổi
Đi theo khung rõ ràng giúp người phỏng vấn dễ theo dõi lập luận và thấy ngay tầm nhìn Senior. Đổi lại, nếu máy móc chạy đủ năm bước cho đề bài ngắn, bạn sẽ hết giờ trước khi đào sâu điểm nhấn chính. Hãy luôn hỏi lại người phỏng vấn xem họ muốn đi sâu nhánh nào.

## Nguyên lý gốc
Thiết kế theo ràng buộc: mọi quyết định kiến trúc chỉ có nghĩa khi gắn với giới hạn cụ thể như pin, RAM hay mạng.

## Key insight
> Người phỏng vấn không chấm kiến trúc "hoàn hảo", mà chấm cách bạn bóc trần điểm gãy và bảo vệ lựa chọn đánh đổi.

## Ví von
Trả lời không có khung giống xây nhà chưa hỏi số người ở đã vội chọn màu sơn. Có khung tư duy giống chốt nhu cầu, vẽ mặt bằng, tính đường điện nước chống chập rồi mới hoàn thiện.

## Bẫy & ranh giới
Trả giá của việc nói dàn trải là chạm bề nổi mọi phần mà không giải sâu được bài toán khó. Không tự mặc định yêu cầu (như chat tức thì) mà chưa hỏi lại người phỏng vấn. Triệu chứng trả lời yếu là kể tên Room, Retrofit, Hilt nhưng lúng túng khi bị hỏi "mất mạng lúc bấm nút thì sao".

## Câu hỏi thực chiến
**Hỏi:** Người phỏng vấn chỉ hỏi "Thiết kế bảng tin giống Instagram", nên mở lời thế nào?
Hãy hỏi ngược để khoanh vùng trong 3 đến 5 phút. Chốt 2 đến 3 tính năng lõi (xem bảng tin, đăng ảnh, thả tim) và ràng buộc offline trước khi vẽ.

**Hỏi:** Có cần vẽ chi tiết kiến trúc máy chủ backend không?
Không cần đi sâu, trừ khi được yêu cầu. Chỉ cần chốt hợp đồng API (endpoint, con trỏ phân trang, mã chống trùng) để chứng minh app và máy chủ khớp nhau.

**Hỏi:** Nên gọi tên thư viện cụ thể như Room hay chỉ nói khái niệm chung?
Nói khái niệm trước rồi nêu công cụ làm ví dụ. Ví dụ nói "dùng cơ sở dữ liệu cục bộ làm nguồn chân lý, trên Android là Room" để thấy bạn hiểu bản chất.

**Hỏi:** Còn 10 phút cuối mà chưa kịp nói phần bảo mật và quan sát thì sao?
Tóm tắt nhanh các rủi ro còn lại trong 2 phút và hỏi người phỏng vấn muốn đào sâu mục nào. Tự nhận ra góc khuất chưa bàn tới vẫn được đánh giá rất cao.

## Ý bắt buộc khi giải thích lại
- [ ] Trình bày được 5 bước của khung trả lời: chốt phạm vi, kiến trúc và API, lưu trữ offline, xử lý lỗi mạng, và đánh đổi.
- [ ] Giải thích được sự khác biệt trọng tâm giữa phỏng vấn thiết kế hệ thống di động (pin, mạng yếu, offline) và backend.
- [ ] Nêu được nguyên tắc chủ động bóc trần điểm gãy và hỏi lại người phỏng vấn nơi cần đào sâu.

## Tôi đã gặp nó ở đâu
