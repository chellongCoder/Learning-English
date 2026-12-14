# Finative React Native Technical Interview Prep

> Role in the JD: React Native Developer (Middle - Senior), fully remote in Vietnam
> Project: mobile banking app for an international bank, English-speaking client team
> Round: technical interview
> My angle: an engineer who cares about the product. Two main themes run through every answer: **user experience** and **security**. Two supporting themes: **performance** (users feel it as UX) and **an AI-assisted workflow with human review** (how I work). Leadership comes at the end.

---

## 0. Before the call

- [ ] Fix the CV: `1/1026` in the MSB project, the Finhay vs MSB date overlap, the ABC Education end date.
- [ ] **Fix the CV conflict about Algorz.** The CV says "Solo Fullstack Owner" for Aimoji, Aixercise and Musaic. In this interview you will say you built a team of four. Either update the CV ("Founder / Tech Lead, team of 4") or say clearly which parts you built alone and which parts the team built. An interviewer who sees both versions will ask.
- [ ] For each project in section 3, check every sentence. If you cannot talk about it for five minutes, delete it.
- [ ] Prepare one real number for UX (a crash rate, a drop-off, a support ticket count) if you have one. Do not invent one.
- [ ] Prepare one real performance case for section 5A: what was slow, how you measured it, what you changed, the result. Fill in `[___]` there or delete the line.
- [ ] Prepare the details of the AI merge request review at NetComm for section 5B: which tool or model, what it checks, what the team does with its comments.
- [ ] Have links ready: MSB Digital Bank, Finhay, and one Algorz app.

Speaking rules:
- Short sentences. One idea each.
- For every project, use the same shape: **context, my role, one UX decision, one security decision, what I learned.**
- If you do not know: "I haven't done that in production. Here is how I would approach it."

Phrases to manage the conversation (from the SpeakFun structures):

- Unclear question: "Just to clarify, does this mean that ...?"
- Before a long answer: "Let me walk you through ..."
- When they challenge you: "I see your point." / "That makes sense." Then give your view.
- To close a long answer: "So just to summarize, ..."
- When you need a moment: "That's a good question. Let me think for a second."

---

## 1. Tell me about yourself (technical version, about 2 minutes)

> Hi, I'm Long. I'm a mobile engineer in Ha Noi with over seven years of experience. React Native is my main stack, and I also work with Flutter and native iOS and Android, so I'm comfortable when a feature needs a native module.
>
> Most of my work is in banking and fintech: MSB Digital Bank, Finhay, and ViettelPay Pro. At NetComm Wireless, I work on a React Native app that sets up and manages networking devices.
>
> Across these projects, I care most about two things. First, the user experience: a banking flow should be clear, it should never leave the user unsure whether their money moved, and it should recover when something fails. Second, security: secure storage, biometrics, certificate pinning, and safe transaction flows. And because users feel performance as UX, I also care about a fast start, smooth lists, and no frozen screens.
>
> I think these matter even more now. AI tools help us write code much faster, and I use them every day in a clear workflow: AI drafts, I review, and I always review anything that touches auth, storage or money myself. So writing code is no longer the hard part. The hard part is the decisions: what the user sees when something fails, and what the app must never do with their data. That's where I want to spend my time.
>
> I also build my own products with a small team. I really enjoy that work, because it taught me to think about the whole product, not only my ticket.

Short version (30 seconds):

> I'm a React Native engineer with seven years of experience, mostly banking and fintech: MSB, Finhay and ViettelPay Pro. I focus on the user experience of financial flows, mobile security, and performance. I use AI every day, with human review on every risky change. I also run a small product team, so I think about the product end to end.

---

## 2. "Why UX and security?" (they may ask after the intro)

> Because in banking, these are the two things the user actually feels. Users don't see my architecture. They see whether the transfer screen is clear, whether the app tells them what happened after a timeout, and whether they can trust it with their account.
>
> I'd like to point out that, with AI writing more code, the risk changes. It's easy to generate a screen that works on the happy path. It's harder to get the failure states, the accessibility, and the security right. Those need human judgment and review, so that's where I put my effort.

If they ask how you use AI, see section 5B. Short version:

> I use AI for boilerplate, tests and first drafts. At NetComm I set up an AI-assisted merge request review on GitLab CI. But I review every line that touches auth, storage, or money myself. AI is a fast junior developer. It doesn't own the risk.

---

## 3. Project deep dives

Use these when they say "Tell me about a project" or "Walk me through your architecture". Pick the project that fits the question.

How to start each project (structures 82-84):
> "I'd like to talk about a project where ... / The project was about ... / Our team was building ... / My main responsibility was ..."

How to end each project:
> "What I learned was ..." / "I'm proud of this project because ..."

### 3.1 MSB Digital Bank (React Native, banking)

**Context.** Retail internet banking app, 100K+ downloads on Google Play. A super app: each business domain is a micro front-end module loaded at runtime with Module Federation and Re.Pack.

**My role.** Account domain and daily transactions: account inquiry, transaction history, transfer, bill payment, top-up, savings. Clean Architecture with hooks, Zustand, React Hook Form and Zod. Release support across DEV, SIT, UAT, pilot and production.

**UX decisions.**
> In a super app, many teams build screens, so the biggest UX risk is inconsistency. My module used the host's shared popup, toast and spinner through the host contract, so a transfer error in my module looks the same as one in another module. For forms, React Hook Form with Zod gave validation at the field level. This allowed us to show the problem next to the field, not after the user presses submit.

**Security decisions.**
> Auth and the HTTP client come from the host app through a contract. My module never stores tokens itself. That's a security decision, not only an architecture one. The main benefit is that one owner for the session means one place to fix a bug.

Only if accurate: "I worked on FIDO transaction signing, where the private key stays in Secure Enclave and Face ID only unlocks it." Say it only if you can answer: what is signed, where the challenge comes from, what happens when the user adds a new fingerprint.

**What I learned.**
> What I learned was that boundaries matter. When a module respects the host contract, the whole app behaves the same, and the security model stays simple.

Likely follow-ups:
- How do modules share state? (They don't share stores. They talk through the host contract and navigation params.)
- How do you version the contract between host and module? (Prepare a real answer.)
- What happens when the session expires in the middle of a transfer?

### 3.2 Finhay eKYC (fintech, native iOS + Flutter)

**Context.** Fintech app, 1M+ downloads on Google Play, 21K+ App Store ratings. I worked on eKYC: guided ID capture, NFC reading of the chip on the ID card, and liveness check. This is account opening, so it is regulated.

**My role.** Native iOS and Flutter. Bridge contracts, migration plan for the eKYC UI, auth flows with social sign-in and token handling.

**UX decisions.**
> One challenge is that eKYC is where many users give up, so every step must guide them. The capture screen tells them how to hold the card. After a step succeeds, I used replacement navigation, so the back button can't take them into a finished step and break the flow. And the flow always ends with a clear result, success or cancel, never a silent screen.

**Security decisions.**
> We decided to keep the NFC and liveness SDKs native, because they are security-sensitive and need native APIs. Only the UI moved to Flutter. Tokens go in Keychain, and the API uses certificate pinning with Alamofire.

**Release decision.**
> We rolled out the new flow behind Remote Config, with a fallback to the old native flow. In a regulated flow, it is safer to have a switch than a hotfix.

**What I learned.**
> In a financial flow, the hard part is not the screen. It's the boundaries: who owns the SDK, who owns the state, and what happens when something fails in the middle.

Honesty note: Finhay was native iOS and Flutter, not React Native. Say it first: "The stack was Flutter, but the bridge problem is the same in React Native: MethodChannel becomes NativeModules and RCTEventEmitter."

### 3.3 ViettelPay Pro (native iOS, payments)

**Context.** Payment app for Viettel sales agents, 1M+ downloads on Google Play. UIKit, mixed Objective-C and Swift.

**My role.** Pending payment records with batch payment, transaction history with filters and retry, refactor of the payment flow around a shared base view controller.

**UX decisions.**
> Agents process many payments a day, so I focused on speed and clarity: search, select-all, batch payment, and filters by date, status and phone. Failed or pending records can be retried from history, so the agent doesn't re-enter the payment. I also built the empty, maintenance and result states, because an agent needs to know immediately whether the payment went through.

**Security and safety.**
> Retrying a payment can be dangerous because the same payment could go through twice. To reduce this risk, retry went through one shared payment flow. As a result, the same checks applied every time, instead of each screen having its own copy of the logic.

**What I learned.**
> Shared flows are a safety feature. One payment path is easier to test and harder to break.

### 3.4 Aurora at NetComm (React Native, current job)

**Context.** React Native 0.80 companion app for networking hardware, five product lines, about 90 routes, 11 Redux slices. Team in Australia and Vietnam.

**UX decisions.**
> One challenge is that device setup takes several minutes and many things can fail: Bluetooth, Wi-Fi, a reboot. To fix this, I built resumable setup with checkpoints. As a result, an interrupted install returns the user to the exact step instead of starting again. I also added animated guidance that matches the device LED state, and improved accessibility on shared components: list rows that a screen reader and test tools can address one by one, correct switch roles and states.

**Security decisions.**
> The local device channel uses mTLS client certificates and certificate pinning. Firmware download and firmware upload use two separate channels on purpose: public CA for download from the server, a pinned and authenticated channel for upload to the device. Before provisioning, the app checks the device identity, so it never sends Wi-Fi credentials to the wrong device.

**What I learned.**
> Good UX for long flows is about recovery, not speed. And security on a local network is as important as on the internet.

### 3.5 Algorz (my product team)

**Context.** My own product team: **2 mobile developers, 1 backend developer, 1 designer**. Products live on the App Store and Google Play: Aimoji (AI sticker keyboard), Aixercise (on-device AI exercise coach), Musaic / Lyraic (photo to music), ABeeCi (education app for children).

Fill in before the call: which products the team built together, how you hired them, and how long the team has worked together. `[___]`

**My role.** Tech lead and product owner: I decide what we build, design the architecture, review code, and release.

**UX decisions (pick one per question).**
> Aimoji started in Flutter. We rewrote it natively because a keyboard extension needs full native control, and the user experience inside the keyboard was not good enough in Flutter.
>
> Aixercise gives spoken corrections during a pose. We added a 900 ms persistence window and a cooldown per joint, so a short arm movement doesn't trigger a false warning. A coach that talks too much is worse than no coach.

**Security and trust decisions.**
> Aixercise processes the pose on the device. No video leaves the phone. That's a privacy decision we made at the product level, not only a technical one.
>
> Musaic charges credits for AI generation. If the AI provider fails, the user gets a refund automatically, and the refund is idempotent so it can never happen twice. Purchases are verified on the server with the App Store and Google Play APIs, never trusted from the client.
>
> For Aimoji, AI API keys stay on our NestJS backend. The app never holds them.

**What I learned.**
> Owning a product changes how you write code. You think about the user, the cost, and the risk of every feature, because you pay for every mistake.

---

## 4. Security questions (banking, expect these)

### How do you secure a banking app?

> I think in four layers.
>
> **Storage.** Tokens and secrets in Keychain on iOS and Keystore-backed storage on Android, never in AsyncStorage. AsyncStorage is not encrypted, so on a rooted device this can allow attackers to read the token.
>
> **Authentication.** Biometrics unlock a stored key or credential. They don't replace the server check. High-risk actions like a transfer need a signature or an OTP.
>
> **Transport.** HTTPS only, certificate pinning for the bank's API. I've used pinning at Finhay and mTLS with pinning at NetComm. Pinning needs a rotation plan, or an expired certificate locks every user out.
>
> **Session.** Short-lived access token, refresh before it expires, and only one refresh at a time, so ten parallel requests don't trigger ten refreshes.

App hardening you know (say "I know", not "I shipped all"): jailbreak and root detection, block screenshots on sensitive screens, hide content in the app switcher, no sensitive data in logs or crash reports, code obfuscation.

### How do you prevent a double transfer?

> To prevent this, we need two layers. The button is disabled while the request is in progress, but that's only UX. The real protection is an idempotency key: the client creates one key per transfer, and the server ignores a second request with the same key. On the client, I keep one active request per transaction, and the UI follows that state. And I never retry a payment automatically after a timeout. I ask the server for the transaction status first.

### What would you check in a code review for security?

> Where tokens and personal data are stored. What gets logged. Whether any secret is in the bundle. Whether error messages leak details. Whether a deep link can open a screen without auth. And whether a new third-party library sends data somewhere.

### Certificate pinning vs public key pinning?

> The main difference is what happens at renewal. Pinning the certificate breaks when the certificate is renewed. Pinning the public key survives a renewal if the key stays the same. I would recommend public key pinning. In both cases, ship a backup pin and plan the rotation, because one downside of pinning is that an expired pin locks every user out.

---

## 5. UX questions

### How do you improve UX as a developer, not a designer?

> Three things. First, I build all the states, not only the happy path: loading, empty, error, offline, maintenance. Second, I measure: Crashlytics for crashes, analytics funnels to see where users drop off. Third, I talk to the designer early when a state is missing in the design, instead of guessing.

### Optimistic UI in a banking app?

> It depends on the risk. For likes or favourites, yes. For money, no. The user must see "processing" until the server confirms, and if the result is unknown after a timeout, I show "We are checking your transaction" and poll the status. Showing "success" before the server confirms is a bug in a banking app.

### Accessibility

> At NetComm I made shared list rows addressable one by one, with correct roles and states for switches. That helps screen reader users and test automation at the same time. In React Native: `accessibilityLabel`, `accessibilityRole`, `accessibilityState`, touch targets at least 44 points, and support for large text.

### Performance as UX

See section 5A.

---

## 5A. Performance optimization

### "How do you optimize performance in a React Native app?"

> Users feel performance as UX. If a list lags or a screen freezes, the user doesn't think "slow JavaScript". They think the app is broken, and in a banking app, they stop trusting it.
>
> The process usually starts with measuring, not guessing. I measure first, change one thing, then measure again. I look at four areas: start time, rendering, the JS thread, and the network.

Tools: React DevTools profiler, the Hermes profiler, Flipper or the performance monitor, Xcode Instruments and Android Studio Profiler for the native side. (Only name a tool you have really used.)

### The four areas (fundamentals)

**1. Start time.**
> Hermes precompiles JavaScript to bytecode, so the app starts faster. Beyond that: lazy-load screens the user doesn't need at startup, load less on the first screen, and keep heavy native SDKs from initializing before they're needed. In a micro front-end app like MSB, each domain module is loaded at runtime only when the user opens it, so the host app starts with less code.

**2. Rendering and lists.**
> Most lag comes from re-renders. A component re-renders when its parent re-renders, its state changes, or its props change by reference. So I keep state close to where it's used, memoize list rows with `React.memo`, and pass stable callbacks with `useCallback`. For lists: `FlatList` or `FlashList`, stable `keyExtractor`, `getItemLayout` when rows have a fixed height, and tuned `windowSize` and `initialNumToRender`. For a long transaction history: pagination with infinite scrolling, so we fetch the next page when the user scrolls, not everything at once.

**3. The JS thread vs the UI thread.**
> JavaScript runs on its own thread. If I block it with heavy work, taps and animations slow down. So animations run on the UI thread with Reanimated, heavy work goes to native code or is split into smaller pieces, and I use `InteractionManager` to run non-urgent work after a screen transition.

**4. Network and data.**
> Cut down on unnecessary API calls: cache server data with React Query or RTK Query, remove duplicate requests, and fetch only what the screen shows. Smaller images, cached images, and the right size for the screen. This saves bandwidth too, which matters on mobile data.

### In my projects

> At MSB, the super app loads each domain module at runtime with Module Federation, so start time doesn't grow with every new module. Lazy-loading remote modules matters a lot for start time.
>
> At MyClip, video trimming and merging with FFmpeg ran in native code off the main thread and reported progress to JavaScript, so the UI never froze during export.
>
> In the Aimoji keyboard, a keyboard extension has a much smaller memory limit than an app. So stickers load as small files from the shared container, not all at once in memory.

One real before-and-after case (fill in or delete): `[___]`
> One screen was slow because `[...]`. I measured it with `[...]`. To fix this, I `[...]`. As a result, `[...]`.

If you don't have a number, say: "I don't remember the exact figure, but my method is: measure, change one thing, measure again."

### Likely performance questions (with answers)

**Why does a component re-render? How do you stop unnecessary re-renders?**

> A component re-renders for three reasons: its own state changes, its parent re-renders, or a context it uses changes. Props alone don't cause a re-render. The parent re-rendering does.
>
> To stop unnecessary re-renders, I first find them with the React DevTools profiler, which shows why each component rendered. Then the usual fixes: keep state close to where it's used, so a change doesn't re-render the whole screen. Wrap expensive children in `React.memo` and pass them stable props with `useCallback` and `useMemo`. Select only the data a component needs from the store, for example a narrow selector in Zustand or Redux, not the whole state. And split a big context into smaller ones, because every consumer re-renders when the context value changes.

**Your `FlatList` lags with 1,000 transactions. What do you check first?**

> I start by measuring: I turn on the performance monitor and check whether the JS thread or the UI thread drops frames. Then I check in this order:
>
> 1. **The row.** Is `renderItem` heavy? Is the row wrapped in `React.memo`? Are there inline functions or objects that change on every render? A common hidden cost is formatting dates and money inside every row. I format the data once, before it reaches the list.
> 2. **Keys.** A stable `keyExtractor` with the transaction ID, never the index.
> 3. **Layout.** If rows have a fixed height, `getItemLayout`, so the list doesn't need to measure each row.
> 4. **List settings.** `initialNumToRender`, `maxToRenderPerBatch`, `windowSize`, and `removeClippedSubviews` on Android.
> 5. **Data size.** Does the user really need 1,000 rows at once? Usually not. Pagination from the server with infinite scrolling is the real fix.
>
> If it's still slow after that, I would consider FlashList, which recycles row views instead of creating new ones.

**What does Hermes do? What does the New Architecture change for performance?**

> Hermes is a JavaScript engine built for React Native. It compiles JavaScript to bytecode at build time, not on the device, so the app starts faster and uses less memory. It's the default engine now.
>
> The New Architecture has three parts. **JSI** lets JavaScript call native code directly, without converting every message to JSON and sending it through the old async bridge. **TurboModules** load native modules lazily, only when they're first used, which helps start time. **Fabric** is the new renderer: it can measure and render synchronously when needed, and it supports React's concurrent features.
>
> To be honest, my native modules so far are bridge-based. I haven't shipped a TurboModule, but I understand the model, and I'd start from Codegen with a typed spec.

(Check before the call whether Aurora on RN 0.80 has the New Architecture enabled. It is the default from RN 0.76.)

**How do you find a memory leak?**

> The typical sign is that memory grows every time the user opens and closes the same screen, and never comes back down. On low-end Android phones, the app eventually crashes.
>
> To find it, I repeat the same navigation several times and watch memory. On the JS side, I take two Hermes heap snapshots in Chrome DevTools and compare them to see which objects keep growing. On the native side, Xcode Instruments (Allocations and Leaks) and the Android Studio Memory Profiler.
>
> The common causes in React Native are listeners, timers, and subscriptions that are not removed in the `useEffect` cleanup, and a global cache that keeps growing. On the native side: a retain cycle in a Swift closure, or an Activity held by a long-lived object. See section 8.3.

**`useMemo` vs `useCallback` vs `React.memo`?**

> The main difference is what each one remembers.
>
> - `useMemo` remembers a **value**, the result of a calculation, for example a filtered and sorted transaction list.
> - `useCallback` remembers a **function**, so its reference stays the same between renders.
> - `React.memo` wraps a **component**, and skips its re-render when its props are the same by a shallow compare.
>
> They work together. `React.memo` on a child does nothing if the parent passes a new function on every render. So the parent uses `useCallback` to keep the function stable.
>
> But I don't add them everywhere. Memoization has its own cost, and it makes the code harder to read. I use it when the profiler shows a problem, or when the calculation is clearly expensive. Also, the React Compiler can now add memoization automatically, so I'd check whether the project uses it.

Useful phrases: "I usually compare them based on ...", "For simple cases, I use ... For more complex cases, I may use ...", "It's straightforward to ...", "This has a big impact on user experience."

---

## 5B. How I work with AI in development

### "Do you use AI tools? How?"

> Yes, every day. But I use it in a clear process, not "AI writes, I merge". Let me walk you through it.
>
> **1. Context first.** Before I ask AI for code, I write what the ticket needs: the acceptance criteria, the constraints, and what is out of scope. Good input gives good output.
>
> **2. I decide the design.** I can use AI to compare options, but I make the decision about architecture, state, and security. AI proposes, I decide.
>
> **3. Small steps.** I generate code in small pieces and keep merge requests small, so every change is easy to review.
>
> **4. Tests.** AI is good at writing tests. I check that the tests check the right behaviour, especially the failure states, not only the happy path.
>
> **5. Review in two layers.** At NetComm I set up an AI-assisted merge request review on GitLab CI. It gives a fast first pass on every MR. Then a human reviews. And I always review anything that touches auth, storage, or money myself.

### "How do you make sure AI-generated code is safe?"

> AI is a fast junior developer. It doesn't own the risk. So I check the same things I check in any review: where tokens and personal data are stored, what gets logged, whether a secret is in the bundle, and whether a new library sends data somewhere. AI code often works on the happy path but misses the error state, the timeout, or the double tap. Those are exactly the parts I review most carefully.

### "What about client data and confidentiality?"

> This is very important in banking. I never paste secrets, keys, customer data or production logs into an AI tool. I follow the client's policy on which tools are allowed. If the bank doesn't allow AI tools on its code, I'm fine with that: the habits stay the same, small changes, tests, and careful review.

### What AI changes for the team

> With AI, writing code is faster, so the bottleneck moves to review and decisions. I think the team should invest in clear acceptance criteria, good tests, and fast review. That's where a developer adds the most value now.

Fill in before the call: which tools you use day to day `[___]`, and one concrete example where AI saved time or where you caught a mistake in AI code `[___]`. Do not invent the example.

---

## 6. Biggest challenge

**Main answer: Finhay eKYC.** Use section 3.2 in the STAR shape:
- **Situation:** account opening in a fintech app with 1M+ downloads, mixed native iOS and Flutter, vendor SDKs for NFC and liveness.
- **Task:** move the eKYC UI to Flutter without breaking a regulated flow.
- **Action:** keep the SDKs native, design the bridge contract (NFC read, liveness open, result, cancel, completion), replacement navigation after the QR step, rollout behind Remote Config with a fallback to the old flow.
- **Result:** the new flow could be released in steps with a rollback path. Lesson: the hard part is the boundaries.

Spoken version (structures 80-107):
> I'd like to talk about a time when I moved a regulated flow to a new UI stack. At that time, I was working on Finhay, a fintech app with over one million downloads. The project was about eKYC: ID capture, NFC reading of the ID chip, and a liveness check.
>
> One challenge was that the vendor SDKs for NFC and liveness were native, but the new UI was in Flutter. And this is account opening, so we couldn't break it.
>
> I started by mapping every step and every way it could fail. We decided to keep the SDKs native and design a small bridge contract: NFC read, liveness open, result, cancel and completion. After a step succeeds, I used replacement navigation, so the user can't go back into a finished step.
>
> To reduce the release risk, we rolled out the new flow behind Remote Config, with a fallback to the old native flow. As a result, we could release in steps and switch back without a hotfix.
>
> What I learned was that in a financial flow, the hard part is not the screen. It's the boundaries.

Do not add numbers that are not on your CV. If they ask: "I don't remember the exact figure, but the main result was a safe rollout with a fallback."

**Backup: MSB double submit** (only if accurate). See section 4, "double transfer".

Follow-ups to prepare:
- Why keep NFC and liveness native?
- Why replacement navigation instead of disabling the back button? (The OS back gesture can't bypass it, and the stack stays clean on both platforms.)
- What if the callback arrives after the screen is closed? (Lifecycle-safe callbacks, and the flow always ends with completion or cancel.)
- How did the Remote Config flag work?

---

## 7. Core React Native questions (short answers)

**Zustand vs Redux Toolkit?**
> It depends on the size of the app and the team. For a small project, I would choose Zustand: little boilerplate. At MSB each micro front-end module has its own store, so it fits. For a large project, where many people touch the same state, I would choose Redux Toolkit: Aurora has 11 slices and about 90 routes. Server data goes in RTK Query or React Query, UI state in the store.

**Async and API calls?**
> One HTTP client: base URL per environment, auth header, error normalization, typed results. If the request fails, I handle it in one place and retry only idempotent requests. Cancel requests when the screen unmounts.

**New Architecture?**
> JSI replaces the async bridge, TurboModules load lazily, Fabric renders synchronously. My native modules so far are bridge-based. I haven't shipped a TurboModule.
Check before the call whether Aurora on RN 0.80 runs with the New Architecture enabled.

**Native modules?** See section 8.

**Testing?**
> Jest and React Native Testing Library. Appium and XCUITest hooks at NetComm. I haven't used Detox in production, but it solves the same problem with gray-box sync.

**CI/CD?**
> Fastlane, GitLab CI with macOS runners, Jenkins, App Center. Remote Config as a feature flag for risky changes.

---

## 7A. JavaScript runtime: call stack, memory and the event loop

Why this matters for a mobile developer: React Native runs all your JavaScript on **one JS thread**. If you understand the call stack and the event loop, you understand why the app freezes, why `await` doesn't block, and why a leak grows. Link it back to section 8.2 (threads) and 8.3 (memory) when you answer.

### 7A.1 Call stack and heap

**Fundamentals.**
> JavaScript has two memory areas. The **call stack** keeps track of which function is running. Every function call pushes a frame with its local variables. When the function returns, the frame is popped. The **heap** stores objects, arrays and closures. A variable on the stack only holds a reference to an object in the heap.

Example:

```ts
function showBalance() {
  const fee = 5;                               // primitive value, lives in the frame
  const account = { id: 1, balance: 500 };     // object in the heap, the frame holds a reference
  return format(account.balance - fee);        // format() pushes a new frame on top
}
```

```text
CALL STACK (top first)        HEAP
──────────────────────        ────
format()                      { id: 1, balance: 500 }  ◀─┐
showBalance()  fee = 5,                                  │
               account ──────────────────────────────────┘
(global)
```

When `showBalance` returns, its frame is popped. The object in the heap has no reference anymore, so the garbage collector frees it later.

Two details to mention:

- **Primitives are copied by value, objects by reference.** Passing an object to a function passes a reference, so the function can change the original. That's why state in React must be updated immutably: `{ ...account, balance: 400 }`, not `account.balance = 400`.
- **Stack overflow.** The stack has a limit. Infinite recursion gives `RangeError: Maximum call stack size exceeded`.

(This is the mental model. Engines optimize the details, for example V8 can store some values differently. Say "conceptually" if they push.)

### 7A.2 Garbage collection and memory leaks in JS

**Fundamentals.**
> JavaScript frees memory with a garbage collector, not with reference counting. It starts from the roots: global variables, the current call stack, and active closures. Everything it can reach from the roots stays. Everything it can't reach is freed. That's called mark and sweep. Engines also split the heap by age: most objects die young, so new objects are collected often and cheaply. Hermes uses a generational GC called Hades, which does most of its work concurrently to keep pauses short.

So a leak in JavaScript means: **something is still reachable when it shouldn't be.** The common causes:

| Cause | Example | Fix |
|---|---|---|
| Listener not removed | `AppState.addEventListener` in a screen, no cleanup | `return () => sub.remove()` in `useEffect` |
| Timer not cleared | `setInterval` polling a transaction status | `clearInterval` in the cleanup |
| Closure holds big data | A callback keeps a 5 MB response alive | Keep only the fields you need |
| Cache that only grows | A global `Map` of every transaction ever loaded | Limit the size (LRU), or a `WeakMap` keyed by object |
| Accidental global | Assigning to an undeclared variable (non-strict mode) | Strict mode, TypeScript, lint |

How I find it: take two Hermes heap snapshots in Chrome DevTools, one before and one after opening and closing the screen several times, and compare which objects keep growing.

### 7A.3 The event loop

**Fundamentals.**
> JavaScript runs on one thread, so it can only do one thing at a time. The event loop is how it still handles async work. The rule is:
>
> 1. Run the current synchronous code until the call stack is empty.
> 2. Run **all** microtasks: promise callbacks, the code after an `await`, and `queueMicrotask`.
> 3. Take **one** macrotask: a timer from `setTimeout`, an I/O callback, or an event, and run it.
> 4. Run all microtasks again. Then the next macrotask. And so on.
>
> So microtasks always run before the next timer, even a `setTimeout` with 0 ms.

**Practice puzzle 1** (very common in interviews):

```ts
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
```

Answer: `1 4 3 2`.
> 1 and 4 are synchronous. 3 is a microtask, so it runs as soon as the stack is empty. 2 is a macrotask, so it waits for the next loop turn.

**Practice puzzle 2** (`async` / `await`):

```ts
async function load() {
  console.log('a1');
  await null;
  console.log('a2');
}

console.log('start');
setTimeout(() => console.log('timeout'), 0);
load();
Promise.resolve().then(() => console.log('then'));
console.log('end');
```

Answer: `start a1 end a2 then timeout`.
> An `async` function runs synchronously until the first `await`. So `a1` prints right away. The code after `await` becomes a microtask. It was queued before `then`, so `a2` comes before `then`. The timeout comes last.

**What this means in a React Native app.**
> `await fetch()` does not block the JS thread. The request runs on a native background thread, and the code after `await` comes back later as a microtask. But a long synchronous loop, like sorting 10,000 transactions, does block the JS thread. While it runs, taps don't respond and JS-driven animations stop. See section 8.2.
>
> One more trap: microtasks can starve the app. If promise callbacks keep queuing new promise callbacks, the loop never gets to timers or events. So for a long job, I split it into chunks, or move it to native code.

### 7A.4 Node.js event loop (if they ask about backend)

**Fundamentals.**
> Node.js uses the same idea, with libuv underneath. A loop turn goes through phases:
>
> 1. **timers:** `setTimeout` and `setInterval` callbacks
> 2. **pending callbacks:** some system I/O callbacks
> 3. **poll:** wait for new I/O, and run I/O callbacks, like a finished file read or an incoming request
> 4. **check:** `setImmediate` callbacks
> 5. **close callbacks:** for example a socket `close` event
>
> Between callbacks, Node empties two queues: first the `process.nextTick` queue, then the promise microtasks.

```text
   ┌─▶ timers ─▶ pending ─▶ poll (I/O) ─▶ check (setImmediate) ─▶ close ─┐
   │                                                                      │
   └──────────────────────────────────────────────────────────────────────┘
        after each callback: process.nextTick queue, then promise microtasks
```

**Practice puzzle 3** (Node only):

```ts
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
console.log('sync');
```

Answer: `sync nextTick promise`, then `timeout` and `immediate`.
> In the main script, the order of `timeout` and `immediate` is not guaranteed. It depends on how fast the loop starts. Inside an I/O callback, `immediate` always comes first, because the check phase comes right after poll.

**Where the threads are in Node.**
> Your JavaScript runs on one thread. Network sockets use the operating system's async I/O, so they don't need extra threads. File system work, DNS lookup, some crypto and zlib run on the libuv thread pool, 4 threads by default. CPU-heavy work in JavaScript, like hashing a big file in a loop, still blocks every request. For that, use worker threads or move it to a separate service.

Only if accurate: connect this to the NestJS backend in Algorz ("our backend calls the AI provider asynchronously, so one slow AI call doesn't block other requests"). Say it only if you can explain how you handled timeouts there.

### Spoken answer: "Explain the event loop"

> JavaScript runs on one thread, with a call stack for the running functions and a heap for objects. The event loop lets it handle async work. First it runs the synchronous code until the stack is empty. Then it runs all microtasks, like promise callbacks and the code after `await`. Then it takes one macrotask, like a timer or an I/O callback, and repeats.
>
> In React Native, this explains two things. `await fetch` doesn't block the app, because the network runs natively and the result comes back as a microtask. But a long synchronous loop does block it, because there's only one JS thread. So I keep heavy work off the JS thread.

### Likely questions

- What's the output order of this code? (Practice the three puzzles out loud.)
- Microtask vs macrotask: which runs first?
- Does `await` block the thread?
- Stack vs heap: where does an object live? What is passed by value and by reference?
- What causes a memory leak in JavaScript? How do you find one?
- `process.nextTick` vs `setImmediate` vs `setTimeout(fn, 0)` in Node?
- Is Node.js single-threaded?

---

## 8. Native iOS and Android: fundamentals and how I handled them

For a React Native role, native is a nice-to-have. They will not ask you to build a UIKit screen. They will check that you understand the platform under React Native, and that you can fix a problem when it goes below JavaScript. So for each topic: **one or two sentences of fundamentals, then one real case from a project.**

Do not go deep into APIs you only read about. If they push further than your experience: "That's as far as I've gone in production. I'd check the documentation for the rest."

### 8.1 App lifecycle

**Fundamentals.**
> iOS: active, inactive, background, suspended. The system can kill a suspended app without warning. Android: the Activity lifecycle, plus process death: the OS can kill the process in the background, and the user comes back to a fresh process. In React Native, `AppState` gives me active, background and inactive on the JS side.

**In my projects.**
> At NetComm, device setup takes several minutes, and the user often leaves the app to change Wi-Fi settings. If the app is killed in the meantime, the user should not start again. So I saved checkpoints after each important step, and the app resumes from the last checkpoint.
>
> At Finhay, the liveness SDK returns a result through a callback. If the user has already closed the screen, that callback must not crash or push a screen. So the bridge always ends the flow with one completion or cancel event, and the caller ignores results for a screen that is gone.

**Banking angle.** Hide sensitive content when the app goes to the background (app switcher snapshot), and lock the session after a timeout in the background.

### 8.2 Threading

**Fundamentals.**
> UI work only on the main thread, on both platforms. Heavy work (I/O, parsing, crypto) off the main thread. iOS: GCD or Swift concurrency, back to the main queue for UI. Android: coroutines with `Dispatchers.IO`, back to `Main` for UI. In React Native, JavaScript runs on its own thread, so a native module must not block it, and must not touch UI from a background thread.

**In my projects.**
> Bluetooth callbacks arrive on a background thread. In the provisioning module at NetComm, the native side receives the BLE event, then sends a clean result to JavaScript as a promise or an event. JavaScript never waits for Bluetooth synchronously.
>
> At MyClip, video trimming and merging with FFmpeg ran in native code off the main thread, and reported progress back to JavaScript, so the UI stayed responsive during export.

### 8.3 Memory

**Fundamentals.**
> iOS uses ARC: an object lives while something holds a strong reference. The classic leak is a retain cycle, for example a closure that captures `self` while `self` holds the closure. The fix is `[weak self]`. Android: the classic leak is holding an Activity or a View in a long-lived object, like a singleton or a listener that is never removed. In React Native: remove listeners and subscriptions in the `useEffect` cleanup.

**In my projects.**
> In native modules, I don't keep a reference to a view controller or an Activity after the flow ends, and I remove BLE and event listeners when the JavaScript side unsubscribes. For the Aimoji keyboard, memory matters even more: a keyboard extension has a much smaller memory limit than an app, so stickers are loaded as small files from the shared container, not kept all in memory.

Only mention Instruments or Android Profiler if you can describe a real case where you used them.

### 8.4 Permissions and privacy

**Fundamentals.**
> iOS: each sensitive API needs a usage description in `Info.plist` (camera, Bluetooth, local network, NFC, Face ID), and some need an entitlement. If it's missing, the app crashes or the feature silently fails. Android: runtime permissions, and they changed by version. For Bluetooth scanning, Android 12 added `BLUETOOTH_SCAN` and `BLUETOOTH_CONNECT`; older versions needed location permission.

**In my projects.**
> At NetComm, setup needs Bluetooth, the local network for mDNS discovery, and the camera for QR scanning. On iOS, local network access needs its own permission and the Bonjour service types declared in `Info.plist`, or discovery finds nothing. So the app asks for each permission right before the step that needs it, with a short explanation, not all at once on the first screen.
>
> At Finhay, NFC reading of the ID chip needs the NFC entitlement and a usage description on iOS, and the camera for card capture. If the user denies the camera, the flow must explain how to enable it in Settings, not just stop.

### 8.5 Secure storage and biometrics

**Fundamentals.**
> iOS: Keychain, with an accessibility class that decides when the item can be read, for example only when the device is unlocked, and only on this device so it doesn't go to a backup. Android: keys in the Android Keystore, and data encrypted with those keys. Biometrics: `LocalAuthentication` on iOS, `BiometricPrompt` on Android. A biometric check alone is a yes/no on the device. To make it meaningful, bind it to a key: the key can be used only after Face ID or fingerprint succeeds.

**In my projects.**
> At Finhay, tokens were stored in Keychain, never in `UserDefaults`. In React Native I use a keychain library instead of AsyncStorage. At ViettelPay Pro, sensitive data also lived in Keychain.

Only if accurate (MSB FIDO): "The private key is generated in Secure Enclave and never leaves it. Face ID unlocks it to sign the challenge. If the user enrolls a new face or fingerprint, the key can be invalidated, so the user must register again."

### 8.6 Network security

**Fundamentals.**
> iOS: App Transport Security forces HTTPS by default. Never disable it globally. Android: Network Security Config controls cleartext traffic and trusted certificates, and can pin certificates. Pinning can also be done in the HTTP client: Alamofire on iOS, OkHttp `CertificatePinner` on Android.

**In my projects.**
> At Finhay, the API used certificate pinning through Alamofire. At NetComm, the device talks over the local network with a self-signed certificate, so normal HTTPS trust doesn't work. We used mTLS with a client certificate plus pinning to the device certificate, so the app trusts only our device and the device trusts only our app.

### 8.7 Bridging native code into React Native

**Fundamentals.**
> A native module exposes methods to JavaScript. Results come back as promises; continuous data comes back as events through `RCTEventEmitter` on iOS or the device event emitter on Android. Data crossing the bridge must be serializable. In the New Architecture, TurboModules use JSI and codegen from a typed spec.

**In my projects.**
> I built `react-native-esp-provisioning` at NetComm in Swift and Kotlin, a video editor bridge with FFmpeg at MyClip, and Screen Time modules at ABC Education that send block and unblock events back to JavaScript. My rules: small contract, typed error codes instead of free text, one clear end for every flow, and the same behaviour on iOS and Android.

### 8.8 Extensions and shared data (iOS)

**Fundamentals.**
> An extension (keyboard, widget, shield) is a separate process. It can't read the app's files directly. App and extension share data through an App Group container, and the group ID must match in both targets' entitlements.

**In my projects.**
> Aimoji's keyboard reads stickers from the App Group container. A mismatch in the group ID doesn't crash. It just returns empty data, so it's a hard bug to find. At ABC Education, the app, the Screen Time shield and the widget share the blocked state through App Group `UserDefaults`.

### 8.9 Background work and media (Android)

**Fundamentals.**
> Android limits background work. Long-running work the user is aware of, like audio playback, needs a foreground service with a notification. Deferred work goes to WorkManager.

**In my projects.**
> At Mydio, audio playback used a native Android service with ExoPlayer, a media session and notification controls, so playback continues with the screen off and the user can control it from the lock screen. In Aixercise, reminders use WorkManager.

### 8.10 Build, signing and store compliance

**Fundamentals.**
> iOS: certificates, provisioning profiles and entitlements must match, or the build fails or a feature is missing at runtime. Android: the upload key and Play App Signing. Both stores raise requirements every year: target SDK on Play, new Xcode and SDK on the App Store.

**In my projects.**
> At NetComm I moved the Android app to target API 36 for Play Store compliance and fixed the build for Xcode 26. In Musaic I updated the billing library ahead of the Play deadline. I plan these early, because a missed store deadline blocks every release.

### Likely native questions (quick list to practise)

- What happens to your app when iOS kills it in the background? How do you restore state?
- Why must UI updates happen on the main thread? What happens if they don't?
- What is a retain cycle? Give an example in a closure.
- Where do you store a token on iOS and on Android? Why not `UserDefaults` or `SharedPreferences`?
- How does a biometric check become secure, not just a yes/no?
- How do you send a continuous stream of data from native to JavaScript?
- What changed in Bluetooth permissions on Android 12?
- What is ATS? When is it OK to add an exception?

---

## 9. Leadership and career goal (say this near the end)

### "Do you have lead experience?"

> Yes, in three places. At Hisoft I moved from developer to technical lead: I broke down requirements, assigned tasks, reviewed code, and talked with clients. At ABC Education I led the technical delivery from the first architecture to production, across mobile and backend. And I run my own product team, Algorz: two mobile developers, one backend developer and one designer. There I'm both the tech lead and the product owner.
>
> At NetComm I'm not a lead, but I wrote the onboarding guide for new developers and set up the AI-assisted code review, because I think a team gets faster when knowledge is written down.

### How do you lead a small team?

> Clear scope before code: I write what we build and what is out of scope for this version. Small merge requests and code review for everything. Written decisions, so nobody needs to ask me twice. And I keep the security and payment parts under my own review.

### Where do you see yourself in a few years?

> At this point, I'm looking for a banking project where UX and security really matter. In the next one or two years, I want to be a strong engineer on this team. I believe I can contribute by delivering features, raising the quality bar on UX and security, and helping in code reviews. After that, I want to take on more ownership and grow into a technical lead or product owner role, because I enjoy connecting the product decisions with the technical ones. I already do that in my own team, and I'd like to do it at a bigger scale.

Keep it to this. Don't make the lead goal the main message in a developer interview.

---

## 10. Review topics and live coding

- React: hooks rules, `useEffect` cleanup, `useMemo` vs `useCallback`, why a component re-renders, keys
- React Native: bridge vs JSI, Hermes, Fabric and TurboModules, `FlatList` tuning
- TypeScript: `unknown` vs `any`, generics, discriminated unions, `as const`, utility types
- Async JS: event loop, microtasks, `Promise.all` vs `allSettled`, race conditions, `AbortController` (section 7A)
- JS memory: call stack vs heap, value vs reference, garbage collection, leaks (section 7A)
- Security: Keychain accessibility levels, Keystore, pinning, token refresh with single flight, OWASP MASVS
- Banking flows: idempotency, step-up auth, session timeout, screen privacy
- Accessibility in RN: roles, states, labels, dynamic type
- Native fundamentals: lifecycle and process death, main thread, ARC and retain cycles, permissions by OS version, Keychain and Keystore, ATS and Network Security Config (section 8)

Likely live coding in TypeScript: a debounce hook, a paginated list with pull-to-refresh, a form with validation, retry with backoff. Practice out loud in English.

---

## Appendix: HR and logistics (short)

**Salary.** JD says "up to 50M VND gross per month". My expectation is 50M gross, which is the ceiling. Floor: `[___ M]`. Ask whether it is full-time employment or contractor, because insurance and tax change the real value.

**Working hours 2:00 PM - 10:00 PM.** Decide before the call whether this is your main job. If you keep NetComm, check the contract for a second-job clause and the Australia overlap first.

**Notice period.** `[X]` days, start around `[date]`.

**Why leave NetComm?** (Replace with your real reason.)
> NetComm is a good team, and I learned a lot about devices and local network security. But I want to go back to banking and fintech, where UX and security decide the product.

**Why Finative?**
> I think this role is a good fit because a banking project for an international bank is the domain I know best. The team comes from banking and fintech, so I'd learn the domain deeply. And I work best in a team where people communicate clearly in English and write decisions down, which is how I already work remotely.

**Questions to ask the interviewer:**
1. What is the app architecture: single app or modules? Which RN version, and is the New Architecture on?
2. How does the team handle security reviews? Is there a security team on the client side?
3. Who owns UX decisions day to day, and how do developers give feedback on designs?
4. How is code review done, and what does "done" mean for a ticket?
5. Is there a path for developers to take more ownership, like leading a feature or a module?
6. Does the team use AI tools in development? What is the client's policy on AI and their code?
7. How does the team track app performance, for example start time or crash rate?

**Numbers to remember:**

| Item | Value |
|---|---|
| Experience | 7+ years (since 09/2018) |
| MSB Digital Bank | RN super app, Module Federation + Re.Pack, Zustand, 100K+ downloads |
| Finhay | Native iOS + Flutter, eKYC, 1M+ downloads, 21K+ App Store ratings |
| ViettelPay Pro | UIKit, Obj-C + Swift, 1M+ downloads |
| Aurora (NetComm) | RN 0.80, 5 product lines, 11 Redux slices, about 90 routes |
| Algorz team | 2 mobile, 1 backend, 1 designer |
| Algorz products | Aimoji, Aixercise, Musaic (Lyraic), ABeeCi |
