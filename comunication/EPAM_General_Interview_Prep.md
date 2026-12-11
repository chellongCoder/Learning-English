# EPAM General Interview Prep

> Role in the JD: Middle/Senior iOS Engineer, Hybrid (Ho Chi Minh) & Remote
> Round: General Interview with Talent Acquisition (video, may be recorded)
> What they check: self-introduction, experience overview, expectations, English level
> My position: based in Ha Noi, asking for remote, 50,000,000 VND gross per month

---

## 0. Before the call

- [ ] Fix the CV dates before sending it to EPAM (Finhay vs MSB overlap, `1/1026`, ABC Education end date). If the CV is already sent, use the line in section 5.
- [ ] Confirm gross or net for the 50M figure. This file assumes **gross**.
- [ ] Fill in the notice period: `[X]` days.
- [ ] Fill in the real reason for leaving NetComm (section 4 has a draft).
- [ ] Check camera, mic, light, quiet room. Open the CV on a second screen.
- [ ] Have three App Store links ready to paste in chat: ViettelPay Pro, MSB Digital Bank, Aimoji.

Speaking rules for the English check:
- Short sentences. Subject, verb, object. One idea per sentence.
- Pause instead of "uhm". It is fine to say "Let me think for a second."
- If you miss a question: "Sorry, could you repeat the question?" Never guess.
- Numbers make you sound senior: years, downloads, product lines.

---

## 1. Tell me about yourself (about 2 minutes)

> Hi, my name is Long. I'm a mobile engineer based in Ha Noi, with over seven years of experience building production apps, mostly in banking, fintech, telecom and connected devices.
>
> My background is mixed. I started with React Native, then added Flutter and native iOS and Android. So I usually work at the boundary between the cross-platform layer and the native layer.
>
> On iOS, there are three projects I'd like to mention.
>
> First, **ViettelPay Pro**, a payment app for Viettel sales agents, with more than one million downloads. It's a native iOS app in UIKit, on a mixed Objective-C and Swift codebase. I built the pending payment and transaction history features, and refactored the payment flow around a shared base view controller, so the same logic was not repeated in every screen.
>
> Second, **MSB Digital Bank**. The UI is React Native, but authentication and transaction signing live in the native layer. I worked on the bridge between them: transaction signing with FIDO, where the private key stays in the Secure Enclave and Face ID only unlocks it, and the session layer that refreshes the token before it expires.
>
> Third, my own app **Aimoji**, an AI sticker keyboard on the App Store. I first built it in Flutter, then rewrote it natively in SwiftUI, because a keyboard extension needs full native control. It shares data between the app and the extension through an App Group.
>
> Right now I'm at **NetComm Wireless**, on Aurora, a companion app for networking hardware. I own one product line end to end: BLE pairing, Wi-Fi provisioning, firmware update, with certificate pinning on the local device channel. I work daily with a team in Australia.
>
> Next, I want to go deeper into iOS architecture and grow toward a technical lead role. That's why this position caught my attention.

Short version (30 seconds), if they say "briefly":

> I'm a mobile engineer with over seven years of experience, mostly banking, fintech and IoT. I work across React Native, Flutter and native iOS. My main iOS work is ViettelPay Pro in UIKit, the native auth and signing layer at MSB, and my own SwiftUI keyboard app. I'm now at NetComm, building a device companion app with BLE and Wi-Fi provisioning.

---

## 2. The question you will get: "How much pure native iOS?"

Answer honestly. The JD is a native iOS lead role, and the technical round will test it.

> About four years of hands-on native work across iOS and Android, but most of it was alongside cross-platform code. My pure native iOS product work is ViettelPay Pro, and my two native apps, Aimoji in SwiftUI and Aixercise. On the other projects I wrote the native modules and bridges, for example BLE and Wi-Fi provisioning at NetComm and the auth layer at MSB.
>
> So for a pure iOS role, I see myself at **middle to senior level**. I'm also open to React Native or Flutter positions at EPAM, if they fit better.

Why this works: the TA's job is to match you to a position. Giving them a wider range (iOS, React Native, Flutter) gives them more projects to offer.

---

## 3. Skills overview (if asked "What are your strongest skills?")

> I'd say three things.
>
> One, **native integration**. Most of my hard problems are where JavaScript or Dart meets Swift and Kotlin: bridges, error mapping, BLE, keychain, biometrics.
>
> Two, **security in mobile**. Keychain and Secure Enclave, certificate pinning, FIDO signing, token refresh. Banking and fintech taught me that.
>
> Three, **delivery**. I've shipped apps with over a million downloads, set up Fastlane and GitLab CI, and I was a technical lead at Hisoft, coordinating with PM, BA, QA and clients.

Mapping to the JD, in case they read it out:

| JD says | Say this |
|---|---|
| Swift, async/await, concurrency | "I use async/await in my SwiftUI apps. At MSB the native session layer uses a timer plus an `isRefreshing` flag so ten parallel calls don't trigger ten refreshes." |
| MVVM, TCA, Clean Architecture | "MVVM in production. Clean Architecture in my Flutter work. TCA I know conceptually, but I haven't shipped it." |
| Memory, Instruments | "ARC, retain cycles, `[weak self]` in closures." Only mention Instruments if you can name a real case. |
| Keychain, Secure Enclave, transport security | MSB FIDO signing, NetComm mTLS and pinning. |
| Offline sync, payments, accessibility | ViettelPay batch and retry payments, NetComm resumable setup with checkpoints, XCUITest and accessibility work at NetComm. |
| Observability, crash analytics | Firebase Crashlytics, Sentry, Remote Config for in-app update prompts. |
| Release practices | Fastlane, TestFlight, GitLab CI with macOS runners. |

---

## 4. Expectations

### Salary

> My expectation is **50 million VND gross per month**. I'm open to discussing it based on the level and the project.

If pushed for a range: "Around 50 million gross. Below 45 would be hard for me." (Change 45 to your real floor before the call.)

Do not give the number first if they ask "What's your current salary?":

> I'd prefer to focus on the value I bring to this role. My expectation for this position is 50 million gross.

### Work location

> I'm based in Ha Noi, so I'd prefer a **fully remote** setup. I've been working remotely with a team in Australia, so I'm used to async communication, written updates and time zone differences. I can travel to Ho Chi Minh City for onboarding or key meetings if needed.

### Notice period and start date

> My notice period is `[X]` days, so I could start around `[date]`.

### What kind of project

> I'd like a product with real users and some technical depth, ideally fintech, banking or connected devices, where I can work on architecture, not only features. A team with code reviews and clear engineering standards is important to me.

### Why are you leaving NetComm after five months? (DRAFT, replace with your real reason)

Keep it neutral. Never criticise the current company.

> NetComm is a good team and I've learned a lot about BLE and device provisioning. But the role is mostly React Native, and I want to move closer to native iOS and architecture work. EPAM's role matches that direction, and EPAM gives access to larger clients and long-term career paths.

### Why EPAM?

> Three reasons. EPAM works with large international clients, so the engineering standards are high. There's a clear career path toward technical lead. And the work is in English with global teams, which I already do every day and want to keep doing.

---

## 5. Other screening questions

**Biggest technical challenge?**
> At MSB, the transaction signing flow. A user could tap "Confirm" twice, or the network could retry, and we risked sending two signing requests for one transfer. I made the flow single-flight: one active signing per transaction, a state that the UI follows, and clear error codes from native to JS, so the UI knows whether to retry, go back, or tell the user to visit a branch.

**How do you work with a remote team?**
> I write things down. Clear merge request descriptions, daily updates in Jira, and short recorded demos when something is hard to explain in text. At NetComm the team is split between Australia and Vietnam, so overlap hours are limited and written communication matters.

**Disagreement with a PM or backend?**
> I bring data, not opinions. I explain the risk, propose two options with the trade-off, and let the owner decide. If we disagree, I commit to the decision and write down the risk.

**How do you keep learning?**
> I build my own apps. Aimoji, Aixercise and Musaic are all live on the stores. Each one forced me to learn something new: keyboard extensions, Kotlin Multiplatform, and a NestJS backend.

**Experience as a lead or mentor?**
> At Hisoft I moved from developer to technical lead. I broke down requirements, assigned tasks, reviewed code and talked with clients. At NetComm I wrote the onboarding guide for new developers and set up an AI-assisted merge request review in GitLab CI.

**If they notice overlapping dates (Finhay and MSB)?**
> `[Write the real explanation here, for example a contract or part-time arrangement, or say it was a typo that is now fixed.]`

---

## 6. Questions to ask the recruiter

Pick two or three:

1. Which projects or clients could fit my profile? Is it banking, fintech or another domain?
2. Is the iOS role fully native, or are there hybrid projects too?
3. What does the next round look like: live coding, system design, or both?
4. How big is the mobile team on the project, and is it distributed across countries?
5. Is fully remote from Ha Noi possible for this position?

---

## 7. Numbers to remember

| Item | Value |
|---|---|
| Total experience | 7+ years (since 09/2018) |
| Stack split (as on CV) | 7 yrs React Native, 4 yrs Flutter, 4 yrs native iOS/Android |
| ViettelPay Pro | Native iOS, UIKit, Obj-C + Swift, 1M+ downloads (Google Play) |
| MSB Digital Bank | React Native + native auth/signing, 100K+ downloads |
| Finhay | 1M+ downloads, 21K+ App Store ratings |
| Aurora (NetComm) | 5 product lines, React Native 0.80, about 90 routes |
| Aimoji | SwiftUI keyboard extension, App Store and Google Play |
| Salary expectation | 50M VND gross per month |
| Notice period | `[X]` days |

---

## 8. Technical topics to review before the next round

Not needed for this call, but the next round will follow the JD:

- Swift concurrency: `actor`, `Sendable`, `@MainActor`, `Task` and `TaskGroup`, cancellation, Swift 6 strict concurrency
- TCA basics: State, Action, Reducer, Store, Effect, Dependencies. Say clearly that you haven't shipped it.
- Instruments: Allocations, Leaks, Time Profiler, Memory Graph Debugger
- Keychain accessibility classes, Data Protection, ATS, public key pinning vs certificate pinning
- Crash-free users and sessions as SLOs, structure of a postmortem
- SwiftLint, testing pyramid, phased release on the App Store
- Swift macros: what they are, one example (`@Observable`)
