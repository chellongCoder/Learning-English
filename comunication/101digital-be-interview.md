# Interview Prep — 101Digital (Backend / Fullstack / RN, Banking-Fintech)

Format: mỗi câu có **Talking points** (nói ra, không đọc nguyên văn) + **Real example** (dự án thật, chi tiết cụ thể để trả lời follow-up). Chỗ nào là gap thật thì ghi rõ *(gap)* — trả lời thành thật + bridge sang cái mạnh, đừng bịa.

---

## Phần 1 — React / Frontend Fundamentals

### 1. Cách tối ưu performance của ReactJS
- `memo` / `useMemo` / `useCallback` để tránh re-render và re-compute không cần thiết
- Code-splitting + lazy loading (`React.lazy`, dynamic import) để giảm bundle ban đầu
- Virtualization cho list dài (`FlatList` trong RN với `getItemLayout`, `windowSize`, `removeClippedSubviews`; web thì `react-window`)
- Tránh tạo object/function mới mỗi render (inline style object, arrow function trong JSX) vì phá memo của con
- Normalize state để tránh re-render toàn cây khi update 1 phần tử
- **Real example**: mini-player/full-player ở Mydio — animation vị trí + đồng bộ app-state là bề mặt traffic cao nhất app, phải kiểm soát re-render kỹ để tránh giật khi background/foreground.

### 2. Có dùng `memo` không? Dùng khi nào?
- Có dùng, nhưng không dùng tràn lan — chỉ bọc khi component: (a) nhận props ổn định phần lớn thời gian, (b) render cost đáng kể (list item, chart, complex layout), (c) parent re-render thường xuyên vì lý do không liên quan đến props của con
- Không bọc component quá đơn giản (chi phí so sánh props > chi phí render lại)
- Đi kèm `useCallback`/`useMemo` ở parent để props thực sự stable, nếu không `memo` vô nghĩa

### 3-4. State có 10k objects, update 1 object mà không map lại cả 10k
- Trả lời đúng hướng khách hỏi: **normalize state** — lưu dạng `{ byId: Record<string, Item>, allIds: string[] }` thay vì array
- Update 1 item: `setState(prev => ({ ...prev, byId: { ...prev.byId, [id]: updatedItem } }))` — chỉ tạo lại object cha + 1 entry, không map lại toàn bộ
- Nếu dùng array bắt buộc: dùng `Map` thay `Array` để lookup O(1) theo id, hoặc dùng thư viện immutable-with-structural-sharing (`immer`) để tránh phải viết spread lồng nhau tay
- Ở tầng render: kết hợp với `memo` trên list-item component + `key` ổn định, để chỉ item thay đổi mới re-render, không phải cả list
- **Real example**: Musaic backend — `Song` model với nhiều field, xử lý update trạng thái từng bài hát qua queue processor mà không load lại toàn bộ danh sách; phía credit ledger cũng update 1 record qua `prisma.$transaction` thay vì rewrite toàn bảng.

### 5. Điều kiện để component client-side hay server-side (Next.js) — *(gap: chưa có production Next.js project)*
- Trả lời thật: chưa từng ship Next.js production, nhưng hiểu rõ mô hình RSC
- Nói đúng khái niệm: mặc định Server Component trừ khi cần — state (`useState`), effect (`useEffect`), event handler (`onClick`), browser-only API, hoặc context/hooks phụ thuộc client → phải đánh dấu `'use client'`
- Nguyên tắc chọn: đưa phần tương tác xuống lá cây càng sâu càng tốt (leaf client components), giữ phần fetch data + layout ở server để giảm bundle JS gửi xuống client và tránh waterfall
- **Bridge sang cái đã làm thật**: CMS admin của Musaic (Vue 3 + Vite SSR + Express) tôi tự dựng `entry-server.ts` render HTML trên server rồi hydrate ở client — cùng nguyên lý SSR/hydration, khác framework. Nói thẳng: "Tôi chưa dùng Next.js trong production, nhưng tôi tự tay dựng SSR + hydration boundary cho một Vue 3 app, nguyên lý y hệt, tôi tự tin ramp-up Next.js nhanh."

### 6. Quản lý state — khi nào lift up/down, khi nào để global
- Lift state lên component cha gần nhất chứa mọi consumer cần nó — không lift lên cao hơn mức cần thiết (tránh re-render lan rộng)
- Đẩy state xuống (colocate) khi chỉ 1 component con dùng — giữ state càng gần nơi dùng càng tốt
- Đưa vào global store khi: (a) nhiều màn hình không có quan hệ cha-con cần cùng dữ liệu, (b) dữ liệu cần sống qua unmount/remount của cây UI (session, auth, cart), (c) tránh prop-drilling qua nhiều tầng không liên quan
- **Real example**: MSB Internet Banking — `auth context`, `HTTP client`, navigation state là global (host-app contract dùng chung bởi mọi micro front-end module); còn state riêng từng transaction form (transfer/bill payment) thì colocate trong module đó, không đẩy lên global.

### 7. Access token vs Refresh token
- Access token: sống ngắn (phút), gửi kèm mọi API call, càng ngắn càng giảm rủi ro nếu bị lộ
- Refresh token: sống dài hơn, chỉ dùng để lấy access token mới, không gửi kèm request thường — lưu ở nơi an toàn hơn (HttpOnly cookie trên web, Keychain/Keystore trên mobile)
- Best practice: refresh token rotation — mỗi lần refresh cấp token mới, vô hiệu hóa token cũ, phát hiện được replay attack nếu token cũ bị dùng lại

### 8. Refresh token lỗi thì sao?
- Phân loại lỗi: refresh token hết hạn/revoked → logout, xóa local session, điều hướng về màn hình đăng nhập
- Refresh token lỗi mạng tạm thời → retry có giới hạn, không logout ngay
- Không được để app rơi vào vòng lặp gọi refresh vô hạn — set cờ đang refresh + timeout tối đa

### 9. Tránh gọi refresh token 10 lần khi 10 API cùng trả 401
- Đây là bài toán kinh điển: **single-flight / request deduplication**
- Cách làm: giữ 1 biến `refreshPromise` (hoặc mutex). Request đầu tiên gặp 401 → set cờ đang refresh, tạo `refreshPromise = doRefresh()`. 9 request còn lại thấy cờ đang bật → không gọi refresh mới, mà `await` chung `refreshPromise`, khi xong thì tất cả cùng lấy token mới rồi retry request gốc của mình
- Dùng axios interceptor: queue các request bị 401 vào một mảng callback, khi refresh xong thì flush queue, mỗi request tự retry với token mới
- **Real example (đã xác nhận 100% bằng cách đọc trực tiếp native code — `SessionManager.swift`)**: MSB **không** dùng mô hình "đợi 401 → refresh → retry" ở tầng JS. Cơ chế thật là **chủ động (proactive), chạy ở native, timer-based**:
  ```swift
  private var isRefreshing = false   // ← single-flight guard THẬT, nằm ở native

  private func checkAndRefreshToken() {
    guard let expiryTime = tokenExpiryTime, !isRefreshing else { return }
    let timeUntilExpiry = expiryTime.timeIntervalSinceNow
    if timeUntilExpiry < tokenRefreshThreshold && timeUntilExpiry > 0 { // < 60s
      refreshToken()
    } else if timeUntilExpiry <= 0 {
      triggerLogout(reason: "token_expired")
    }
  }

  private func refreshToken() {
    guard ..., !isRefreshing else { return }
    isRefreshing = true
    authenCoordinator.handleRefreshToken(requestHeader: nil)
      .sink { completion in
        self.isRefreshing = false
        switch completion {
        case .finished: self.updateTokenExpiryTime()
        case .failure: self.triggerLogout(reason: "token_refresh_failed")
        }
      }
  }
  ```
  - Một `Timer` chạy mỗi **15 giây** (`Timer.scheduledTimer(withTimeInterval: 15.0, repeats: true)`), tự decode JWT hiện tại (tách chuỗi theo dấu `.`, base64-decode phần payload, đọc field `exp`) để biết còn bao lâu hết hạn
  - Nếu còn dưới **60 giây** thì chủ động refresh **trước khi hết hạn**, không đợi request nào bị 401 cả
  - `isRefreshing` là boolean guard thật (không phải mutex phức tạp — đủ dùng vì timer chạy tuần tự trên main thread, không có race condition thật sự cần Mutex)
  - Vì refresh luôn xảy ra trước khi hết hạn, trong điều kiện bình thường **token gần như không bao giờ thực sự hết hạn khi đang dùng** → vụ "10 API cùng 401" gần như không xảy ra trong luồng chính; nó chỉ là edge case (mất mạng đúng lúc refresh, app background quá lâu, lệch giờ thiết bị)
  - Thêm 2 cơ chế đi kèm trong cùng file: **inactivity timeout 3 phút** (theo dõi qua `UITapGestureRecognizer` gắn vào key window, chạm bất kỳ đâu cũng reset) và **background timeout 3 phút** (app bị background quá 3 phút → force logout khi quay lại foreground)
  - Khi refresh thất bại thật (native trả lỗi) → `triggerLogout(reason: "token_refresh_failed")`, không có logic retry lại — khớp với hành vi tôi từng thấy ở tầng JS (`handleInvalidRefreshToken` force-logout, không retry) — 2 phát hiện này giờ khớp nhau hoàn toàn, xác nhận đúng luồng
  - **Nếu bị hỏi trực tiếp**: *"MSB không giải quyết bài toán này theo kiểu reactive (401 rồi mới refresh) — họ giải quyết bằng cách phòng ngừa: 1 timer native chạy mỗi 15 giây, tự decode JWT để biết còn bao lâu hết hạn, và chủ động refresh trước 60 giây, có 1 boolean `isRefreshing` làm single-flight guard ở đúng native layer đó. Vì vậy trong vận hành bình thường app hiếm khi để token thực sự hết hạn, nên tình huống '10 API cùng 401' gần như không xảy ra theo thiết kế, chứ không phải vì có code JS xử lý dedupe."*

---

## Phần 2 — Backend / Node

### 10-11. Tech stack backend / Framework NodeJS
- **NestJS** (modular, TypeScript strict) là framework chính — dùng cho Musaic (production, đang chạy)
- Ngoài ra có kinh nghiệm Express (base cho SSR server của Vue CMS)
- ORM: Prisma (Musaic, PostgreSQL) — trước đó có dùng TypeORM/Mongoose ở project khác
- **Real example**: Musaic backend — module hóa theo domain: `songs`, `ai`, `queue`, `credit`, `purchases`, `rewarded-ads`, `notifications`, `internal-admin`; guards/interceptors/filters tách riêng (`auth.guard.ts`, `roles.guard.ts`, `transform.interceptor.ts`, `all-exceptions.filter.ts`)

### 12-13. List invoices chậm — cách tiếp cận
- Đầu tiên xác định chậm ở đâu trước khi sửa mù quáng: profile query (EXPLAIN ANALYZE), đo thời gian network vs DB vs serialize
- Nếu do query: kiểm tra index trên cột filter/sort (status, createdAt, userId), tránh N+1 (dùng `include`/`select` đúng thay vì query lồng trong loop), thêm pagination (cursor-based tốt hơn offset khi data lớn vì offset chậm dần theo trang)
- Nếu do payload: chỉ select field cần dùng ở list view, không trả full object; nếu cần aggregate (tổng tiền, đếm) thì tính ở DB thay vì kéo hết data về tính ở app
- Nếu vẫn chậm ở data lớn: cache tầng list (Redis) với TTL ngắn + invalidate khi có invoice mới, hoặc denormalize 1 bảng summary riêng cho mục đích list/search
- **Real example**: Musaic — `SongTitleOutbox`/`NotificationOutbox` là bảng outbox riêng để xử lý async, tránh phải query join phức tạp lúc runtime; queue xử lý nền qua BullMQ thay vì tính toán đồng bộ trong request.

### 14. Query đã optimize chưa?
- Trả lời cụ thể: có dùng Prisma `select`/`include` có chủ đích, tránh SELECT *; dùng `$transaction` cho các thao tác cần atomic (credit ledger) thay vì nhiều query rời rạc dễ race-condition
- Chưa optimize sâu ở mức index tuning thủ công cho khối lượng lớn (chưa gặp bài toán scale đó ở Musaic vì user base còn nhỏ) — nói thật nếu bị hỏi sâu, đừng bịa số liệu

---

## Phần 3 — React Native cụ thể

### 16. Share về project trước (navigation, state management, ...)
- Chọn kể **MSB Internet Banking** (super-app) hoặc **ABeeCi** (RN upgrade + native module) tùy hướng câu hỏi tiếp theo của interviewer
- MSB: kiến trúc micro front-end — **Module Federation (@module-federation/enhanced) + Re.Pack + Rspack**, mỗi domain nghiệp vụ (account, transfer, bill payment) là 1 module độc lập, load runtime, dùng chung host-app contract (auth, HTTP client, navigation, popup/toast/spinner). Navigation: React Navigation v7. State: Zustand + React Hook Form + Zod cho form-heavy transaction flows
- ABeeCi: tech lead, dẫn dắt nâng cấp RN 0.73.6 lên bản mới trên codebase production đang chạy, custom Expo Modules viết native (FamilyControls/ManagedSettings/DeviceActivity cho iOS Screen Time), tự deploy CodePush server riêng trên GCP VPS sau khi App Center bị khai tử

### 17. Xử lý security như thế nào?
- Token: không lưu plaintext trong AsyncStorage — dùng Keychain (iOS) / EncryptedSharedPreferences hoặc Keystore (Android), hoặc package như `react-native-keychain`
- Certificate pinning cho app tài chính (Alamofire `ServerTrustManager` bên native iOS đã từng cấu hình ở project fintech)
- Input validation ở boundary API (Zod phía RN, class-validator phía NestJS)
- Deep link validation — không trust blindly params từ external link
- **Real example**: Finhay — thiết kế bridge contract cho NFC scan/liveness callback, secure token lifecycle handling, JWT + social SSO; certificate pinning + biometric/local authentication từng cấu hình ở dự án fintech native (ViettelPay Pro, Finhay).

### 18. Zustand vs Jotai vs Redux — *(gap: chưa dùng Jotai)*
- Nói thật: chưa dùng Jotai trong production, nhưng hiểu khác biệt về mô hình
- Redux: single global store, unidirectional, cần boilerplate (action/reducer) nhưng debug tốt (Redux DevTools, time-travel), phù hợp app lớn nhiều team cần convention rõ ràng
- Zustand: store nhỏ gọn, không cần Provider wrapping, API hook-based đơn giản, ít boilerplate hơn nhiều — chọn cho module/feature nhỏ cần state riêng không muốn kéo cả Redux vào
- Jotai (theo hiểu biết, chưa hands-on): atomic state — mỗi atom là 1 đơn vị state độc lập, tránh re-render toàn store như cách global-store truyền thống hay gặp, hợp với bài toán state phân mảnh nhiều (giống cách Recoil hoạt động)
- **Real example**: MSB dùng Zustand cho từng module vì mỗi module là 1 bundle độc lập (Module Federation) — không muốn 1 Redux store khổng lồ chia sẻ giữa các module load runtime khác nhau, dễ version-conflict.

### 19. Kinh nghiệm biometric — viết native trực tiếp hay dùng package?
- Cả hai tùy ngữ cảnh: dùng trực tiếp `LocalAuthentication` (iOS) và `BiometricPrompt` (Android) khi cần custom fallback logic hoặc map error code cụ thể vào event bridge (NativeModules/RCTEventEmitter) cho RN layer đọc được
- Lý do không chỉ dùng package JS wrapper: cần kiểm soát chặt luồng lỗi (user cancel, lockout do sai quá nhiều lần, hardware not available) để hiển thị đúng UX theo yêu cầu nghiệp vụ ngân hàng, package generic đôi khi không expose đủ chi tiết
- **Real example**: Finhay/ViettelPay Pro — Keychain Services + LocalAuthentication (iOS), BiometricPrompt (Android) trong luồng xác thực fintech.

### 20. NativeWind — *(gap: chưa dùng)*
- Trả lời thật: chưa dùng NativeWind, dùng `StyleSheet.create` + design token theo theme file
- Hiểu concept: NativeWind mang Tailwind utility class vào RN, compile thành style object lúc build — lợi ích là tốc độ viết UI nhanh, đồng nhất token qua className thay vì object rời rạc
- Nếu được hỏi "sẵn sàng học không" → có, vì bản chất vẫn build ra style object giống cách đang làm, chỉ khác cú pháp khai báo

### 21. Xử lý crash như thế nào?
- Crash reporting: Sentry / Firebase Crashlytics tích hợp ngay từ đầu, không phải lúc có crash mới thêm
- Symbolication: đảm bảo upload source map/dSYM đúng build để stack trace đọc được thay vì minified
- Error boundary ở tầng screen để 1 crash không kéo sập toàn app, có fallback UI + log lên Sentry kèm context (user id, screen, action cuối)
- Redact thông tin nhạy cảm trước khi log (không log token/PII ra crash report)
- **Real example**: Musaic backend có interceptor redact credential trước khi ghi log; nhiều project RN/Flutter dùng Sentry (`sentry_flutter`, Firebase Crashlytics ở ViettelPay Pro/MyClip).

### 22. "What's wrong with the test? How you solve it?" — câu hỏi dạng xem code snippet
- Đây thường là câu hỏi live-code, chuẩn bị sẵn khung trả lời chung, không học thuộc câu cụ thể:
  - Test phụ thuộc implementation detail thay vì behavior → fix bằng cách test qua public API/output, không assert vào internal state
  - Test async thiếu `await`/`act()` → race condition, test pass giả (false positive)
  - Thiếu reset mock giữa các test (`jest.clearAllMocks()` trong `beforeEach`) → test sau bị ảnh hưởng bởi state của test trước
  - Snapshot test quá rộng, brittle, không nói lên được cái gì thật sự thay đổi
- **Real example**: Musaic có 28 spec suites, ví dụ `purchases.service.spec.ts` mock `$transaction` bằng callback injection để test transaction logic mà không cần DB thật; `rewarded-ads.service.spec.ts` test refund logic.

---

## Phần 4 — Banking / Fintech System Design (khối câu hỏi lớn nhất)

### 23. Nếu lead NextJS cho mobile banking/fintech, cấu trúc app thế nào? — *(gap: dùng framework tương tự, không phải Next.js)*
- Nói thật về gap trước, rồi trả lời kiến trúc chung (áp dụng được cho Next.js hoặc bất kỳ SSR framework nào):
  - Feature-based folder structure (không chia theo layer components/hooks/utils dùng chung cho mọi domain)
  - Server Components cho data-fetch nặng (account summary, transaction history), Client Components chỉ ở lá cây tương tác (form nhập chuyển khoản, nút xác nhận OTP)
  - BFF layer (route handler) làm lớp trung gian gọi core banking API, không để client gọi thẳng service nội bộ
  - Auth qua middleware kiểm tra session ở edge trước khi vào route bảo mật

### 24. Nếu build luồng chuyển tiền quốc tế trong RN, cấu trúc user journey từ quote đến xác nhận thanh toán ra sao?
- Bước: nhập số tiền + currency → gọi API lấy quote (tỷ giá, phí, thời gian dự kiến) → chọn beneficiary (hoặc thêm mới) → review toàn bộ thông tin (không cho sửa ngầm sau bước này) → xác thực (OTP/biometric) → submit → màn hình trạng thái (pending/processing) → tracking
- Quote có TTL ngắn (tỷ giá đổi liên tục) — hết hạn phải re-quote trước khi cho confirm, tránh user confirm với tỷ giá cũ
- Idempotency key cho bước submit — network retry hoặc double-tap không được tạo 2 giao dịch
- Tách rõ state machine của giao dịch (draft → quoted → reviewing → authenticating → submitted → settled/failed) để UI luôn biết đang ở bước nào, xử lý resume nếu app bị kill giữa chừng
- **Real example**: Finhay — luồng eKYC có tính chất tương tự (nhiều bước tuần tự, không cho quay lại giữa chừng bằng back gesture — dùng replacement-flow navigation để chặn back không an toàn); ViettelPay Pro có luồng waiting/pending payment record với retry cho giao dịch fail/pending.

### 25. Thiết kế beneficiary management để giảm gian lận và lỗi người dùng
- Xác thực beneficiary mới bằng bước riêng (không gộp chung vào lúc chuyển tiền) — cooling period hoặc xác thực OTP riêng khi thêm beneficiary mới, đặc biệt với beneficiary lần đầu chuyển số tiền lớn
- Hiển thị rõ tên người nhận đã verify từ ngân hàng đích (confirmation of payee) trước khi cho submit — giảm lỗi gõ sai số tài khoản
- Giới hạn/rate-limit số beneficiary mới thêm trong khoảng thời gian ngắn — dấu hiệu gian lận thường thêm nhiều beneficiary liên tiếp rồi rút tiền
- Soft-delete + audit trail cho mọi thay đổi beneficiary (ai sửa, khi nào) — không cho xóa cứng dữ liệu phục vụ điều tra sau này

### 26. Thiết kế onboarding có KYC, chụp giấy tờ, liveness detection — (câu mạnh nhất, đúng Finhay)
- Guided capture: hướng dẫn từng bước chụp mặt trước/sau giấy tờ, validate blur/glare/crop ngay trên device trước khi upload để giảm reject rate ở server
- NFC read (với giấy tờ có chip) chạy song song hoặc sau bước chụp, cần thiết kế bridge round-trip rõ ràng vì thao tác NFC là native, kết quả trả về JS qua event callback
- Liveness: mở SDK native (do yêu cầu anti-spoofing phải chạy native, không thể làm thuần JS), nhận callback kết quả (pass/fail/retry) qua bridge
- Navigation: dùng replacement-flow ở các bước nhạy cảm để chặn back-navigation không an toàn (không cho quay lại bước capture sau khi đã submit)
- Rollout: đằng sau Remote Config để bật/tắt theo tỷ lệ, có fallback về luồng native cũ nếu luồng mới có vấn đề — giảm rủi ro khi release
- **Real example**: đây chính xác là những gì tôi làm ở Finhay — thiết kế contract NFC scan / liveness open-result / completion-cancel round-trip giữa JS và native view controller, enforce replacement-flow navigation, migration có kèm phased rollout + rollback path.

### 27. Các biện pháp bảo mật bắt buộc cho app ngân hàng
- Secure storage: Keychain/Keystore, không AsyncStorage/SharedPreferences plaintext cho token/PII
- Certificate pinning để chống MITM, đặc biệt trên mạng công cộng
- Token rotation: access token ngắn hạn, refresh token rotate mỗi lần dùng, phát hiện reuse
- Session timeout: tự động logout sau X phút không hoạt động, đặc biệt sau khi app vào background
- Root/jailbreak detection, ngăn screenshot ở màn hình nhạy cảm (OTP, số dư), obfuscate build release

### 28. Lưu access token, refresh token, dữ liệu nhạy cảm ở đâu trên iOS/Android?
- iOS: Keychain Services (kSecClassGenericPassword), có thể kèm `kSecAttrAccessible` phù hợp (chỉ unlock khi device mở khóa)
- Android: Keystore-backed EncryptedSharedPreferences, hoặc Keystore trực tiếp cho key material
- Không bao giờ lưu trong AsyncStorage/SharedPreferences thường (plaintext), không log ra console/crash report
- **Real example**: Keychain Services/KeychainSwift (iOS), thiết kế secure token lifecycle handling ở Finhay.

### 29. Nếu lead RN cho banking/fintech — cấu trúc app + kiến trúc
- Feature-first, không chia theo layer dùng chung (tránh 1 thư mục `components/` khổng lồ cho mọi domain)
- Clean Architecture nhẹ: domain (business rule thuần) → data (API/repository) → presentation (UI + state) — tách rõ để test được domain logic không cần mock UI
- Với quy mô super-app: cân nhắc micro front-end (Module Federation/Re.Pack) nếu nhiều team làm độc lập, cần deploy module riêng không phải rebuild toàn app
- Native bridge layer tách riêng module, không rải NativeModules code khắp nơi — có 1 lớp interop rõ ràng (giống contract tôi thiết kế ở Finhay/ABeeCi)
- **Real example**: MSB (micro front-end thật, đang chạy production) + Finhay (native interop layer) — 2 mảnh ghép đúng câu hỏi này.

### 30. Test platform trước khi release — chi tiết luồng, verify money transfer, đảm bảo không vỡ tính năng cũ
- Trước release: unit test cho business logic (tính phí, tỷ giá, validate limit), integration test cho luồng API quan trọng (Jest + supertest phía backend), test thủ công theo checklist cho các luồng tiền thật trên môi trường UAT/Pilot trước khi lên Prod
- Verify money transfer: test case cụ thể cho biên (số tiền = limit, = 0, âm, vượt limit), test idempotency (double-submit), test rollback khi 1 bước giữa chừng fail (đã trừ tiền người gửi nhưng chưa cộng người nhận thì sao)
- Regression: chạy qua nhiều môi trường tuần tự (DEV → SIT → UAT → Pilot → Prod) trước khi full rollout, kèm feature flag để tắt nhanh nếu phát hiện vấn đề sau khi lên Prod
- **Real example**: MSB release qua DEV/SIT/UAT/Pilot/Prod; Musaic có 28 spec test cho credit ledger + refund logic (đúng dạng "test biên cho tiền").

### 31. Build platform chuyển tiền từ đầu — kiến trúc tổng thể, các thành phần chính
- Client (mobile/web) → BFF/API Gateway → các service: Quote service (tỷ giá/phí), Transaction service (state machine giao dịch), Beneficiary service, KYC/Identity service, Notification service, Ledger service (double-entry, atomic)
- Ledger là trái tim hệ thống — mọi thay đổi số dư phải qua transaction atomic, không bao giờ update trực tiếp 1 số dư mà không kèm bút toán đối ứng
- Async cho phần không cần đồng bộ ngay (notification, reconciliation) qua queue (BullMQ hoặc tương đương) — tránh block luồng chính chờ side-effect
- Outbox pattern để đảm bảo at-least-once delivery cho event quan trọng (đã publish transaction thành công thì notification/webhook chắc chắn được gửi dù service phụ có die giữa chừng)
- **Real example**: chính là kiến trúc backend Musaic tôi tự xây — BullMQ cho async pipeline, transactional outbox (`SongTitleOutbox`/`NotificationOutbox`) + recovery worker cho at-least-once delivery, credit ledger atomic qua `prisma.$transaction` với refund idempotent (guard bằng `creditsRefundedAt`). Khác domain (music generation vs money transfer) nhưng nguyên lý ledger + outbox + async worker là y hệt.

### 32. Business process / feature cần cho luồng thanh toán
- Từ góc nhìn user: nhập/chọn người nhận → xem quote (phí, tỷ giá, thời gian) → review → xác thực → xác nhận → theo dõi trạng thái → lịch sử giao dịch → hỗ trợ (khiếu nại, tra soát)
- Feature không thể thiếu: beneficiary management, transaction limit theo role/tier, notification trạng thái real-time, retry cho giao dịch fail, export/statement, dispute/complaint flow
- **Real example**: ViettelPay Pro có đúng các mảnh này — waiting/pending payment records, transaction history có filter + retry cho giao dịch fail/pending, batch payment.

### 33. Đã từng làm production support chưa? Kể 1 incident đã xử lý
- **Real example thật**: ViettelPay Pro — refactor luồng payment quanh 1 shared base view controller để giảm logic lặp lại giữa module pending và history; MSB — production issue triage qua các môi trường DEV/SIT/UAT/Pilot/Prod là một phần công việc thường xuyên
- Khung trả lời khi kể incident: (1) triệu chứng quan sát được, (2) cách khoanh vùng (log, Sentry/Crashlytics, so sánh version trước/sau), (3) fix tạm thời (rollback/feature flag) để giảm impact ngay, (4) fix gốc rễ sau, (5) thêm gì để tránh lặp lại (test case, alert, monitoring)
- *Lưu ý*: nếu chưa có incident cụ thể nhớ rõ chi tiết số liệu, đừng bịa số — kể đúng những gì nhớ được, tập trung vào cách tư duy hơn là con số.

### 34. Sau khi deploy, làm sao phát hiện và fix lỗi nhanh?
- Structured logging (JSON logs, correlation id theo request) — không log dạng text tự do khó grep
- Crash/error tracking real-time (Sentry/Crashlytics) với alert threshold, không phải chờ user report
- Health check endpoint (Terminus trong NestJS) để biết service còn sống, kết hợp uptime monitoring
- Feature flag/Remote Config để tắt nhanh 1 tính năng có vấn đề mà không cần release lại
- **Real example**: Musaic backend có Terminus health check, Helmet + rate limiting, credential-redaction logging interceptor; Finhay dùng Remote Config cho phased rollout kèm rollback path.

### 35. Vấn đề kỹ thuật khó nhất từng gặp — Transaction signing double-submit ở MSB Digibank
**Bối cảnh**: MSB Digibank là super-app — host app (shell) expose 1 tập capability dùng chung cho các remote module độc lập load qua Module Federation, gọi là `outerDomainService` (bao gồm spinner, popup, bottom sheet, toast, và `onTransfer` — capability ký giao dịch). Nhiều team khác nhau sở hữu module transfer/payment riêng, tất cả đều gọi chung 1 bridge `onTransfer` này.

**Cơ chế signing thật**: không phải OTP SMS. Facade JS tên `onTransfer(data)` gọi xuống native, mở 1 signing journey dựa trên **FIDO** (khóa gắn với thiết bị, enroll qua biometric/PIN, ký payload giao dịch), trả về `SigningState { status: 'success' | 'error' | 'back', code, message, data }`. Nền tảng định danh/ký giao dịch là **Backbase** — app import thẳng `Backbase`, `BackbaseIdentity`, `PaymentOrderClient3Gen2` (SDK domain "Payment Order" của Backbase, xác nhận cái được ký chính là lệnh chuyển khoản serialize thành JSON) — không phải SDK tự viết from scratch.

**Method thật ở tầng native (đã đọc trực tiếp `AuthenticationJourney+Networking.swift`, đúng cái dễ bị hỏi xoáy nhất)**:
- Facade JS gọi là `onTransfer`, nhưng bên trong nó gọi native method tên **`onTransferTouch(_ postOrderDict: String, onSuccess:, onFailure:)`** — không phải `onTransfer` như tên facade. Native method thật đặt trong extension `AuthenticationJourney+Networking.swift`, không nằm trong `AuthenticationJourney.swift` chính (file đó chỉ xử lý login/session/token)
- Bên trong `onTransferTouch`: gắn OpenTelemetry span (`"MSBAuthentication - onTransferTouch"`) kèm payload, set `X-User-Context` qua `SharedClass.sharedInstance.getXUserContext()`, rồi gọi `MSBReactNetworkService.requestSigning(with: postOrderDict)` — 1 Combine publisher, DI resolve qua `Resolver` — đây mới là nơi thật sự kích hoạt ceremony ký FIDO, nhưng implementation của `requestSigning` không có source trong app repo (nằm trong framework biên dịch sẵn) — nếu bị hỏi sâu hơn nữa thì trả lời thật: "tầng network-signing cụ thể nằm trong 1 service nội bộ compiled sẵn, tôi biết rõ contract gọi vào/ra nhưng không có visibility vào implementation bên trong"
- Bridge signature khá lạ: success dùng `RCTResponseSenderBlock` (kiểu callback), failure dùng `RCTPromiseRejectBlock` (kiểu promise) — không phải cặp resolve/reject chuẩn của RN, nhưng JS vẫn `await` được nhờ layer facade tự bọc lại
- Android: `androidAuthentication.startTransactionSigning(data: RequestOrder)` — tách field ra 4 tham số riêng (`url, headers, body, method`) gọi xuống `IdentityBackbaseModule.startTransactionSigning(...)`, native trả về **raw JSON string** (`Promise<string>`), JS phải tự `JSON.parse(rs) as SigningState` — khác iOS ở chỗ Android trả string thô, JS tự parse, còn iOS JS cũng tự `JSON.parse(rs)` từ kết quả `onTransferTouch` (cả 2 platform thực ra đều parse JSON ở tầng JS, không có bên nào native trả object đã parse sẵn — điểm này cần sửa lại so với lần trước tôi nói iOS "trả thẳng object đã parse")
- Cả 2 nền tảng đều xử lý `redirect_to_branch` (khi native báo phải ra quầy giao dịch) bằng cách gọi `domainService2.gotoAtmAndBranchStack()` — rule chung, không phải khác biệt
- iOS có riêng `TransactionSigningMockService.swift` để mock luồng signing lúc dev/test local; Android không có file mock tương đương ở cùng vị trí

**FIDO thật hoạt động thế nào — có 2 lớp, và đã tìm ra đúng chỗ server gửi challenge về (từ chính file mock của Backbase)**:
- **Lớp 1 — enrollment ở login**: `MSBAuthenticationManagementService.swift` có hàm `onSecondLogin` với comment gốc *"Second login with Fido (biometric or passcode)"* — lần đăng nhập đầu dùng username/password (`onFirstLogin`), từ lần 2 trở đi thiết bị đã enroll 1 cặp khóa FIDO (private key nằm trong Secure Enclave, không rời máy), mở khóa qua Face ID/Touch ID/passcode
- **Lớp 2 — dùng lại khóa đó để ký giao dịch**: `onTransferTouch` → `requestSigning`, không tạo khóa mới, chỉ ký thêm 1 challenge khác gắn với `postOrderDict` (nội dung giao dịch cụ thể)
- **Chỗ server gửi challenge về — tìm thấy trong `TransactionSigningMockService.swift`** (file mock do chính Backbase cung cấp kèm SDK, endpoint có chữ `transaction-signing-mock` ngay trong path nên chắc chắn không phải server production thật, nhưng cho thấy đúng shape của protocol thật):
  ```swift
  // POST .../transaction-signing-mock/confirmation
  let challenges = bodyDict["challenges"] as? Array<Dictionary<String, Any>>
  let scope = challenges.first?["scope"] as? String        // "confirmation:<id>"
  let confirmationId = scope.replacingOccurrences(of: "confirmation:", with: "")
  ```
  Có **2 kiểu** (đúng thuật ngữ của Backbase, thấy rõ qua tên 2 hàm trong file mock):
  - **Out-of-Band (OOB)**: gọi 1 endpoint riêng "tạo confirmation" kèm payload giao dịch → server trả JSON chứa `challenges[].scope` dạng `"confirmation:<id>"` ngay trong response 200 bình thường → client lấy id đó đưa vào SDK ký FIDO, ký xong gửi kết quả lên server đối chiếu
  - **Inband**: gọi thẳng API nghiệp vụ thật (submit giao dịch) → nếu server thấy cần xác thực thêm, trả về **HTTP 401 dạng "reauth challenge"** đặc biệt (không phải 401 hết hạn token thông thường) → SDK Backbase (`MSDK`) tự nhận diện qua `response.msdk_underlyingError()` + mã lỗi `BBIDErrors.errorForceAborted`, tự mở luồng ký FIDO tại chỗ, ký xong tự retry lại request gốc — toàn bộ trong suốt với JS/app code
- **Giới hạn thành thật**: `msdk_underlyingError()` và `rootCause()` (2 hàm được gọi trong file mock) **không có definition ở đâu trong repo app** — verify qua Swift Package Manager (`Package.resolved`): package `backbase-identity-ios` được resolve từ `gitlab-dso.msb.com.vn/msb/dbp-retail/mobile/super-app/library/backbase-identity-ios` — 1 repo nội bộ riêng của team platform "super-app" MSB, không có trên máy này. Nên trả lời đúng mức: *"Tôi xác nhận được đúng shape của protocol (challenges array, 2 chế độ inband/OOB) từ chính file mock Backbase cung cấp, và xác nhận được implementation thật nằm ở 1 package riêng (`backbase-identity-ios`) do team platform nội bộ MSB maintain — nhưng không có source của package đó để đọc tiếp."*

**Cái khó**: vì `onTransfer` là 1 bridge duy nhất được share cho nhiều team độc lập gọi vào, rủi ro double-submit không phải lý thuyết — nó là rủi ro cấu trúc: nếu 1 module con không tự guard, user bấm confirm 2 lần liên tiếp (double-tap, hoặc bấm lại vì tưởng lần đầu không ăn do mạng chậm) có thể kích hoạt 2 phiên native signing đồng thời cho cùng 1 giao dịch.

**Cách xử lý**: coi lời gọi vào bridge dùng chung này là single-flight ở tầng contract — lock theo transaction reference trước khi gọi `onTransfer`, không cho gọi lần 2 cho đến khi promise của lần gọi trước resolve (success/error/back), và truyền yêu cầu này xuống các team tiêu thụ bridge vì đây là hợp đồng chung tôi sở hữu ở tầng host. Song song đó phải map từng mã lỗi native cụ thể thành UX đúng: `txn048` = lệch giờ giữa thiết bị và server (chữ ký FIDO nhạy thời gian, lệch giờ là chữ ký invalid ngay) → hiển thị popup giải thích riêng thay vì lỗi chung chung; `txn049` = session/device bị thu hồi giữa lúc đang ký → buộc force-logout và báo caller quay lại thay vì cho resume.

**Vì sao khó thật sự**: đây không phải bug bắt được bằng unit test thông thường — nó chỉ lộ ra khi có hành vi người dùng thật (bấm nhanh 2 lần, mạng chập chờn) xuyên qua ranh giới module mà mình không kiểm soát hết, và lỗi native trả về chỉ là mã code phải tự map ngược ra ý nghĩa nghiệp vụ.

### 36. Feature tự hào nhất đã build cho banking/payment app — Transaction-signing bridge ở MSB Digibank
**Script nói (tiếng Anh, ~50-60 giây, tập nói to trước khi phỏng vấn):**

> "The feature I'm most proud of is the transaction-signing bridge I own inside a super-app architecture at a bank I worked with — MSB Digibank. The app is built as a host shell with many independently-built modules loaded through Module Federation, each owned by a different team, and every one of those modules needs a way to trigger bank-grade transaction signing when a customer confirms a transfer.
>
> I designed and own that shared bridge — the contract that lets any of those independent teams call into a FIDO-based native signing flow without needing to know anything about how it works underneath. That meant handling real edge cases correctly: distinguishing a device clock-skew error from an actual revoked session, force-logging a user out safely when a signing session was revoked mid-transaction, and making sure that shared entry point couldn't be abused into firing two signing sessions for the same transfer.
>
> What I'm proud of is that this wasn't just a feature screen — it's infrastructure other teams build on, in a live banking app, and getting the contract right meant the whole platform got safer, not just one screen."

**Ý chính đứng sau (đã verify bằng code thật, dùng để trả lời follow-up):**
- `outerDomainService` là host-shared contract expose cho nhiều remote module độc lập (Module Federation) — `onTransfer` là 1 trong các capability dùng chung, không phải chỉ 1 team dùng
- Native bridge thật (`onTransferTouch` → `MSBReactNetworkService.requestSigning`) mở luồng ký FIDO qua Backbase Identity SDK — có 2 chế độ inband/out-of-band, field `challenges[].scope` dạng `"confirmation:<id>"`
- Xử lý đúng edge case theo mã lỗi thật: `txn048` (lệch giờ thiết bị/server — chữ ký FIDO nhạy thời gian) khác hẳn `txn049` (session/device bị thu hồi giữa lúc ký) — 2 lỗi khác nhau cần UX khác nhau, không gộp chung
- Double-submit risk (đã kể ở câu 35) chính là rủi ro phải lường trước khi thiết kế bridge dùng chung này

**Vì sao tách biệt được với câu 35 (hardest problem)**: câu 35 kể về CÁI KHÓ (double-submit là rủi ro cấu trúc phải giải quyết), câu 36 kể về GIÁ TRỊ tạo ra (1 bridge dùng chung cho nhiều team, làm cả platform an toàn hơn chứ không chỉ 1 màn hình) — 2 góc nhìn khác nhau trên cùng 1 hệ thống, không lặp lại nhau khi kể.

**Nhắc qua Finhay (không đi sâu)**: *"Tôi cũng từng làm việc tương tự ở mảng bảo mật cao tại Finhay — luồng eKYC có NFC và liveness check — nhưng bridge ký giao dịch ở MSB là cái tôi nắm chắc nhất ở tầng code."* Dùng câu này nếu interviewer hỏi thêm "còn project banking nào khác không" — không tự ý đi sâu vào chi tiết Finhay vì 1 số phần (native NFC/liveness bridge cụ thể, social SSO) chưa verify được từ code trên máy.

### 37. Role-based transfer limit (boss 500k, employee 200k) — implement thế nào? "Second layer" là gì?
- Layer 1 (request-time check): middleware/guard kiểm tra limit theo role ngay khi submit request — chặn sớm nhất có thể, giảm tải downstream
- Layer 2 (background reconciliation job): 1 job chạy định kỳ (cron hoặc queue delayed job) để: (a) đối soát tổng giao dịch trong ngày/tháng của user với hạn mức tích lũy (không chỉ check từng giao dịch riêng lẻ mà phải cộng dồn), (b) tự động hết hạn các giao dịch pending quá lâu, (c) phát hiện bất thường (nhiều giao dịch nhỏ lách limit) để cảnh báo
- Role/limit nên lưu ở bảng cấu hình riêng (không hardcode), có audit log khi thay đổi limit của user nào đó
- **Real example**: BullMQ processor + guard pattern đã dùng ở Musaid (`roles.guard.ts` cho role check ở request-time, BullMQ cho job nền) — áp dụng đúng mô hình 2 lớp này, chỉ khác domain.

---

## Ghi chú chuẩn bị trước phỏng vấn

- 3 gap thật cần thừa nhận thẳng nếu bị hỏi sâu: **Next.js production**, **Jotai**, **NativeWind** — trả lời thật + bridge sang cái tương đương đã làm, đừng cố diễn.
- Câu 35/36 (hardest problem / proudest feature) nên chọn trước 1 câu chuyện cụ thể, tập nói thành tiếng 1-2 lần trước khi phỏng vấn — đừng để đến lúc đó mới nghĩ.
- Câu 33 (production incident) nếu không nhớ số liệu chính xác, nói theo cách tư duy xử lý, không bịa con số cụ thể (dễ bị hỏi xoáy tiếp).
