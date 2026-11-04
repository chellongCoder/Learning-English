# Mobile Architecture Interview: English Speaking Practice

Source content: `Mobile_Architecture_Interview_Review.md` (Vietnamese review notes).
Language bank: `speakfun-english-it-professionals-structures.md` (S#) and `speakfun-english-it-professionals-vocabulary.md` (V#).

How to use this file:

1. Read the question aloud. Cover the model answer and answer in 45 to 60 seconds.
2. Record yourself. Compare with the model answer, then check which structures you skipped.
3. Second pass: answer again using at least 2 structures from the "Use" line.
4. Third pass: answer without looking at anything, in 30 to 40 seconds.
5. Open the **Code anchor** under the question and say one sentence that points at it ("In Musaic, ..."). Interviewers remember a file name more than a definition.

Notation: `S135` means structure #135 "It depends on...". `V7` means vocabulary #7 "Robust". Bold words are vocabulary from your list.

Code anchors: every block under a question comes from a repo on this machine and gives `file:line`. Where no repo has an example, the block says so; say those answers as general knowledge.

Honesty rule for the project stories (Part 9): only claim what you actually did. The review notes flag Finhay (Flutter side only, native NFC lives elsewhere) and ABeeCi (`newArchEnabled=false` on the upgrade branch). Practice those answers exactly as written.

---

## Part 1. Warm-up

**Q1. Can you briefly introduce your role and what you work on?**
Use: S32, S33, S34

> My main responsibility is building and maintaining mobile apps for company products in several domain such as banking, finance, entertainment and consumer products. I work on React Native, Flutter and native iOS, and I often **integrate** native SDKs behind a clear bridge. A typical day involves reviewing pull requests, working on a feature, and **troubleshooting** issues on real devices. I really enjoy the point where cross-platform code meets native code, because that is where the hardest design decisions are.

> **Project anchor (CV, Professional Experience).** Current role: **NetComm Wireless, 06/2026 to now**, working on **Aurora**, a React Native companion app for networking hardware with custom native modules for BLE, Wi-Fi provisioning and mDNS (CV lines 275-285). Past examples to mention: **MSB Digibank** (React Native super-app), **Finhay** (Flutter), **ViettelPay Pro** (native iOS), **Aimoji / Aixercise** (own native apps on both stores).
Note: there is no Aurora code on this machine, so for Aurora you speak from the CV and memory, and for the other projects you can open the file.

**Q2. What is the biggest challenge in your work?**
Use: S35, S48, S102

> One challenge is keeping a hybrid app **reliable** when native and JavaScript or Dart run on different threads. One challenge we faced was callbacks arriving after a screen was already closed. As a result, I always check whether the screen is still mounted and cancel listeners when they are not needed.

> **Code anchor.** `Flutter/ai_image_to_music_generator/lib/main.dart:411` (Musaic)
```dart
Future<void> _startPushThenWelcomePromo(BuildContext context) async {
  final push = di.sl<PushNotificationService>();
  await push.ensurePermissionRequested();
  unawaited(push.registerCurrentDevice());
  if (!context.mounted) return;          // the screen may be gone after the await
  await context.read<WelcomePromoCubit>().load();
}
```
Đọc code: sau mỗi `await`, widget có thể đã bị đóng, nên phải check `context.mounted` trước khi chạm UI. Finhay có luật y hệt trong `CLAUDE.md` của repo.

**Q3. Why do you think this role is a good fit for you?**
Use: S115, S116

> I think this role is a good fit because I have shipped apps on native, Flutter and React Native, so I understand the **trade-offs** of each. I believe I can contribute by designing clean architecture and by owning the bridge between the product UI and native modules.

> **Project anchor.** Native: ViettelPay Pro (ObjC/Swift), Aimoji and Aixercise (Kotlin, SwiftUI). Flutter: Finhay, Musaic. React Native: **Aurora (NetComm, React Native 0.80)**, MSB Digibank, ABeeCi, Mydio, MyClip. Every project here is in the Master CV; all except Aurora also have code on this machine you can open.

---

## Part 2. Mobile architecture fundamentals

**Q4. Which architecture pattern do you use by default, and why?**
Use: S136, S131, S132, S135

> I default to MVVM with a Clean Architecture split. The advantage of MVVM is that the ViewModel does not depend on the UI framework, so I can unit test it easily. One downside is that **bindings** can be hard to debug if you overuse them. But it depends on the feature. A domain layer earns its place when the business rules are real, like a transfer flow, not for a screen that just renders one API response.

> **Code anchor.** `Flutter/ai_image_to_music_generator/lib/src/features/music_generation/` (Musaic)
```
music_generation/
  domain/   entities/  repositories/music_repository.dart      <- abstract class MusicRepository
  data/     datasources/  models/  repositories/music_repository_impl.dart
  presentation/bloc/music_generation_bloc.dart
  application/.gitkeep                                          <- empty on purpose
```
Aimoji (iOS) uses MVVM with the iOS 17 `@Observable` macro: `ios/Runner/ViewModels/AimojiViewModel.swift:7`. Aixercise keeps its session state machine in `SessionController.kt` (ALIGNING, HOLDING, COMPLETED).
Nói với code: "In Musaic every feature is split into domain, data and presentation, but the `application` folder is empty, because I did not need use cases there." (Xem Q6.)

**Q5. Explain the dependency rule in Clean Architecture.**
Use: S37, S41, S126

> The solution involves three layers: domain, data and presentation. A key aspect is that outer layers depend on inner layers, never the opposite. The domain layer contains entities, use cases and repository interfaces, and it does not import Flutter, UIKit or Retrofit. A typical example is the DTO and mapper: they live in the data layer, so the domain never knows about JSON.

> **Code anchor.** `.../music_generation/domain/repositories/music_repository.dart:1-9` (Musaic)
```dart
import 'package:dartz/dartz.dart';
import '../entities/song_generate_ticket.dart';      // only entities and dartz

abstract class MusicRepository {
  Future<Either<String, SongGenerateTicket>> generateMusic({ ... });
}
```
Implementation lives in the data layer: `data/repositories/music_repository_impl.dart:17` (`class MusicRepositoryImpl`, takes `remoteDataSource`). I counted the imports in all `features/*/domain` folders: only `dartz`, `equatable`, `freezed_annotation` and other entities. No `dio`, no Flutter. That is the dependency rule, visible in the import list.

**Q6. When is Clean Architecture overkill?**
Use: S135, S101, S138, S139

> It depends on the complexity of the business logic. For a small project or a screen that only calls one API and shows the result, a use case that forwards one line is **overkill**. In that case, I let the ViewModel call the repository directly. For a large project with complex rules, like banking or fintech, I would keep the full domain layer.

> **Code anchor.** `.../presentation/bloc/music_generation_bloc.dart:14,33` (Musaic)
```dart
final MusicRepository repository;          // :14  the BLoC talks to the repository directly
...
final ticketResult = await repository.generateMusic( ... );   // :33  no use case in between
```
Đọc code: không có file `*usecase*` nào trong Musaic, thư mục `application/` chỉ có `.gitkeep`. Đây là ví dụ thật của "domain layer vừa đủ": entity và repository interface thì giữ, use case một dòng thì bỏ.
Contrast: MSB (banking) có nhiều rule hơn nên giữ domain đầy đủ.

**Q7. What is the difference between MVVM and MVI? Where does BLoC fit?**
Use: S128, S129, S130

> The main difference is how state is handled. In MVVM the ViewModel exposes state and the view binds to it. In MVI there is one single state, and every change goes through an intent and a reducer. Both options can separate UI from logic, but MVI is more predictable and easier to debug, with more **boilerplate**. BLoC is close to MVI: events go in, one state stream comes out.

> **Code anchor.** `Flutter/Finhay-Flutter/lib/login/bloc/login_bloc.dart:20-23` (Finhay)
```dart
on<LoginUsernameChanged>(_onUsernameChanged);
on<LoginPasswordChanged>(_onPasswordChanged);
on<LoginSubmitted>(_onSubmitted);
on<LoginBiometrics>(_onLoginBiometrics);
```
Events go in, one state stream comes out: that is BLoC, close to MVI. Not MVI by the book, because the state is split in classes and not reduced by a single `reduce()`.
Contrast (MVVM style): Aixercise `SessionController.kt:93` holds `phaseState = mutableStateOf(SessionPhase.ALIGNING)` and the Compose UI reads it directly.

**Q8. Dependency injection: container or service locator?**
Use: S128, S132, S137

> The key difference is whether dependencies are **explicit or implicit**. With constructor injection, a class declares what it needs in its constructor signature, so its dependencies are part of its public contract. A DI container like Hilt or Swinject builds that dependency graph and fails fast, at compile time or at startup. With a service locator like `get_it`, the class pulls its dependencies from a global registry inside its body, so they are implicit. It is shorter to write, but you cannot tell what a class needs from its signature, a missing registration only fails at runtime, and tests have to register fakes into global state and reset it afterwards.
>
> In practice they are not mutually exclusive. In the Flutter codebase I worked on at Finhay, `get_it` is used at the composition root: each BLoC is registered with its repositories passed through the constructor, so the classes themselves stay on constructor injection. The pattern I try to avoid is calling the locator inside the class, like a BLoC with an empty constructor and a field initialized from `getIt()`. It works, but the dependencies are hidden. So I treat the locator as an assembly tool rather than something classes call, and I enforce that more strictly as the team grows.

> **Code anchor.** `Flutter/ai_image_to_music_generator/lib/src/core/dependency_injection.dart:105-116` (Musaic)
```dart
sl.registerFactory(() => EditNameCubit(authRepository: sl()));     // composition root
sl.registerLazySingleton<AuthRepository>(
  () => AuthRepositoryImpl(sl(), sl(), sl(), sl(instanceName: kRefreshAuthApi), sl()),
);
```
and the class itself, `features/settings/presentation/cubit/edit_name_cubit.dart:20`:
```dart
EditNameCubit({required AuthRepository authRepository}) : _authRepository = authRepository
```
`sl` (get_it) is only used where objects are assembled. The cubit receives its repository through the constructor: explicit dependency.
Anti-pattern (Finhay BLoC template, `.skills/finhay-flutter/flutter-skill.md`): `final XxxRepository _repo = getIt();` inside the class, so the constructor says nothing about what it needs. Also in MSB iOS: `Resolver.optional(MSBAuthenticationNavigation.self)` (`MSBAuthenticationManagementService.swift:136`), which fails at runtime if it was never registered.

**Q9. How do you handle errors across layers?**
Use: S125, S142

> We should avoid throwing exceptions across layers. I model errors as a result type, like `Either<Failure, T>` in Dart or `Result<T>` in Kotlin and Swift. If the request fails, I handle it at the repository boundary and map it to a specific failure. The presentation layer then shows a specific message, not a generic "something went wrong".

> **Code anchor.** `.../music_generation/data/repositories/music_repository_impl.dart:40-45` (Musaic)
```dart
try {
  final model = await remoteDataSource.generateMusic(request);
  return Right(model);
} catch (e) {
  return Left(e.toString().replaceAll('Exception: ', ''));
}
```
and the consumer, `edit_name_cubit.dart:30-35`: `result.fold((error) => emit(... error ...), (_) => emit(... success ...))`.
Honest note: in Musaic the failure type is a `String`, not a sealed `Failure`. So say "I map errors at the repository boundary" and not "to a typed failure". The typed version exists in Finhay: the BLoC template catches `ApiException` and emits an error state with `errorCode`, `traceId` and `exceptionType`.

---

## Part 3. Native iOS

**Q10. What is the difference between `weak` and `unowned`?**
Use: S128, S91, S101

> The main difference is what happens when the object is gone. A `weak` reference is optional and ARC sets it to `nil`, so I handle that with a `guard let`. An `unowned` reference is non-optional, and if the object has already been deallocated, reading it **crashes**, because it is a dangling reference. That is dangerous in async code: a network callback can arrive after the screen is gone, and the crash only shows up under certain timing. So I default to `weak`, and I only use `unowned` when two objects have tied lifetimes, like a card that can never outlive its customer.

> **Code anchor.** `ReactNative/msb/msb-digibank/ios/Main View/MainViewModel.swift:151-152` (MSB, native iOS)
```swift
transactionSigningMockService.startInbandConfirmation(parameter: nil) { [weak self] result, statusCode in
    guard let self = self else { return }       // object gone: leave quietly
    switch result { ... }
}
```
The same file has `[unowned self]` only in commented-out code (lines 44 and 103). `unowned` is not used in the live code of my repos, which matches the answer: default to `weak`.
Also: `native/ai_emoji_keyboard/app/ios/StickerKeyboard/StickerKeyboardViewController.swift:278` (`DispatchWorkItem { [weak self] in`), and ViettelPay Pro in Objective-C: `__weak JobsStatusViewController *weakSelf = self;` (`JobsStatusViewController.m:239`).

**Q11. What is a retain cycle and how do you fix it?**
Use: S86, S99, S141

> A retain cycle happens when object A holds B and B holds A, so the reference count never reaches zero. The most common case is a closure that captures `self`. To fix this, I use `[weak self]` in the closure. To prevent this, delegates are always declared as `weak var`.

> **Code anchor.** `native/ai_emoji_keyboard/app/ios/StickerKeyboard/StickerKeyboardViewController.swift:328` (Aimoji)
```swift
deleteRepeatTimer = Timer.scheduledTimer(withTimeInterval: 0.45, repeats: false) { [weak self] _ in
    ...
}
```
Đọc code: view controller giữ `deleteRepeatTimer`, timer giữ closure, closure mà capture `self` mạnh thì thành vòng khép kín. `[weak self]` cắt vòng.
Delegate version, ViettelPay Pro (ObjC): the request object holds its delegate weakly, `__weak typeof(request.bpDelegate) bpDelegate;` (`native/viettelpaypro_ios/Classes/Managers/APIClient/APIClient.m:1753`), so a request and its view controller do not keep each other alive.

**Q12. What is the difference between `@StateObject` and `@ObservedObject`?**
Use: S128, S126

> The main difference is ownership. `@StateObject` is owned by the view, so it is not recreated when the view re-renders. `@ObservedObject` is passed in from outside, so the view does not own it. A typical example is a screen that creates its own ViewModel: I use `@StateObject` there.

> **Code anchor.** `native/ai_emoji_keyboard/app/ios/Runner/RunnerApp.swift:6` and `ViewModels/AimojiViewModel.swift:7` (Aimoji)
```swift
@Observable
final class AimojiViewModel: NSObject { ... }      // AimojiViewModel.swift:7-8

@State private var viewModel = AimojiViewModel()    // RunnerApp.swift:6
```
Honest note: there is no `@StateObject` in my repos. Aimoji targets the iOS 17 `@Observable` macro, where `@State` owns the model. `@StateObject` is the pre-iOS 17 way to say the same thing (the view owns it and it survives re-renders). Say that, and the answer still holds.

**Q13. How would you share data between the main app and a widget?**
Use: S37, S87, S91

> The solution involves an App Group. App extensions like widgets run in a separate process, so they cannot read the main app's memory or its normal storage. I put shared data in a shared container, or in `UserDefaults(suiteName:)`. I had to make sure that no secrets are stored there, because tokens belong in the Keychain.

> **Code anchor.** `native/ai_emoji_keyboard/app/ios/Shared/StickerStore.swift:25-26` and `StickerSharedConfig.swift:10` (Aimoji)
```swift
FileManager.default.containerURL(
    forSecurityApplicationGroupIdentifier: StickerSharedConfig.appGroupIdentifier)   // "group.com.algorz.aimoji.app"
```
The keyboard extension and the app are different processes, so they meet in this shared container.
ABeeCi (Screen Time widget): entitlements declare `group.com.algorz.abeeci.app` (`screentimewidgetExtension.entitlements:7`), but the widget code reads `UserDefaults(suiteName: "group.com.hisoft.tbd.app")` (`screentimewidget.swift:26,74,81`). A mismatch like this fails silently (no crash, just `nil`). Worth re-checking before you tell this story.

---

## Part 4. Native Android

**Q14. What is the difference between a configuration change and process death?**
Use: S128, S101, S106

> The main difference is what survives. On a configuration change, like rotation, the Activity is recreated but the ViewModel survives. On process death, the OS kills the whole process, so the ViewModel is gone too. It is safer to put anything the user cannot lose into `SavedStateHandle` or persistent storage.

> **Code anchor.** None in my repos. `grep` for `SavedStateHandle`, `rememberSaveable` and `onSaveInstanceState` in Aimoji and Aixercise returns nothing.
What exists: Aimoji's `AimojiViewModel : AndroidViewModel` (`.../ui/AimojiViewModel.kt:22`), which survives rotation but not process death.
Say it as general knowledge, and if asked, admit you have not needed `SavedStateHandle` yet because the sticker data lives on disk.

**Q15. StateFlow or SharedFlow?**
Use: S128, S126

> The main difference is that `StateFlow` always holds a current value, so it is a good replacement for `LiveData` for UI state. `SharedFlow` has no current value, so I use it for one-shot events, like navigating or showing a toast. A typical example is a login screen: loading and errors in `StateFlow`, the navigation to the home screen in `SharedFlow`.

> **Code anchor.** None for `StateFlow` or `SharedFlow`: Aimoji and Aixercise use Compose state instead.
```kotlin
var themeMode by mutableStateOf(settings.themeMode)     // AimojiViewModel.kt:28
var pendingRoute by mutableStateOf<String?>(null)       // AimojiViewModel.kt:37  (a one-shot event kept as state)
private val phaseState = mutableStateOf(SessionPhase.ALIGNING)   // SessionController.kt:93
```
`pendingRoute` is the interesting one: a navigation event stored as nullable state, which is the thing `SharedFlow` is meant to avoid (it has to be cleared by hand). Use it as the "why SharedFlow exists" example.

**Q16. How do you run background work on Android?**
Use: S122, S123, S127

> It depends on the work. The first option is a foreground service for work the user can see and that needs to keep running, like music playback with ExoPlayer and MediaSession. The second option is WorkManager for guaranteed work that can be deferred, like syncing or uploading logs. For work tied to one screen, a coroutine in `viewModelScope` is enough, and it is cancelled when the screen goes away.

> **Code anchor.** `ReactNative/mydio_mobile/android/app/src/main/java/com/ttvas/vastestbilling/Service/PlayerService.java` (Mydio)
```java
public class PlayerService extends Service implements Player.Listener {   // :88
    ...
    mediaSessionCompat = new MediaSessionCompat(this, "media_notification"); // :647
    ...
    startForeground(1, notificationMobile);                                  // :1435
}
```
Foreground service plus MediaSession for background playback. WorkManager example: `native/Aixercise/app/src/main/java/com/algorz/aixercise/usage/ReminderWorker.kt:38` (`CoroutineWorker`, periodic, 15-minute floor).

**Q17. How do you store a token securely on Android?**
Use: S101, S90, S142

> It is safer to keep keys in the Android Keystore and store the token with `EncryptedSharedPreferences`. We should avoid plain `SharedPreferences`. This can allow attackers to read the token on a rooted device or from a backup. For sensitive actions I also use `BiometricPrompt` with a `CryptoObject`, so the biometric check is tied to a real key.

> **Code anchor.** `ReactNative/tbd-frontend/src/modules/react-native-alphadex-screentime/android/.../SecurePinStore.kt:18-28` (ABeeCi)
```kotlin
val masterKey = MasterKey.Builder(ctx).setKeyScheme(MasterKey.KeyScheme.AES256_GCM).build()
return EncryptedSharedPreferences.create(ctx, PREFS_NAME, masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM)
```
The parent PIN is stored this way (comment in the file: "PIN never stored plain text"). In Flutter, Musaic wraps `flutter_secure_storage` with `AndroidOptions(storageCipherAlgorithm: AES_GCM_NoPadding)` (`core/storage/app_secure_storage.dart:23-27`). I did not find `BiometricPrompt` with a `CryptoObject` in my Android code, so keep that sentence as knowledge, not as experience.

---

## Part 5. Flutter

**Q18. How is Flutter different from React Native at the UI level?**
Use: S128, S40, S133

> The main difference is how the UI is drawn. Flutter paints its own UI with its own engine, Impeller, so it looks the same on both platforms. React Native uses real native components, so it feels more native. Flutter is designed to be consistent. The trade-off is that anything platform-specific, like NFC or a vendor SDK, has to come back through a platform channel.

> **Code anchor.** `Flutter/Finhay-Flutter/lib/vnsc/account/ekyc/cccd/view/cccd_empty_page.dart:59-60` (Finhay)
```dart
const OptionalMethodChannel(kMethodChannel).invokeMethod("gotoNFCV2");
```
That one line is the trade-off: the Flutter UI cannot read the NFC chip, so it calls out to native through a platform channel. In React Native the same need appears in MSB as `NativeModules.AuthenticationJourney.onTransferTouch(...)`.

**Q19. Explain the three trees in Flutter.**
Use: S37, S41

> The solution involves three trees. The widget tree is configuration: it is immutable and cheap, and it is rebuilt all the time. The element tree holds the position and the lifecycle, and it is reused. The render object tree does layout and painting, which is the expensive part. A key aspect is that `BuildContext` is actually the Element.

> **Code anchor.** `Flutter/ai_image_to_music_generator/lib/main.dart:411` (Musaic)
```dart
if (!context.mounted) return;
```
`BuildContext` is the `Element`, so `context.mounted` asks "is my element still in the tree?". That is the three-tree model showing up in everyday code.

**Q20. How do you avoid UI jank when parsing a large JSON in Flutter?**
Use: S99, S38, S102

> To fix this, I move the work off the main isolate with `compute()` or `Isolate.run()`. Isolates do not share memory, so they talk through messages, and the UI thread stays free. This allows us to keep animations smooth. As a result, there is no frame drop while a large response is being parsed.

> **Code anchor.** `Flutter/ai_image_to_music_generator/lib/src/core/utils/image_compression_utils.dart:61-64` (Musaic)
```dart
// Decode in isolate to avoid blocking the UI thread
final processedBytes = await Isolate.run(
  () => _processImage(originalBytes, config),
);
```
Finhay does the same for photo cropping: `lib/vnsc/camera/view/take_photo_card_id_page.dart:624` (`compute(_cropJpegInIsolate, ...)`). The function must be top-level or static, as the comment at `image_compression_utils.dart:108` says.

**Q21. Which state management would you choose in Flutter?**
Use: S135, S137, S130

> It depends on the size of the app. For local state in one widget, `setState` is enough. For a large app that needs clear event and state separation and easy tests, I recommend BLoC or Cubit. I usually compare them based on testability and boilerplate. Riverpod is a good choice when I want compile-time safety and no dependency on `BuildContext`.

> **Project anchor.** I used each option in a real app: **BLoC** in Finhay (`login_bloc.dart`), **Cubit** in Musaic (`edit_name_cubit.dart`), **MobX** in QRCheckin (`mobx`, `flutter_mobx` in `pubspec.yaml`), **Riverpod** in Raise (`flutter_riverpod: 2.3.6`), **Provider** in EPS (per the CV).
`buildWhen` for fewer rebuilds: `Finhay-Flutter/lib/module/smart_otp/view/smart_otp_view.dart:48,83,111`.

---

## Part 6. React Native

**Q22. What is the difference between the old bridge and JSI?**
Use: S128, S38

> The main difference is how JavaScript talks to native. The old bridge serialized everything to JSON and sent it asynchronously in batches. With JSI, JavaScript holds a direct reference to a native object and can call it synchronously. The main benefit is lower overhead, and TurboModules and Fabric are both built on top of it.

> **Code anchor.** `ReactNative/myclip_mobile/android/app/src/main/java/com/viettel/myclip/MyClipsAppModule.java:90,104` (MyClip, RN 0.67, old architecture)
```java
@ReactMethod(isBlockingSynchronousMethod = true)   // :90  a synchronous call, only possible with a blocking trick on the old bridge
@ReactMethod                                       // :104 the normal async, serialized call
```
Đọc code: kiến trúc cũ, mọi `@ReactMethod` đi qua bridge, tham số bị serialize; muốn gọi đồng bộ phải đánh dấu `isBlockingSynchronousMethod`. JSI bỏ giới hạn này.

**Q23. What does the New Architecture include?**
Use: S37, S104

> The solution involves four parts. JSI is the base. TurboModules load native modules lazily and are type-safe. Fabric is the new renderer. Codegen generates native code from a TypeScript spec. The main benefit was better startup and fewer bridge bottlenecks. New Architecture is the default from React Native 0.76, and around 0.82 you can no longer turn it off.

> **Code anchor.** `ReactNative/tbd-frontend/android/gradle.properties:39` and `package.json` (ABeeCi, local checkout)
```
newArchEnabled=false
"react-native": "0.77.1"
```
Prepare for this question: the New Architecture exists in this project but is switched off. See Q40 for the answer.

**Q24. How do you optimize a slow `FlatList`?**
Use: S92, S98, S99

> I started by finding out what is slow, because I usually ask myself whether the problem is rendering or the data. To fix this, I use a stable `keyExtractor`, `getItemLayout` when the item height is fixed, and a smaller `windowSize`. I also wrap items with `React.memo`. For animation, I run it on the UI thread with Reanimated so the JS thread does not block it.

> **Code anchor.** `ReactNative/mydio_mobile/src/home/presentation/components/PodcastSuggestions/PodcastSuggestions.tsx:34-40` (Mydio)
```tsx
<FlatList
  data={podcasts}
  horizontal
  renderItem={({item}) => <PodcastSuggestionItem {...item} />}
  keyExtractor={item => String(item.id)}
  showsHorizontalScrollIndicator={false}
```
Honest note: these lists set a stable `keyExtractor`, but I did not find `getItemLayout` or `windowSize` in them, so describe those as the next steps you would take, not as things already done.

**Q25. What can and cannot be updated with OTA?**
Use: S129, S142

> Both CodePush and EAS Update can ship fixes quickly, but only for the JS bundle and assets. You cannot update native code. We should also avoid changing the nature of the app, because Apple and Google policies do not allow it. For anything native, a new store release is required.

> **Code anchor.** `ReactNative/tbd-frontend/package.json` (ABeeCi): `"react-native-code-push": "^8.3.1"`.
OTA means the JS bundle and assets only. The Master CV also says the CodePush server was self-hosted on Google Cloud, so you can speak about the release channel, not just the client SDK.

---

## Part 7. Hybrid and native communication

**Q26. How does a hybrid app call native code?**
Use: S121, S126, S128

> The process usually starts with a method call from Dart or JavaScript with some parameters. The data is serialized, native receives it, does the work, like calling an SDK or opening a screen, and returns a result or an error. A typical example in Flutter is `MethodChannel` for one call and `EventChannel` for a stream of events. In React Native, the equivalent is a TurboModule that returns a Promise.

> **Code anchor.** Flutter side, `Flutter/Finhay-Flutter/lib/main.dart:104,131` and `survey_ekyc_page.dart:71` (Finhay):
```dart
const OptionalMethodChannel(kMethodChannel).invokeMethod("gotoNFCV2");
```
React Native side, `ReactNative/msb/msb-digibank/src/services/NativeModuleService.tsx` (MSB):
```ts
onTransactionSigning = (data: RequestOrder): Promise<SigningState> => {
  if (Platform.OS === 'ios') return iOSAuthentication.onTransfer(JSON.stringify(data));
  else return androidAuthentication.startTransactionSigning(data);
};
```
ABeeCi uses the Expo Modules DSL: `Name("ExpoSettings")`, `Events("onChange")`, `AsyncFunction(...)`, `self.sendEvent("onChange", [...])` (`src/modules/expo-settings/ios/ExpoSettingsModule.swift:11-33`). `AsyncFunction` runs off the JS thread, `sendEvent` is the stream.
Aurora (NetComm, CV only, no code here): a custom native module `react-native-esp-provisioning` for ESP-IDF BLE provisioning, plus Wi-Fi join through `NEHotspotConfiguration` on iOS and the Android Wi-Fi APIs.

**Q27. What are the risks of a platform channel or native module?**
Use: S85, S91, S100

> One risk is threading: native handlers often run on the main thread, so heavy work blocks the UI. Another risk is **serialization** cost. This can be dangerous for big data, so I pass a file path, not the bytes. To reduce this risk, we should also cancel listeners and ignore results that arrive after the screen is closed.

> **Code anchor.** Three real mitigations:
- File path, not bytes: `MusicRepository.generateMusic({ List<String>? imagePaths, String? recordedAudioPath, ... })` (`music_repository.dart:9-19`, Musaic).
- Heavy work off the UI thread: `compute(_cropJpegInIsolate, ...)` (`take_photo_card_id_page.dart:624`, Finhay).
- Main-queue setup on iOS: `@objc public static func requiresMainQueueSetup() -> Bool { return true }` (`ReactNative/msb/msb-digibank/ios/Services/ExposeFunctionForRN/AuthenticationJourney.swift:30`, MSB).
- Aurora (CV only): resumable BLE setup with checkpointing, and BLE teardown with timeout guards when the user switches saved devices, to remove UI hangs (CV lines 357 and 361).

**Q28. How do you design a bridge contract?**
Use: S37, S87, S94

> A bridge is a contract, not just a function call. I define the method names, the payload shape, every error code, and who owns navigation. I had to make sure iOS and Android return the same shape, because the platforms often differ. I worked with the native team to map each native error code to a specific UX, not one generic message.

> **Code anchor.** `ReactNative/msb/msb-digibank/src/services/models/NativeState.ts:59-64` (MSB), the contract that both platforms return:
```ts
export interface SigningState {
  status: 'success' | 'error' | 'back';
  code?: string;
  message?: string;
  data?: string | null;
}
```
The two native entry points are different on purpose, and the JS facade hides it (`NativeModuleService.tsx`, see Q26):
- iOS: `onTransferTouch(_ postOrderDict: String, onSuccess:, onFailure:)` in `AuthenticationJourney+Networking.swift:15`, one JSON string in.
- Android: `startTransactionSigning(data.url, data.headers, data.body, data.method)` in `AndroidAuthenExposedModule.ts:50`, four parameters in.
Error codes are mapped in `DomainService.tsx:236-` (for example `txn048`, a clock mismatch, gets its own popup, and `txn049` forces a logout).

**Q29. What happens if two callers hit the same bridge method at the same time?**
Use: S86, S99, S141

> The issue seems to come from a shared entry point with no protection. For example, a token refresh can run twice. To fix this, I use a single-flight pattern: one flag or one shared Promise, so the second caller waits for the first result. To prevent this, I add that guard at the bridge level, not in every screen.

> **Code anchor.** Native single-flight, `ReactNative/msb/msb-digibank/ios/Services/ExposeFunctionForRN/SessionManager.swift:261-283` (MSB):
```swift
private func checkAndRefreshToken() {
  guard let expiryTime = tokenExpiryTime, !isRefreshing else { return }
  ...
  if timeUntilExpiry < tokenRefreshThreshold && timeUntilExpiry > 0 { refreshToken() }   // under 60 s
}
private func refreshToken() {
  guard ..., !isRefreshing else { return }
  isRefreshing = true
  ...
}
```
Flutter variant, `Flutter/Finhay-Flutter/lib/vnsc/shared/my_api_client.dart:361-367` (Finhay): `needRenewAccessToken` compares the request's `Authorization` header with the token currently stored, and skips the refresh if another request already renewed it.
Honest note: MSB's JS side declares `export const authMutex = new Mutex()` (`SystemService.tsx:174`) but I found no `.acquire(` call anywhere. The guard that works is the native one.

**Q30. Why use type-safe tools like Pigeon or Codegen?**
Use: S38, S75

> The main benefit is that the compiler checks the contract. Pigeon generates code from a Dart declaration, and Codegen does the same from a TypeScript spec. This allows us to catch a mismatched method or type at build time, not in production. It is also straightforward to keep two platforms in sync.

> **Code anchor.** What type safety would have prevented:
- `const OptionalMethodChannel(kMethodChannel).invokeMethod("gotoNFCV2");` (`cccd_empty_page.dart:59`, Finhay). The method name is a plain string, and a typo compiles fine. Pigeon would generate this call from one Dart declaration.
- `const rs: string = await IdentityBackbaseModule.startTransactionSigning(...); JSON.parse(rs) as SigningState` (`AndroidAuthenExposedModule.ts:52-59`, MSB). The `as SigningState` cast is unchecked. A Codegen spec would type it.
I did not use Pigeon or Codegen myself, so present this as the improvement you would make.

---

## Part 8. Native vs Hybrid

**Q31. When would you choose native over cross-platform?**
Use: S137, S126

> I think native is a better choice when the feature is tied closely to the OS. A typical example is Screen Time, widgets, app extensions, NFC or CarPlay. It is also better for heavy media, like real-time camera or video editing, and when a required vendor SDK, like eKYC or transaction signing, only exists in native.

> **Code anchor.**
- **Screen Time (ABeeCi):** `ReactNative/tbd-frontend/src/modules/expo-settings/expo-screen-time/ios/ExpoScreenTimeModule.swift`, plus the shield and widget extensions that share state through an App Group (`ScreenTimeShield.entitlements`, `screentimewidgetExtension.entitlements`). No cross-platform library covers these.
- **Heavy media (MyClip):** `ReactNative/myclip_mobile/android/.../VTKaraModule.java`, `MyClipsAppModule.java` (`@ReactMethod`) with Swift/Objective-C++/Kotlin and FFmpeg.
- **Aixercise:** moved from Flutter to native because the Flutter camera preview did not render frames in release builds (`native/Aixercise/README.md`, "native Android rewrite").

**Q32. When would you choose Flutter or React Native?**
Use: S138, S139, S133, S134

> For a small team that needs to launch fast on both platforms, I would choose cross-platform. It is a good fit for apps that are mostly forms, lists and API calls, like a banking dashboard or e-commerce. React Native is easier for a JS team and supports OTA. Flutter is more powerful for a consistent custom UI, but it needs Dart skills and does not have official OTA.

> **Code anchor.** **Musaic** (Flutter): forms, lists, audio and in-app purchase in one codebase, with `audio_service` and `just_audio` for background playback (`pubspec.yaml`). **MSB Digibank** (React Native): banking dashboard modules shipped as micro front-ends. Both are "mostly forms, lists and API calls", with native pieces only where needed.

**Q33. If I ask you to choose for a new banking app, how do you decide?**
Use: S98, S140, S68

> In practice, I would ask six questions. How much of the app needs deep native APIs? Does the required SDK exist for Flutter or React Native? What is the team good at? Do we need OTA? Is it greenfield or inside an existing app? Who will maintain it in three years? So just to summarize: it is rarely native versus hybrid. I would put the product UI in one cross-platform codebase and keep hardware and native-only SDK parts in native modules behind a bridge.

> **Code anchor.** Aimoji is a real decision story (`native/ai_emoji_keyboard/app`, git log):
- It started in Flutter, and the log shows `2026-09-17 feat: native Kotlin/Compose rewrite`, then `2026-09-18 Phase 4 screens: port all 7 Compose screens to SwiftUI`.
- Reason: the product is a keyboard (`EmojiInputMethodService.kt` on Android, a Keyboard Extension on iOS). Those surfaces are native by definition.
Use it as "I did not choose by habit, I moved when the product needed OS-level surfaces." 
Aurora (CV only) is the same logic: BLE GATT, mDNS discovery and Wi-Fi join are OS-level APIs, so the React Native app depends on native modules for them.

---

## Part 9. Project stories (STAR format)

Structure for each story: Situation (S80, S81, S82), Task (S87), Action (S92, S95, S99), Result (S102, S103, S105), Lesson (S106, S107).

**Q34. Tell me about a time you worked on a bridge between JavaScript and native. (MSB Digibank)**

> I'd like to talk about a project where we built a super-app in React Native. The project was about loading independent modules at runtime with Module Federation. The host app exposed a service to those modules, and a transfer had to be signed natively. The JS side had one facade function, but iOS accepted one JSON string, while Android accepted the URL, headers, body and method separately. I had to make sure the JS layer hid that difference. Both platforms returned a raw JSON string, so the JS side parsed it in one place. What I learned was that the hybrid layer should normalize the platform differences, so the feature code never sees them.

> **Open before the interview.** `ReactNative/msb/msb-digibank/src/services/NativeModuleService.tsx` (the facade), `ios/Services/ExposeFunctionForRN/AuthenticationJourney+Networking.swift:15` (`onTransferTouch`), `src/services/handle-native-modules/android/AndroidAuthenExposedModule.ts:50` (`startTransactionSigning`), `src/services/DomainService.tsx` (`outerDomainService` exposes `onTransfer` to the micro-apps).

**Q35. Tell me about a time you handled a security-sensitive flow. (MSB Digibank, session and token)**

> At that time, I was working on session handling in the native iOS layer. The goal was to refresh the token before it expired, without refreshing twice. A timer ran every 15 seconds, decoded the JWT expiry, and refreshed when less than 60 seconds were left. An `isRefreshing` flag prevented duplicate refreshes. We also separated error codes: a device clock that does not match the server is a different case from a revoked session, and each has its own UX. The main benefit was that the security logic stayed in native, and the user got a clear message in each case.

> **Open before the interview.** `ReactNative/msb/msb-digibank/ios/Services/ExposeFunctionForRN/SessionManager.swift`: timer every 15 s (`Timer.scheduledTimer(withTimeInterval: 15.0, repeats: true)`), `decodeTokenExpiry` reads the JWT `exp`, `tokenRefreshThreshold = 60`, `isRefreshing` guard, plus inactivity and background timeouts of 180 s.

**Q36. Tell me about a time native code was the only option. (ABeeCi / MyClip)**

> I'd like to talk about a time when JavaScript was not enough. For ABeeCi, we needed Screen Time, which means FamilyControls and ManagedSettings, plus a shield extension and a widget. I wrote custom Expo modules for it, and the app and the extensions shared state through an App Group. For MyClip, a video editor, I built the bridge in Swift, Objective-C++, Kotlin and FFmpeg, because heavy media processing has to run natively. What I learned was that React Native works well for the product UI, as long as the hardware parts stay in native.

> **Open before the interview.** ABeeCi: `src/modules/expo-settings/expo-screen-time/ios/ExpoScreenTimeModule.swift`, `ios/ScreenTimeShield/`, `ios/screentimewidget/`. MyClip: `android/app/src/main/java/com/viettel/myclip/MyClipsAppModule.java`. Check the App Group name in the widget before telling the story (see Q13).

**Q37. Tell me about a decision you made under a technical constraint. (ABeeCi upgrade)**

> We decided to upgrade React Native first and keep the New Architecture disabled for the moment. One challenge was that some native libraries and our custom modules were not compatible yet. By separating the version upgrade from the New Architecture migration, each risk shipped on its own. The plan was to check every library, move the custom modules to TurboModules or Expo Modules, and enable the New Architecture before the version where the legacy architecture is removed.

> **Open before the interview.** `ReactNative/tbd-frontend/android/gradle.properties:39` (`newArchEnabled=false`) and `package.json` (`react-native 0.77.1`, `react-native-code-push ^8.3.1`). Your CV says the upgrade went to 0.81, but this local checkout shows 0.77.1, so confirm which branch the story refers to.

**Q38. Tell me about your experience with biometrics. (ViettelPay Pro and Finhay)**

> In ViettelPay Pro, a native iOS app, I called `LAContext` directly. Before showing Face ID, I checked four states: ready, not enrolled, locked out, and not supported. After a successful check, the PIN was read from the Keychain. In Finhay, a Flutter app, I used the `local_auth` package, and I used a MethodChannel to save the enrollment result on the native side. The main difference is that on native I have full control, while in Flutter I choose between a package and a custom channel, depending on how much control the feature needs.

> **Open before the interview.** ViettelPay Pro: `native/viettelpaypro_ios/ThirdParty/SimpleTouch/SimpleTouch.swift` (`LAContext`, `canEvaluatePolicy`, `evaluatePolicy`), `Classes/ViewControllers/FingerPrint/FingerPrintViewController.m` (the four `statusTouchID` cases and the Keychain write after the PIN succeeds). Finhay: `lib/vnsc/profile/bloc/profile_bloc.dart` (`local_auth`, `authenticate(...)`, and `invokeMethod("setUpOnBiometric", ...)`).

**Q39. What was your role in the Finhay NFC flow? (answer carefully)**

> I designed the Flutter side of the flow: the call into native through a MethodChannel and the orchestration of the steps. The native NFC and liveness implementation lives in a separate module, which another team owned. I worked with that team to agree on the method names, the payload and the error codes.

> **Open before the interview.** Only the Flutter call site exists in the repo: `lib/vnsc/account/ekyc/cccd/view/cccd_empty_page.dart:59`. The matching handler for `gotoNFCV2` is not in the Android or iOS folders of `Finhay-Flutter`, so do not describe native code you cannot show.

---

## Part 10. Tricky follow-up questions

**Q40. Why is `newArchEnabled` false in your upgrade branch?**
Use: S95, S85, S100

> We decided to upgrade first to get fixes and to meet compliance, and keep the New Architecture off for the moment. Some native libraries and custom modules were not compatible yet. One risk is merging two big changes in one release, so I separated them. To reduce this risk, we planned to migrate the custom modules and enable the flag before the legacy architecture is removed.

> **Code anchor.** `ReactNative/tbd-frontend/android/gradle.properties:39`: `newArchEnabled=false`, with `react-native 0.77.1` in `package.json`.

**Q41. Where is a Flutter-to-native call slow?**
Use: S126, S101

> It is slow in two places. The first is serialization of large data. The second is switching threads. A typical example is passing an image as bytes through a channel. It is safer to pass the file path and let native read it.

> **Code anchor.** Musaic passes file paths, not bytes: `imagePaths`, `recordedAudioPath` (`music_repository.dart:10,18`). Finhay moves the crop to an isolate instead (`take_photo_card_id_page.dart:624`).

**Q42. Where do you store tokens?**
Use: S101, S142, S90

> It is safer to use secure storage on every platform. On iOS, the Keychain. On Android, the Keystore with `EncryptedSharedPreferences`. In a hybrid layer, `flutter_secure_storage` or `react-native-keychain`. We should avoid `UserDefaults`, `AsyncStorage` and plain `SharedPreferences`, because this can allow attackers to read the token.

> **Code anchor.** Musaic: `core/storage/app_secure_storage.dart:19-34` (`IOSOptions(accessibility: KeychainAccessibility.first_unlock)`, `AndroidOptions(... AES_GCM_NoPadding)`). ABeeCi Android: `SecurePinStore.kt:18-28` (`EncryptedSharedPreferences`). ViettelPay Pro iOS: `Classes/Managers/Keychain/KeychainWrapper.m` (`kSecClassGenericPassword`).

**Q43. What if the callback arrives after the screen is closed?**
Use: S125, S141

> To prevent this, I check that the screen is still mounted before touching the UI. In Flutter that is `context.mounted` after every `await`. In React Native, I check that the component is still mounted. On the native side, I cancel the listener when it is no longer needed, and the app ignores stale results.

> **Code anchor.** `Flutter/ai_image_to_music_generator/lib/main.dart:411`: `if (!context.mounted) return;` after `await push.ensurePermissionRequested();`. Finhay's `CLAUDE.md` makes the same check mandatory after any `await`, `Timer` or `stream.listen`.

**Q44. What is one weakness you are working on?**
Use: S118, S119, S120

> One weakness I'm working on is that I sometimes go too deep into technical details in the first answer. In the past, I used to explain every layer before answering the question. Now I give a short answer first, then offer to go into detail if the interviewer wants it.

---

## Part 11. Rapid-fire (answer in 1 to 2 sentences)

Say each answer aloud, then check against the key point.

| # | Question | Key point | Where I saw it |
|---:|---|---|---|
| 1 | Why MVVM instead of MVC on iOS? | MVC puts everything into the ViewController; MVVM moves state to a ViewModel that does not depend on UIKit, so it is testable. | - |
| 2 | Can the domain layer know about JSON? | No. DTO and mapper belong to the data layer. | Musaic `features/*/domain` imports only dartz, equatable, freezed |
| 3 | What is unidirectional data flow? | Events go up, state comes down, the UI never changes state by itself. | - |
| 4 | What is the Repository pattern? | One access point for data; it hides whether data comes from cache or network. | Musaic `MusicRepository` (`music_repository.dart:8`) |
| 5 | Where does the heavy work go on iOS? | A global queue or `async/await`; all UI updates stay on the main thread. | - |
| 6 | What does `@MainActor` do? | It guarantees the code runs on the main thread. | - |
| 7 | What is Secure Enclave? | Dedicated hardware that holds a private key; the app never reads the raw key. | - |
| 8 | What is an ANR? | The main thread is blocked for more than 5 seconds. | - |
| 9 | How do you avoid a context leak? | Do not hold an Activity context in a singleton; use `applicationContext` for long-lived objects. | - |
| 10 | Why not `GlobalScope`? | It is not tied to a lifecycle; use `viewModelScope` or `lifecycleScope` for structured concurrency. | - |
| 11 | What does R8 need from you? | Keep rules for classes used by reflection, JNI or a bridge. | - |
| 12 | JIT vs AOT in Flutter? | JIT in debug for hot reload; AOT in release for speed. | - |
| 13 | Why `const` widgets? | Flutter can reuse them and skip rebuilds. | - |
| 14 | What is Hermes? | A mobile-optimized JS engine that precompiles bytecode at build time: faster startup, lower memory. | - |
| 15 | What is a Pigeon? | A tool that generates type-safe platform channel code from a Dart declaration. | - |
| 16 | `FlutterEngine` cache in add-to-app? | Cache the engine so the first Flutter screen opens without delay. | - |
| 17 | Hybrid UI plus native features, why? | Share the product UI in one codebase, keep hardware and vendor SDKs native. | - |
| 18 | What do you pin and why? | Certificates, to protect against a man-in-the-middle; important for banking apps. | Finhay `my_api_client.dart:86-92` (`SecurityContext` with trusted certificates) |
| 19 | Which Android target must you watch? | The new target API each year (for example API 35) and 16 KB page size for native `.so` libraries. | - |
| 20 | Why separate navigation from the view? | A Coordinator or router owns navigation, so the view does not decide where to go. | - |

---

## Part 12. Self-check checklist

- [ ] I can answer Q4, Q22, Q28, Q33 in under 60 seconds without notes.
- [ ] I used at least one comparison structure (S128 to S137) in each technical answer.
- [ ] I used at least one risk structure (S85, S91, S100, S141) in the bridge answers.
- [ ] Each story (Q34 to Q39) has a clear result and a lesson (S102 to S106).
- [ ] I can pronounce: architecture, scalable, robust, intermittent, serialize, retain cycle, concurrency, `unowned`.
- [ ] I did not claim anything outside what I really built (Finhay native NFC, ABeeCi New Architecture).

## Next drill

- Record Q4, Q22, Q28, Q33 and Q40 as one 5-minute mock interview, then listen for filler words and long pauses.
- Convert the Part 9 stories to 90-second versions: Situation 15s, Action 45s, Result 20s, Lesson 10s.
- Ask a partner or an AI to interrupt with a follow-up after each answer, using Part 10.
