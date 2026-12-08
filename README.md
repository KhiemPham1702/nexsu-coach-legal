# Nexsu Coach — Legal Center

**Bản soạn thảo:** 08/12/2026 · English public pages · README tiếng Việt.

Chỉ dành cho Nexsu Coach, không thay đổi policy của Nexsu Tarot. Đây là bộ nội dung pháp lý và website tĩnh, không phải chứng nhận tuân thủ hoặc tư vấn pháp lý. Không có SDK quảng cáo/analytics trên các trang HTML, không có JavaScript, cookie chủ động hoặc font tải từ bên ngoài. Hosting vẫn có thể ghi access logs. Logo chữ N là biểu tượng riêng cho legal center, không phải app icon chính thức.

## 1. Các file và cách triển khai

```text
site/
  index.html       Legal Center / trang tổng quan
  privacy.html     Privacy Policy riêng Nexsu Coach
  terms.html       Terms of Use riêng Nexsu Coach
  support.html     Support, privacy, billing, AI safety report
  styles.css       UI responsive dùng chung
  mark.svg         Biểu tượng legal center
README.md          Hướng dẫn nội bộ và checklist
```

Chỉ upload **nội dung thư mục `site/`** lên thư mục `nexsu-coach/` trên hosting HTTPS đang dùng. Không upload README nếu không muốn công khai checklist nội bộ. Không ghi đè trang policy của Nexsu Tarot. Các URL bên dưới là mẫu, thay `YOUR-HOST` bằng domain thực tế:

| Vị trí | URL |
|---|---|
| Legal Center | `https://YOUR-HOST/nexsu-coach/` |
| Privacy Policy URL (Apple / Google) | `https://YOUR-HOST/nexsu-coach/privacy.html` |
| Terms of Use trong app | `https://YOUR-HOST/nexsu-coach/terms.html` |
| Support URL | `https://YOUR-HOST/nexsu-coach/support.html` |
| Privacy Choices / Data Deletion contact | `https://YOUR-HOST/nexsu-coach/privacy.html#choices` |
| Standard Apple EULA (nếu không dùng custom EULA) | `https://www.apple.com/legal/internet-services/itunes/dev/stdeula/` |

Preview local (từ thư mục chứa README):

```bash
python3 -m http.server 8080 --directory site
```

Mở `http://localhost:8080/`. Sau khi host, test trực tiếp cả 4 đường dẫn bằng Safari/Chrome mobile, chế độ private, không đăng nhập, không query string. Bảo đảm trả HTTP 200, không redirect sang app khác, không yêu cầu tải PDF, không chặn crawler. Không dùng biến `?app=...&developer=...&email=...&date=...` nữa.

### Kết nối vào Flutter & Store

- App Store Connect → App Privacy: Privacy Policy URL; App Information / version metadata: Support URL, description có Standard EULA link nếu sử dụng EULA mặc định; nếu chọn custom EULA thì rà soát các điều khoản tối thiểu của Apple trước khi khai báo. Trang terms ở đây là **điều khoản dịch vụ bổ sung**, không tự động trở thành custom Apple EULA.
- App: Settings → Privacy Policy, Terms of Use, Contact Support; paywall có link privacy/terms/EULA, giá và kỳ thanh toán rõ ràng, Restore Purchases và Manage Subscription. Hiện source tham chiếu `StoreKitMembershipSource().openLegal('privacy'/'terms')`; tìm native handler `openLegal` rồi thay URL theo hosting thật, không sửa đường dẫn ngẫu nhiên.
- Google Play Console (khi phát hành Android): App content → Privacy Policy, Data safety, Health apps declaration, content rating, target audience, Ads declaration; support email chính xác. Trong app Android vẫn cần link privacy/terms truy cập dễ dàng, không chỉ nhánh StoreKit iOS.
- Nếu có account creation trong tương lai: triển khai xóa account ngay trong app (Apple) và cả web request URL (Google Play); trang contact hiện tại không thay cho luồng xóa account đầy đủ. Local profile không đồng nghĩa với cloud account.
- Hỗ trợ: `nexsu.brand@gmail.com` lấy từ `NexsuSupportConfig.email`; các mailto mở draft có chủ đề theo vấn đề, không tự gửi. Chưa có số hotline, domain, địa chỉ hay SLA được xác nhận nên không tự đặt. Duy trì inbox và quy trình xử lý yêu cầu quyền riêng tư thực tế.

## 2. Bắt buộc xác nhận trước khi public / submit

**Không phát hành nguyên văn nếu bất kỳ mô tả nào dưới đây không đúng với bản binary và console thực tế.** Source đã rà là snapshot/patch bạn cung cấp, không phải full repository hiện tại. Bản HTML không sửa app, không cấu hình Firebase, không bổ sung cơ chế runtime.

- [ ] **Danh tính:** `Nexsu Brand` là tên thương hiệu trong policy cũ, chưa xác minh là pháp nhân hoặc tên cá nhân đứng tên Apple/Google Developer. Thêm/chỉnh tên người hoặc pháp nhân vận hành thật, địa chỉ liên hệ pháp lý và thông tin đại diện/DPO nếu luật thị trường yêu cầu. Đồng bộ tên developer trên store. Ngày 08/12/2026 là ngày soạn; nếu ngày hiệu lực khác, chỉnh các trang trước khi công bố.
- [ ] **Gemini paid:** project của API request có Cloud Billing active và đáp ứng Paid Services, không chỉ Premium IAP của user. Không gửi dữ liệu cá nhân/nhạy cảm tới Unpaid Services. Kiểm tra region hỗ trợ, đặc biệt EEA/UK/Switzerland. Nếu không đáp ứng, vô hiệu hóa cloud AI ở release public. Xác minh DPA, transfer safeguards và cơ sở pháp lý đối với dữ liệu sức khỏe theo thị trường; không hứa zero retention. Không dùng AI cho tư vấn y khoa.
- [ ] **Credential:** Archive internal vừa thành công chứa Gemini key trong asset; không dùng làm production. Chuyển transport sang backend bảo mật hoặc Firebase AI Logic + App Check với điều khoản và data flows tương ứng; cập nhật policy nếu provider/luồng thay đổi; xoay key nếu đã lộ. Giữ verifier production chặn secret. Không coi `.env` trong bundle là bảo mật.
- [ ] **Age:** policy/terms định vị 18+ do Gemini terms. Source consent có xác nhận 18+ theo task, nhưng chưa xác minh age gate toàn app. Triển khai eligibility phù hợp và kiểm tra store age rating / target audience / availability; không chỉ thêm câu trong policy.
- [ ] **AI consent:** mỗi task (plan, schedule, review, workout, nutrition/replacement) phải hiển thị Google Gemini + các trường dữ liệu thật, mục đích, quyền từ chối, chỉ gửi sau affirmative action. Token retry phải được thông báo. Mở link policy được từ consent và paywall. Đừng coi checkbox Terms hoặc ATT là đồng ý gửi AI. Test deny và cancel không gọi network. Không gửi raw camera, microphone, photos, private notes, old chats qua structured request; kiểm tra network và source mới nhất.
- [ ] **Health data:** xác định dữ liệu gửi bên thứ ba thực sự cần thiết cho chức năng được user yêu cầu; đánh giá Apple 5.1.3 và 5.1.2, hợp đồng provider, không dùng health data để quảng cáo/marketing. Xác minh app không thu thập HealthKit/Health Connect hoặc location GPS nếu chưa khai báo; `location` trong training input được mô tả là nơi tập, không phải GPS.
- [ ] **Camera / mic / photo:** kiểm tra mọi đường dẫn camera, barcode, voice, export, share poster, progress photo. Source motion replay lưu tọa độ và rep markers; xác nhận không có recording raw ở native code. Verify offline wake-word/ASR và TTS engine thực tế (bao gồm fallback hệ điều hành). Không claim no upload ngoài phạm vi đã kiểm chứng. Kiểm tra purpose strings và chỉ báo camera/mic, permissions runtime, khả năng dừng và revoke. Verify backup exclusion native iOS và Android backup config. Không dùng nhận diện chuyển động để nhận dạng cá nhân.
- [ ] **Telemetry:** source có opt-in mặc định false cho Analytics/Crashlytics; kiểm tra Info.plist, merged Android manifest, native startup và network traffic khi decline. Kiểm tra Firebase Console: retention, advertising signals, user data sharing, Remote Config, installations, linked SDKs. Disable Google Signals / ads personalization / audience exports nếu chưa có cơ chế phù hợp. Confirm không log prompt, photo, food diary, health fields, support free text. Remote Config hoạt động độc lập. Đặt retention cụ thể cho support/email và hosting, xác minh quy trình xóa; thay chính sách retention nếu cần.
- [ ] **Deletion/export:** Settings có Workout data, Progress photos, Data export và Privacy; Saved suggestions có clear local caches và legacy conversations. Verify từng thao tác và nội dung export. Clear suggestions không xóa active plan/quota. Nếu thiếu cách xóa hồ sơ/nutrition record, bổ sung trong app hoặc hướng dẫn xóa app data; không nói xóa local đồng nghĩa xóa cloud. Xác định có account thật không. Test support email nhận được và xử lý yêu cầu privacy trong thời hạn luật áp dụng.
- [ ] **Billing:** source sử dụng StoreKit; verify monthly/yearly actual entitlement, renewal, terms links, restore, manage/cancel, pricing, trial nếu có. Không khai báo trial, lifetime, unlimited AI nếu không có. README/policy không ấn định giá cứng vì giá theo storefront. Android được mô tả tương lai, không cam kết Play Billing đã tích hợp.
- [ ] **AI safety:** Google Play AI-generated content policy yêu cầu in-app reporting/flagging khi thuộc phạm vi policy; support web/email chỉ bổ trợ, không thay thế. Thêm nút Report ngay cạnh output, xử lý report không bắt user thoát app, test moderation/guardrails (medical claims, harmful nutrition/exercise, unsafe output). Policy nói dùng in-app action nếu có vì chưa xác minh triển khai đầy đủ.
- [ ] **Ads:** bản này giả định không AdMob/third-party ads trong release dựa trên pubspec và yêu cầu "sau này". Kiểm tra manifest, SDK transitive, network, Firebase ads integrations. Nếu đã có quảng cáo, không public phần no-ads hiện tại; dùng checklist mục 4 để cập nhật trước.
- [ ] **Legal:** xác định controller identity, jurisdiction/markets, GDPR/UK GDPR, California và các luật khác nếu áp dụng; data processing agreements, xử lý sensitive data, international transfer và quy trình rights request. Không dùng policy này để thay thế luật sư hoặc privacy audit. Chính sách có thể cần bản dịch theo thị trường.

## 3. Privacy labels và Review Notes

Không copy cứng một nhãn "Data Not Collected" vì app có Gemini, Firebase, support, barcode network. Apple định nghĩa collect theo khả năng truy cập dữ liệu ngoài thiết bị trong khoảng thời gian dài hơn thời gian cần cho request real-time; Google Play có quy tắc riêng, gồm các ngoại lệ ephemeral processing và service providers. Tự đánh giá **từng loại dữ liệu**, với tất cả SDK, provider retention, linked-to-user và tracking theo build thật.

| Data flow cần kiểm tra | Nhóm khai báo có thể liên quan |
|---|---|
| Gemini task payload | Health & Fitness / Health info / Fitness info, app functionality, user content khi có |
| Firebase Analytics | Product Interaction, Other Usage Data, Device/Other IDs, Purchase History nếu SDK thu thập |
| Crashlytics | Crash Data, Performance Data, Other Diagnostic Data, IDs |
| Remote Config/installation | Device or other IDs / technical info theo SDK thực tế |
| Support | Email, customer support/user content, optional diagnostics |
| StoreKit | Purchase History / Financial data theo dữ liệu app thực sự nhận, không khai card numbers nếu app không nhận |
| Open Food Facts | Product lookup, network metadata theo provider behavior |
| On-device only camera/voice/photos | Không tự động xem là collected off-device nếu thực sự local-only; khai đúng nếu export/SDK/AI gửi đi |

Không suy luận “not linked” chỉ vì không có login; installation ID, IP và provider linkage có thể liên quan. Kiểm tra privacy manifests, required-reason API, SDK signatures theo Apple. App review notes nên nói rõ đường dẫn từng tính năng, dữ liệu đi đâu, thao tác từ chối, AI quota, cách thử Premium; kèm video minh họa consent và camera/motion replay. Không ghi "approved" hoặc cam kết qua 4.3. Legal page chuyên biệt không tự động chữa spam rejection; khác biệt thực tế vẫn là Motion Engine, Replay, Offline Voice, 3D.

## 4. Kế hoạch AdMob về sau (chưa bật)

Nội dung public hiện chỉ ghi rõ **chưa có ads** và cam kết update trước khi bật. Không cấp quyền tracking trước hoặc dùng remote flag để bật quảng cáo khi chưa đáp ứng disclosure. Không đặt quảng cáo trong lúc camera/mic đang active, màn hình đếm reps hoặc thao tác workout quan trọng; ưu tiên placements không gián đoạn và contextual/non-personalized khi phù hợp. Không lấy health/fitness/body/food/pose/AI inputs để nhắm quảng cáo hoặc lập audience, kể cả hashed IDs hoặc derived segments. Không dùng dữ liệu này cho ad measurement events.

### Trước khi bật

1. Audit Google Mobile Ads SDK + mediation adapters, consent & ATT, data disclosures (IP, advertising/device IDs, interactions, diagnostics, coarse location derived from IP, cookies/local storage nếu thực sự được dùng). Chọn ad format và xác nhận SDK version/behavior thực tế. Đánh giá ads personalization theo health policies; non-personalized không đồng nghĩa không thu thập dữ liệu hoặc không cần consent.
2. Tích hợp UMP / certified CMP theo yêu cầu Google EEA/UK/Switzerland, cập nhật consent info khi launch, hiển thị form khi cần, kiểm tra `canRequestAds()` trước request, cung cấp Privacy options khi bắt buộc. Kiểm tra US state privacy messages/opt-out/sale-sharing rules nếu áp dụng. Tôn trọng từ chối; không giả định fallback ad request hợp lệ.
3. iOS: ATT chỉ khi có tracking theo định nghĩa Apple. Xin permission trước khi tracking/IDFA, không fingerprint/bypass, không ép quyền tracking để dùng app. UMP consent và ATT là hai lớp độc lập; phải tôn trọng cả hai. Audit privacy manifests, SKAdNetwork khi cần.
4. Thay **cả** Privacy Policy `#ads`, Terms `#ads`, provider table và retention nếu cần. Cập nhật ngày hiệu lực, dữ liệu/purpose/recipient, Google privacy link, user choices, opt-outs, reward terms, Premium no-ads benefit nếu có; không hứa mọi Premium không ads nếu chưa chốt. Update store labels, Google Play Ads declaration, screenshots nếu ảnh hưởng; consent flow trước activation. Kiểm tra app-ads.txt nếu AdMob yêu cầu; host ở domain developer website phù hợp, dùng publisher ID thật từ console, không tự tạo.
5. Test consent accepted/declined, region simulations, ATT denied, offline, Premium, ad frequency, rewarded completion, app backgrounding, no ads on safety-critical screens. Dùng test ad units trong development. Kiểm tra network và log không có sensitive health data. Sau khi verify, mới bật flag production.

### Draft đoạn thay thế cho Privacy Policy (chỉ dùng sau khi tích hợp và audit)

> Where advertising is enabled, Nexsu Coach uses Google AdMob to deliver and measure advertisements and prevent fraud. Depending on the configured SDK and your choices, Google and authorized advertising partners may process technical information such as device or advertising identifiers, IP address, approximate location derived from network information, ad interactions, diagnostics and local storage. We do not provide health, fitness, nutrition, pose, microphone, progress-photo or AI task data for advertising or audience profiling. Required consent and tracking permissions are requested before the corresponding processing; you can manage applicable advertising choices in the app's Privacy options and device settings. See Google's Privacy Policy and its explanation of how Google uses information from apps that use its services.

Đoạn trên là draft riêng để chỉnh theo integration, không phải mô tả đã xác minh. Thêm links https://policies.google.com/privacy và https://policies.google.com/technologies/partner-sites, và mô tả cụ thể withdrawal, recipients, retention, data sale/sharing nếu luật áp dụng. Nếu rewarded ads, ghi reward, điều kiện nhận và giới hạn trong UI/terms; không thưởng để user đồng ý ATT.

## 5. Nguồn đối chiếu

Đã tham khảo ngày 08/12/2026. Nguồn chính thức là chuẩn; forum chỉ là kinh nghiệm developer, không bảo đảm Apple duyệt.

- Apple App Review Guidelines (2.1, 2.5.14, 3.1.2, 4.3, 5.1.1–5.1.3): https://developer.apple.com/app-store/review/guidelines/
- Apple App Privacy Details: https://developer.apple.com/app-store/app-privacy-details/
- Apple User Privacy and Data Use / ATT: https://developer.apple.com/app-store/user-privacy-and-data-use/
- Apple Health and Fitness apps: https://developer.apple.com/health-fitness/
- Apple App Review & Support URL: https://developer.apple.com/app-store/review/
- Apple Standard EULA: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
- Google Play User Data: https://support.google.com/googleplay/android-developer/answer/10144311
- Google Play Developer Program Policy (health apps, AI-generated content, subscriptions): https://support.google.com/googleplay/android-developer/answer/18265346
- Google Play account deletion: https://support.google.com/googleplay/android-developer/answer/13327111
- Google Gemini API Additional Terms (effective 23/03/2026): https://ai.google.dev/gemini-api/terms
- Firebase Privacy and Security: https://firebase.google.com/support/privacy
- Google AdMob UMP Flutter: https://developers.google.com/admob/flutter/privacy
- Google AdMob EEA/UK/Switzerland CMP requirements: https://support.google.com/admob/answer/13554116
- Google Publisher Policies / sensitive data: https://support.google.com/publisherpolicies/answer/15101728
- Apple Developer Forums case: https://developer.apple.com/forums/thread/815842 — developer reports about 5.1.1/5.1.2 rejection and explicit AI consent. Supports checking in-app flow plus policy, not policy alone.
- Apple Developer Forums case: https://developer.apple.com/forums/thread/826199 — example of reviewer questions about scan/AI disclosure; general agreement is not a substitute for explicit task consent.

### Source snapshots đã đối chiếu

- Policy HTML cũ `Pasted markdown(1).md`: generic legal template, Nexsu Brand/email, URL params.
- `nexsu_ai_release_full_debug.zip`: `cloud_ai_consent.dart`, `ai_privacy_page.dart`, `coach_api.dart`, `ai_task_service.dart`, `nutrition_task.dart`, `adaptive_page.dart`, `settings_page.dart`, `nexsu_telemetry.dart`, `pubspec.yaml`.
- `nexsu_coach_meal_v7_source_20261206_153602.zip`: `motion_recording.dart`, `barcode_lookup.dart`, `barcode_page.dart`, `voice_coach.dart`, `progress_photo_store.dart`, `training_tasks.dart`, `workout_intelligence_page.dart`, `workout_data_page.dart`, `data_export.dart`, `local_backup_protection.dart`.
- `nexsu_coach_support_feedback_review_patch.zip`: `nexsu_support_service.dart` (email, editable drafts, optional version/device info).

Các file trên không chứng minh console settings, native code hoàn chỉnh hoặc build thực tế. Chưa xác minh legal identity, hosting logs, actual paid Gemini status, age gate, ad SDK ở bản mới nhất, retention config, app review outcome. Các mục này cần owner xác nhận trước khi công bố.
