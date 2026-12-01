# How to Master Swift and iOS Development: The Complete 2027 Roadmap

> Learn Swift and build iOS apps from zero to App Store: a staged roadmap through SwiftUI, Swift concurrency, SwiftData, testing, architecture and shipping, with time estimates, projects and verified free resources.

**Last reviewed: December 2026** (Swift 6.4, Xcode 27 and iOS 27 are current)

Independent community guide; not affiliated with or endorsed by Apple Inc.

If you want to learn Swift and iOS development in 2026 or 2027, Apple's tools have changed a lot: SwiftUI is the default UI framework, Swift 6 brought data-race safety, SwiftData replaced much Core Data boilerplate, and Xcode now ships with built-in coding assistants. This roadmap tells you what to learn in what order, the best free courses, what to build, and how to get an app into the App Store.

Paid resources are marked **(paid)**. Everything else is free.

---

## Table of contents

- [What you need](#what-you-need)
- [The roadmap at a glance](#the-roadmap-at-a-glance)
- [Stage 1: Swift fundamentals](#stage-1-swift-fundamentals)
- [Stage 2: Your first SwiftUI apps](#stage-2-your-first-swiftui-apps)
- [Stage 3: Data, networking and persistence](#stage-3-data-networking-and-persistence)
- [Stage 4: Swift concurrency and Swift 6](#stage-4-swift-concurrency-and-swift-6)
- [Stage 5: Architecture, testing and tooling](#stage-5-architecture-testing-and-tooling)
- [Stage 6: Platform features and UIKit](#stage-6-platform-features-and-uikit)
- [Stage 7: Shipping to the App Store](#stage-7-shipping-to-the-app-store)
- [Stage 8: Mastery](#stage-8-mastery)
- [SwiftUI vs UIKit](#swiftui-vs-uikit)
- [Persistence options compared](#persistence-options-compared)
- [Best courses](#best-courses)
- [Best books](#best-books)
- [Recent changes to know](#recent-changes-to-know)
- [Projects to build](#projects-to-build)
- [Common mistakes](#common-mistakes)
- [Interview preparation](#interview-preparation)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## What you need

| Item | Notes |
|---|---|
| A Mac with Apple silicon | Xcode 27 runs only on Apple silicon Macs. 16 GB RAM is comfortable; 8 GB works for small apps |
| [Xcode](https://developer.apple.com/xcode/) | Free from the Mac App Store; includes Swift, SwiftUI previews and the iOS Simulator |
| An iPhone (optional) | You can test on your own device with a free Apple Account |
| [Apple Developer Program](https://developer.apple.com/programs/) | **(paid)** 99 USD per year, needed only to publish on the App Store or TestFlight. Fee waivers exist for eligible nonprofits, educational institutions and government entities |

**No Mac?** You can learn the Swift *language* on Linux or Windows ([install Swift](https://www.swift.org/install/)), or on an iPad with [Swift Playgrounds](https://developer.apple.com/swift-playgrounds/), which can even build and submit simple SwiftUI apps. For real iOS work you need a Mac.

---

## The roadmap at a glance

| Stage | Focus | Time estimate | Milestone |
|---|---|---|---|
| 1 | Swift language | 3-4 weeks | Comfortable with optionals, structs, enums, closures, protocols |
| 2 | SwiftUI basics | 3-4 weeks | Build multi-screen apps with lists, navigation and forms |
| 3 | Data, networking, persistence | 3-4 weeks | App that fetches JSON and stores data with SwiftData |
| 4 | Concurrency and Swift 6 | 2-3 weeks | `async`/`await`, actors, `@MainActor`, Sendable without warnings |
| 5 | Architecture, testing, packages | 3-4 weeks | Tested app with clean separation and Swift packages |
| 6 | Platform features, UIKit interop | 3-5 weeks | Widgets, notifications, maps, camera, accessibility |
| 7 | Shipping | 1-2 weeks | App on TestFlight and in the App Store |
| 8 | Mastery | ongoing | Performance, custom layouts, Metal, multi-platform, open source |

Total to junior-job-ready: **5-8 months** at about 10 hours per week, including 3-4 portfolio apps.

---

## Stage 1: Swift fundamentals

**Time: 3-4 weeks.**

### Topics in order

1. Constants and variables (`let`, `var`), type inference, basic types
2. Strings, arrays, dictionaries, sets
3. Control flow: `if`, `switch` (with pattern matching), `for-in`, `while`, `guard`
4. **Optionals:** `?`, `if let`, `guard let`, `??`, optional chaining. Avoid force unwrapping (`!`).
5. Functions, argument labels, closures, trailing closure syntax, `map`/`filter`/`reduce`
6. **Structs vs classes:** value vs reference semantics. Prefer structs.
7. **Enums** with associated values
8. **Protocols** and protocol extensions, generics, `some` and `any`
9. Error handling: `throws`, `do`/`catch`, `Result`, typed throws
10. Memory management: ARC, `weak` and `unowned`, retain cycles in closures
11. Access control, extensions, property wrappers, result builders (what SwiftUI is built on)
12. Macros at a usage level (`@Observable`, `#Preview`, `#expect`)

### Resources

| Resource | Type | Notes |
|---|---|---|
| [The Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/) | Free, official book | **Best pick** reference; read "A Swift Tour" first |
| [100 Days of SwiftUI (Hacking with Swift)](https://www.hackingwithswift.com/100/swiftui) | Free course | Days 1-15 cover Swift itself with daily checkpoints |
| [Swift Playgrounds](https://developer.apple.com/swift-playgrounds/) | Free app (Mac/iPad) | "Learn to Code" lessons for absolute beginners |
| [Exercism Swift track](https://exercism.org/tracks/swift) | Free exercises with mentoring | Practise language features |
| [Swift.org documentation](https://www.swift.org/documentation/) | Free, official | API design guidelines, language guides |

**Read once:** the [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/). They explain why Swift code looks the way it does.

---

## Stage 2: Your first SwiftUI apps

**Time: 3-4 weeks.**

### Topics

- Views, modifiers and modifier order; `VStack`, `HStack`, `ZStack`, `Spacer`, `Grid`
- **State and data flow:** `@State`, `@Binding`, `@Observable` classes with `@State` and `@Environment`, `@Bindable`
- Lists and `ForEach` with `Identifiable`
- **Navigation:** `NavigationStack` with value-based `navigationDestination`, `TabView`, sheets, alerts
- Forms and controls: `TextField`, `Toggle`, `Picker`, `DatePicker`
- Images, SF Symbols, colors, Dark Mode, Dynamic Type
- Animations and transitions
- `#Preview` for fast iteration
- The current design language (Liquid Glass, introduced with iOS 26) and the system components that adopt it automatically

### Resources

| Resource | Type | Notes |
|---|---|---|
| [Develop in Swift tutorials (Apple)](https://developer.apple.com/tutorials/develop-in-swift/) | Free, official | Step-by-step SwiftUI and Xcode tutorials for beginners |
| [SwiftUI tutorials (Apple)](https://developer.apple.com/tutorials/swiftui) | Free, official | Builds a full app with interactive steps |
| [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui) | Free | Project-based, very popular |
| [Stanford CS193p: Developing Apps for iOS](https://cs193p.sites.stanford.edu/) | Free university course | Lectures on SwiftUI and MVVM; check the site for the latest year's videos |
| [SwiftUI documentation](https://developer.apple.com/documentation/swiftui) | Free, official | Reference |
| [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) | Free, official | Design rules every iOS developer should know |
| [SF Symbols app](https://developer.apple.com/sf-symbols/) | Free | Browse thousands of system icons |

**Exercise:** Build a habit tracker: a list of habits, add/edit sheet, a detail screen with a streak count, swipe to delete, and a settings screen. Support Dark Mode and the largest Dynamic Type size.

---

## Stage 3: Data, networking and persistence

**Time: 3-4 weeks.**

### Networking

- `URLSession` with `async`/`await`: `let (data, response) = try await URLSession.shared.data(from: url)`
- `Codable` (`Decodable`/`Encodable`), `JSONDecoder` strategies (dates, snake case)
- Handling errors, loading states and retries in the UI
- Images: `AsyncImage` for simple cases; caching strategies for lists

### Persistence

- `@AppStorage` / `UserDefaults` for small preferences
- **SwiftData** for app data: `@Model`, `ModelContainer`, `@Query`, relationships, migrations
- Files in the app's documents directory
- Keychain for secrets and tokens (never `UserDefaults`)
- CloudKit sync for SwiftData/Core Data when you need it across devices

| Resource | Type |
|---|---|
| [SwiftData documentation](https://developer.apple.com/documentation/swiftdata) | Free, official |
| [Hacking with Swift: SwiftData by Example](https://www.hackingwithswift.com/quick-start/swiftdata) | Free online articles (book version **(paid)**) |
| [Encoding and Decoding Custom Types](https://developer.apple.com/documentation/foundation/encoding-and-decoding-custom-types) | Free, official |
| [URLSession documentation](https://developer.apple.com/documentation/foundation/urlsession) | Free, official |

**Exercise:** A movie or book browser using a free public API (for example [Open Library](https://openlibrary.org/developers/api)) with search, detail pages, favourites saved in SwiftData, and offline access to favourites.

---

## Stage 4: Swift concurrency and Swift 6

**Time: 2-3 weeks.** Swift 6 language mode turns data races into compile-time errors. This is now essential knowledge.

### Topics

- `async`/`await`, `Task`, task cancellation, `TaskGroup`, `async let`
- **Actors** and **`@MainActor`**: why UI code runs on the main actor
- **`Sendable`**: which types can safely cross concurrency boundaries
- `AsyncSequence` and `AsyncStream`
- **Approachable concurrency:** since Swift 6.2, new Xcode projects can default to running code on the main actor, with explicit opt-in (`@concurrent`) for background work. This removes most beginner-level concurrency errors.
- Migrating from Swift 5 mode: enable strict checking module by module

| Resource | Type |
|---|---|
| [Concurrency chapter, The Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/) | Free, official |
| [Swift 6 migration guide](https://www.swift.org/migration/documentation/migrationguide/) | Free, official |
| [WWDC videos on Swift concurrency](https://developer.apple.com/videos/) (search "concurrency") | Free, official |

**Exercise:** Download 50 images concurrently with a `TaskGroup`, limit concurrency to 5, show progress, support cancellation, and compile cleanly in Swift 6 language mode.

---

## Stage 5: Architecture, testing and tooling

**Time: 3-4 weeks.**

### Architecture options

| Approach | Description | When to use |
|---|---|---|
| Plain SwiftUI + `@Observable` models | Views own state; models hold logic | **Best pick** for most apps; Apple's own samples use it |
| MVVM | A view model per screen | Common in teams; good for testable presentation logic |
| [The Composable Architecture (TCA)](https://github.com/pointfreeco/swift-composable-architecture) | Redux-like, unidirectional, strongly testable | Larger apps and teams who like strict conventions |
| Feature modules with Swift packages | Split the app into local packages | Medium-to-large apps; faster builds and clear boundaries |

Do not over-architect a small app. Start simple, extract models and services when screens grow.

### Testing

- **Swift Testing** (`import Testing`, `@Test`, `#expect`, parameterised tests) for new unit tests; it interoperates with XCTest so you can migrate gradually.
- **XCTest / XCUITest** for UI tests and existing suites.
- Dependency injection with protocols or closures to replace network and storage in tests.
- Snapshot testing with [swift-snapshot-testing](https://github.com/pointfreeco/swift-snapshot-testing) (optional).

| Resource | Type |
|---|---|
| [Swift Testing documentation](https://developer.apple.com/documentation/testing) | Free, official |
| [Swift Testing on GitHub](https://github.com/swiftlang/swift-testing) | Open source |
| [Swift Package Manager docs](https://www.swift.org/documentation/package-manager/) | Free, official |

### Tooling

- Xcode debugger (breakpoints, `po`, view debugger, memory graph debugger)
- **Instruments:** Time Profiler, Allocations, Leaks, SwiftUI instrument, Hangs
- [SwiftLint](https://github.com/realm/SwiftLint) and [swift-format](https://github.com/swiftlang/swift-format)
- Coding assistants in Xcode: Xcode includes predictive completion and lets you connect AI models and agents. Review generated code as carefully as a colleague's pull request.
- CI: [Xcode Cloud](https://developer.apple.com/xcode-cloud/) (25 compute hours a month included with the developer program) or GitHub Actions macOS runners; [fastlane](https://fastlane.tools/) for automation.

---

## Stage 6: Platform features and UIKit

**Time: 3-5 weeks.** Pick the features your projects need.

| Feature | Framework |
|---|---|
| Home Screen and Lock Screen widgets | WidgetKit |
| Live Activities, Dynamic Island | ActivityKit |
| Siri, Shortcuts, Spotlight, Apple Intelligence integration | App Intents |
| Local and push notifications | UserNotifications, APNs |
| Maps and location | MapKit, Core Location |
| Camera and photos | AVFoundation, PhotosUI (`PhotosPicker`) |
| In-app purchases and subscriptions | StoreKit 2 (`SubscriptionStoreView`, `ProductView`) |
| Health and fitness | HealthKit |
| Charts | Swift Charts |
| On-device ML and AI | Core ML, Vision, and the Foundation Models framework for Apple's on-device language model |
| Sign in | Sign in with Apple (AuthenticationServices), passkeys |

### Accessibility (not optional)

VoiceOver labels, Dynamic Type, sufficient contrast, reduced motion, and the Accessibility Inspector. See [Accessibility for developers](https://developer.apple.com/accessibility/).

### UIKit

Most new screens are SwiftUI, but UIKit is still in many production codebases and some APIs are still easier there. Learn:

- `UIViewController` lifecycle, Auto Layout basics, `UITableView`/`UICollectionView` with diffable data sources
- Interop: `UIViewRepresentable` / `UIViewControllerRepresentable` (UIKit inside SwiftUI) and `UIHostingController` (SwiftUI inside UIKit)

| Resource | Type |
|---|---|
| [UIKit documentation](https://developer.apple.com/documentation/uikit) | Free, official |
| [App Intents documentation](https://developer.apple.com/documentation/appintents) | Free, official |
| [WidgetKit documentation](https://developer.apple.com/documentation/widgetkit) | Free, official |
| [Apple sample code](https://developer.apple.com/documentation/samplecode) | Free, official |

---

## Stage 7: Shipping to the App Store

**Time: 1-2 weeks for your first app.**

1. Enrol in the [Apple Developer Program](https://developer.apple.com/programs/enroll/) **(paid)**.
2. Set your bundle ID, signing team and automatic signing in Xcode.
3. Create the app record in [App Store Connect](https://developer.apple.com/app-store-connect/).
4. Prepare: app icon, screenshots for required device sizes, description, keywords, privacy policy URL, and the **App Privacy** "nutrition label".
5. Archive in Xcode and upload; distribute to testers through [TestFlight](https://developer.apple.com/testflight/).
6. Read the [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) and submit.
7. Monitor crashes and metrics in Xcode Organizer and App Store Connect analytics.

**Common rejection reasons:** crashes or broken features, placeholder content, missing account deletion when you offer account creation, unclear purchase flows, incomplete metadata, and apps with too little functionality. See Apple's [common app rejections](https://developer.apple.com/distribute/app-review/) page.

---

## Stage 8: Mastery

- **Performance:** SwiftUI view identity and dependencies, avoiding unnecessary view updates, lazy stacks, Instruments-driven work, launch-time optimisation.
- **Custom layout and graphics:** the `Layout` protocol, `Canvas`, `TimelineView`, shaders in SwiftUI, Metal.
- **Multi-platform:** iPadOS (multiple windows), macOS, watchOS, visionOS from one codebase.
- **Swift beyond apps:** server-side Swift with [Vapor](https://docs.vapor.codes/) or [Hummingbird](https://hummingbird.codes/), Swift on Android and WebAssembly (both have official community workgroups), embedded Swift.
- **Language depth:** generics and existentials, ownership (`borrowing`, `consuming`, non-copyable types), macros, result builders, the Swift Evolution process.
- **Open source:** contribute to [Swift on GitHub](https://github.com/swiftlang/swift) or a popular package from the [Swift Package Index](https://swiftpackageindex.com/).
- **Stay current:** [WWDC videos](https://developer.apple.com/videos/) every June, [Swift Evolution proposals](https://www.swift.org/swift-evolution/), the [Swift Forums](https://forums.swift.org/), and newsletters such as [iOS Dev Weekly](https://iosdevweekly.com/) and [SwiftLee](https://www.avanderlee.com/).

---

## SwiftUI vs UIKit

| | SwiftUI | UIKit |
|---|---|---|
| Style | Declarative | Imperative |
| Speed of building | Fast, live previews | Slower |
| Maturity | Covers nearly all common needs | Complete, very mature |
| Platforms | iOS, iPadOS, macOS, watchOS, tvOS, visionOS | iOS, iPadOS, tvOS (Mac via Catalyst) |
| Jobs | All new code at most companies | Large existing codebases |
| **Verdict** | **Learn first** | Learn enough to read, debug and bridge |

---

## Persistence options compared

| Option | Best for | Notes |
|---|---|---|
| `@AppStorage` / `UserDefaults` | Small settings | Not for secrets or large data |
| **SwiftData** | Most new apps | Swift-native, works with SwiftUI and CloudKit |
| Core Data | Existing apps, complex needs | Mature; SwiftData is built on similar foundations |
| [GRDB](https://github.com/groue/GRDB.swift) | Direct SQLite control | Popular open-source SQLite toolkit |
| Files (JSON/Codable) | Simple documents | Easy to reason about |
| Keychain | Tokens, passwords | Encrypted by the system |
| CloudKit | Sync across a user's devices | Free tier included with the developer program |

---

## Best courses

### Free

| Course | Notes |
|---|---|
| [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui) | **Best pick for beginners.** Daily lessons, projects and checkpoints |
| [Develop in Swift tutorials](https://developer.apple.com/tutorials/develop-in-swift/) | Apple's own beginner curriculum |
| [Apple SwiftUI tutorials](https://developer.apple.com/tutorials/swiftui) | Short, polished official tutorials |
| [Stanford CS193p](https://cs193p.sites.stanford.edu/) | University-level SwiftUI lectures |
| [Swiftful Thinking YouTube](https://www.youtube.com/@SwiftfulThinking) | Free video playlists from beginner to advanced |
| [Sean Allen YouTube](https://www.youtube.com/@seanallen) | iOS interview prep and career videos |
| [WWDC videos](https://developer.apple.com/videos/) | Official sessions, many with sample code |

### Paid

| Course | Notes |
|---|---|
| [Hacking with Swift+](https://www.hackingwithswift.com/plus) **(paid)** | Advanced tutorials and series |
| [Kodeco iOS courses](https://www.kodeco.com/ios) **(paid)** | Large library of courses and books (formerly raywenderlich.com) |
| [Point-Free](https://www.pointfree.co/) **(paid)** | Advanced Swift, functional architecture and TCA |
| [objc.io books and Swift Talk](https://www.objc.io/) **(paid)** | Deep books (Advanced Swift, Thinking in SwiftUI) |

---

## Best books

| Book | Author(s) | Cost | Notes |
|---|---|---|---|
| [The Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/) | Swift project | Free | The official language book |
| [Advanced Swift](https://www.objc.io/books/advanced-swift/) | Chris Eidhof, Ole Begemann, Florian Kugler, Ben Cohen | **(paid)** | Deep language internals |
| [Thinking in SwiftUI](https://www.objc.io/books/thinking-in-swiftui/) | Chris Eidhof, Florian Kugler | **(paid)** | The mental model behind SwiftUI |
| [Swift in Depth](https://www.manning.com/books/swift-in-depth) | Tjeerd in 't Veen | **(paid)** | Intermediate language skills (older Swift version) |
| [iOS App Development with SwiftUI and Xcode (Kodeco)](https://www.kodeco.com/books/swiftui-apprentice) | Kodeco team | **(paid)** | SwiftUI Apprentice, project-based |

---

## Recent changes to know

| Year | Change |
|---|---|
| 2023 | `@Observable` macro, SwiftData, `#Preview` macro |
| 2024 | Swift 6 with complete data-race safety in Swift 6 language mode; Swift Testing; Swift moved to the `swiftlang` GitHub organisation |
| 2025 | Version numbers aligned across platforms (iOS 26, Xcode 26); Liquid Glass design; Swift 6.2 "approachable concurrency"; Foundation Models framework for on-device LLM access |
| 2026 | Swift 6.4 (September): Swift Build as the default SwiftPM build engine, `~Sendable`, async calls in `defer`, `@C` for exposing functions to C, Swift Testing/XCTest interoperability. Xcode 27 (Apple silicon only) with expanded agentic coding and a new Device Hub; iOS 27 |

Old tutorials that use `ObservableObject`/`@Published`, `NavigationView` or completion-handler networking still work, but prefer `@Observable`, `NavigationStack` and `async`/`await` in new code.

---

## Projects to build

1. **Tip calculator or unit converter** (Stage 2): forms and state.
2. **Habit tracker** (Stage 2-3): lists, navigation, SwiftData.
3. **Weather app** using [WeatherKit](https://developer.apple.com/weatherkit/) or a free API (Stage 3-4): networking, location, error states.
4. **Photo journal** (Stage 3-6): PhotosPicker, MapKit, SwiftData, search.
5. **Expense tracker with charts** (Stage 3-6): Swift Charts, widgets, App Intents shortcuts.
6. **Concurrent downloader** (Stage 4): TaskGroup, cancellation, Swift 6 mode.
7. **Reading list with iCloud sync** (Stage 6): CloudKit, background refresh, notifications.
8. **Subscription app** (Stage 6-7): StoreKit 2 with a paywall and restore purchases, tested in the StoreKit test environment.
9. **On-device AI feature** (Stage 6): summarise notes with the Foundation Models framework, with graceful fallback on unsupported devices.
10. **Ship it** (Stage 7): put one of these on the App Store. A shipped app is the strongest portfolio item.

---

## Common mistakes

1. **Skipping Swift basics** and copying SwiftUI code without understanding optionals and value types.
2. **Force unwrapping** (`!`) everywhere and crashing in production.
3. **Putting all logic in views.** Move it into `@Observable` models or services.
4. **Recreating `@State`-owned objects** in initialisers and losing state.
5. **Using `UserDefaults` for secrets** instead of the Keychain.
6. **Ignoring concurrency warnings.** Swift 6 mode will turn them into errors.
7. **Not testing on a real device** (performance, camera, notifications, memory).
8. **Ignoring accessibility and Dynamic Type.**
9. **Tutorial hell.** After 100 Days of SwiftUI, build your own idea.

---

## Interview preparation

Topics frequently reported in public iOS interview experiences:

- Value vs reference types, copy-on-write
- ARC and retain cycles (`weak`/`unowned` in closures)
- Optionals and error handling
- Protocols, generics, `some` vs `any`
- SwiftUI data flow (`@State`, `@Binding`, `@Observable`, `@Environment`) and view identity
- Swift concurrency: actors, `@MainActor`, `Sendable`, task cancellation
- App lifecycle, background execution
- Architecture trade-offs (MVVM, TCA), dependency injection, testing
- Take-home or live coding: build a list-detail app that fetches JSON, with tests

Practise general algorithm questions in Swift on [LeetCode](https://leetcode.com/) and review [Swift Evolution](https://www.swift.org/swift-evolution/) for language-design discussions.

---

## FAQ

**How long does it take to learn Swift and iOS development?**
Two to three months to build simple apps; five to eight months of steady work to be ready for a junior iOS role with a portfolio.

**Should I learn SwiftUI or UIKit first?**
SwiftUI. Learn UIKit later to work in existing codebases.

**Do I need a Mac to learn iOS development?**
For building and shipping iOS apps, yes (Xcode is macOS only, and Xcode 27 requires Apple silicon). Swift itself runs on Linux and Windows, and Swift Playgrounds runs on iPad.

**Is Swift hard to learn?**
Swift is one of the friendlier modern languages. Concurrency and generics are the harder parts; leave them until the basics feel easy.

**How much does it cost to publish an iOS app?**
The Apple Developer Program is 99 USD per year. Learning, Xcode and testing on your own device are free.

**Is iOS development still a good career in 2027?**
iOS remains a large platform with strong demand for experienced developers, though junior roles are competitive. Shipped apps and solid fundamentals make the difference.

**Swift vs Flutter vs React Native?**
Swift gives the best native performance, newest Apple APIs on day one, and the best platform feel. Cross-platform frameworks save time when you must ship to Android too. If you want to be an Apple-platform specialist, learn Swift.

**What is the best free course to learn SwiftUI?**
100 Days of SwiftUI, together with Apple's official tutorials. Stanford CS193p is excellent if you prefer university-style lectures.

**Is Objective-C still needed?**
Rarely for new work. You may meet it in older codebases; learn to read it if your job requires.

---

## Where to go next

- **Other Apple platforms:** watchOS, macOS and visionOS with the same SwiftUI skills; see [Apple Developer pathways](https://developer.apple.com/pathways/).
- **Server-side Swift:** [Vapor docs](https://docs.vapor.codes/).
- **Design:** the [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) and [Apple Design Resources](https://developer.apple.com/design/resources/).
- **Community:** [Swift Forums](https://forums.swift.org/), local CocoaHeads groups, and conferences whose talks are posted online.

---

## Contributing

Corrections and additions welcome. Apple's platforms change every June, so updates are especially valuable.

- Open an issue for outdated APIs, broken links or missing topics.
- Pull requests: mark paid resources **(paid)**, no affiliate links, and explain in one line why a resource belongs.

If this helped you, a star helps others find it.

## License

Content is licensed under [CC BY 4.0](LICENSE). Swift, Xcode, iOS and related marks are trademarks of Apple Inc.; used here only to identify the products discussed.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
