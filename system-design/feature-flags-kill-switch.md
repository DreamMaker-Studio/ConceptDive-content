---
id: system-design-feature-flags-kill-switch
title: Feature flag và công tắc tắt khẩn cấp
domain: system design
tags: [system-design, feature-flags, kill-switch, remote-config]
collections: [system-design]
related: [system-design-api-versioning-compat, system-design-mobile-observability]
created: 2026-11-30
sources:
  - Feature Toggles (aka Feature Flags) — Pete Hodgson, Martin Fowler (2017) | https://martinfowler.com/articles/feature-toggles.html
  - Firebase Remote Config — Google Developers | https://firebase.google.com/docs/remote-config
diagrams: [[Cơ chế|feature-flags-kill-switch.png|App đọc cấu hình từ xa kết hợp giá trị mặc định trong máy để tung tính năng dần hoặc gạt công tắc tắt ngay khi có lỗi], [Bẫy & ranh giới|feature-flags-kill-switch-traps.png|Luồng sai gọi fetch(0) dính 429 và kích hoạt giữa màn hình đặt cạnh luồng đúng tải ngầm, đặt safe default]]
---

## Bản 30 giây
Khi tính năng mới trên app bị lỗi sập màn hình, bạn phải mất nhiều ngày sửa code và chờ cửa hàng duyệt bản mới. Feature flag giấu tính năng sau một biến bật tắt điều khiển từ xa. Nhờ đó, bạn mở dần cho 5% người dùng trước và gạt công tắc tắt (*kill switch*) ngay nếu có sự cố.

## Cần biết trước
- system-design-api-versioning-compat

## Vấn đề buộc nó ra đời
Trước khi có feature flag, việc đưa code lên máy chủ (*deploy*) gắn chặt với việc mở tính năng cho người dùng (*release*). Năm 2017, Pete Hodgson phân tích trên trang Martin Fowler rằng các đội phải nuôi nhánh code dài ngày, gây xung đột gộp nặng nề.

Trên mobile, rủi ro còn lớn hơn vì bạn không thể thu hồi bản cài đặt đã nằm trên máy người dùng. Khi tính năng mới gây crash hay quá tải, công tắc tắt từ xa là cách duy nhất cô lập lỗi trong vài phút.

## Nó thực sự là cái gì
Feature flag KHÔNG phải là một đống lệnh `if/else` rải rác khắp dự án. Thực chất, nó là lớp cấu hình động tách quyết định mở tính năng khỏi mã nguồn, luôn kèm giá trị mặc định (*safe default*).

Pete Hodgson chia làm 4 loại: *Release* (tung tính năng), *Experiment* (A/B test), *Ops* (tắt khẩn cấp), và *Permissioning* (mở theo nhóm).

## Cơ chế
Khi mở app, SDK như Firebase Remote Config tải tập cấu hình mới từ máy chủ và lưu đệm (*cache*) trên máy. Ở điểm rẽ nhánh, app đọc cờ từ bộ đệm; nếu mất mạng hoặc chưa tải kịp, app dùng mặc định trong code.

Để tránh giao diện tự đổi giữa lúc người dùng đang thao tác, app thường tải trước rồi kích hoạt (*activate*) ở lần mở sau. Với công tắc tắt khẩn cấp hay ép cập nhật [bản app cũ](concept:system-design-api-versioning-compat), app dùng kênh đẩy thời gian thực để kích hoạt ngay.

## Đánh đổi
Feature flag giảm mạnh rủi ro phát hành và cho phép tắt lỗi nhanh mà không cần cập nhật app. Đổi lại, mỗi cờ nhân đôi số nhánh cần kiểm thử và thành nợ kỹ thuật (*toggle rot*) nếu không dọn sớm.

Ngoài ra, cấu hình lưu đệm luôn có độ trễ; nếu ép tải liên tục, SDK sẽ bị máy chủ chặn bằng mã `429`.

## Nguyên lý gốc
Tách thời điểm đưa code vào sản phẩm khỏi thời điểm mở tính năng để kiểm soát bán kính ảnh hưởng khi có lỗi.

## Key insight
> Feature flag không phải lệnh rẽ nhánh miễn phí, mà là nợ kỹ thuật có hạn sử dụng cần dọn khi ổn định.

## Ví von
Feature flag giống như cầu dao điện lắp riêng cho từng phòng trong nhà. Khi bếp chập điện, bạn gạt riêng cầu dao bếp để cả nhà vẫn có điện, thay vì chờ thợ đập tường đi lại dây.

## Khuôn mẫu chuẩn
```kotlin
class FeatureFlags(private val remoteConfig: FirebaseRemoteConfig) {
    init {
        remoteConfig.setDefaultsAsync(mapOf("checkout_v2" to false))
    }

    fun isCheckoutV2Enabled(): Boolean =
        remoteConfig.getBoolean("checkout_v2")

    suspend fun refresh() {
        remoteConfig.fetchAndActivate().await()
    }
}
```

## Bẫy & ranh giới
Giữ quá nhiều cờ cũ làm số nhánh `if/else` phình to theo cấp số nhân, tăng kích thước APK và làm code khó đọc. Không dùng cờ phía client làm cổng bảo mật hay phân quyền trả phí, vì người dùng có thể sửa bộ đệm trên máy. Triệu chứng khi cấu hình sai là app dính lỗi `429` do gọi `fetch(0)` liên tục, hoặc giao diện đổi bố cục bất ngờ.

## Câu hỏi thực chiến
**Hỏi:** Nếu bật công tắc tắt khẩn cấp trên Firebase Remote Config thì bao lâu tất cả máy sẽ tắt theo?
Không tức thì, tuỳ thuộc thời gian hết hạn bộ đệm (*fetch interval*) và máy có đang mở mạng hay không. Với lỗi nghiêm trọng, hãy chặn trực tiếp ở máy chủ hoặc dùng cập nhật thời gian thực.

**Hỏi:** Khi người dùng mở app lần đầu trong lúc không có mạng thì cờ sẽ mang giá trị gì?
Nó dùng giá trị mặc định (*default*) mà bạn đã đóng gói sẵn trong ứng dụng. Với tính năng mới đang thử nghiệm, luôn đặt mặc định là `false` để an toàn.

**Hỏi:** Có nên kích hoạt cờ mới ngay giữa lúc người dùng đang ở trong màn hình thanh toán không?
Không, đổi luồng giữa chừng rất dễ làm hỏng trạng thái màn hình hoặc gây lỗi dữ liệu. Hãy tải cấu hình ngầm rồi chỉ kích hoạt ở lần khởi động app tiếp theo.

**Hỏi:** Sau khi tính năng mới đã mở cho 100% người dùng và chạy ổn định 1 tháng thì nên làm gì?
Hãy xoá bỏ cờ và nhánh code cũ khỏi mã nguồn ngay. Giữ lại cờ chết (*toggle rot*) sẽ làm rác dự án và dễ bị ai đó gạt nhầm sau này.

## Ý bắt buộc khi giải thích lại
- [ ] Giải thích được lợi ích của việc tách thời điểm phát hành code khỏi thời điểm mở tính năng trên mobile.
- [ ] Nêu được 4 loại feature flag theo vòng đời và lý do phải dọn dẹp cờ cũ.
- [ ] Trình bày được rủi ro độ trễ bộ đệm, lỗi `429` khi gọi fetch quá dày và việc không dùng cờ client cho bảo mật.
- [ ] Viết lại được khuôn mẫu chuẩn từ trí nhớ.

## Tôi đã gặp nó ở đâu
