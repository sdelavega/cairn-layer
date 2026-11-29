# Cairn Layer Project Plan

Planning draft. Scope summary lives in the [README](../README.md); this document does not repeat it.

---

## 1. Design rules

These are fixed. Everything else in this plan follows from them.

1. **No kernel emulation.** No kernel module, no syscall interception, no server process standing in for XNU, no XNU code. Translation happens in process, at the library boundary. This is possible because macOS applications reach the kernel only through libSystem: Apple supports neither static linking nor a stable syscall ABI.
2. **POSIX is the target; Linux is the first port.** Code is written against POSIX plus a small, explicit host-port layer. Anything Linux-specific lives in that layer and nowhere else.
3. **Swift is first-class.** Swift binaries are a Phase 1 target, not a later addition, and SwiftUI is on the roadmap as its own track.
4. **Independent of Darling.** Cairn Layer does not build on Darling's architecture or follow its direction. Darling is prior art to learn from and, file by file, a possible source of code where that code is useful and its license fits. The same goes for every other project in section 3.
5. **One fixed release.** macOS 26, pinned to an exact 26.x version.

---

## 2. The bet

Wine works partly because Win32 is a stable contract. macOS frameworks change every year. The bet is that pinning to one release, and to apps distributed outside the App Store, makes the problem finite enough to finish a useful subset.

"Finite" is not "tractable". For the bet to pay off, these have to be true:

1. **Churn is the binding constraint.** The evidence so far points the other way. GNUstep has worked on AppKit since the 1990s and Cocotron stalled. Neither is close enough to a current release for churn to be what stops it; surface area and too few contributors are. A fixed target only guarantees the goalposts stop moving once you get near them.
2. **The apps worth running use a subset small enough to implement.** Apps built on cross-platform toolkits touch a narrow slice of macOS but usually ship Linux builds already. The apps people lack on Linux are Mac-only native apps, which are the deepest users of AppKit, SwiftUI, and Apple-only services.
3. **A frozen target stays useful.** Apps that run on macOS 26 today will raise their minimum OS over time. On x86_64 hosts the catalog is frozen from the start, because 26 is the last Intel release.
4. **There are enough contributors.** There are currently no people, funding, or timeline behind this plan.

Phase 0 has to produce evidence for points 1 to 3 before framework code is written.

---

## 3. Prior art

To be surveyed in Phase 0 for lessons and for reusable code. None of these sets Cairn Layer's direction.

- **Darling.** Mach-O loading and Apple's open-source system libraries on Linux, with a userspace server emulating XNU. That architecture is excluded by design rule 1. Our understanding is that Darling's earliest versions used in-process libc translation, the approach chosen here, and moved away from it. Phase 0 must find out why, because those reasons are the best available list of what will go wrong.
- **maloader.** A small in-process Mach-O loader for Linux that maps libSystem calls onto the host libc. Closest existing match to rule 1.
- **GNUstep, Cocotron.** Source-level reimplementations of Foundation and AppKit. Not binary compatible with Apple's Objective-C ABI as they stand.
- **Open-source Swift.** The Swift runtime and standard library, libdispatch, swift-foundation, and swift-corelibs-foundation (which includes a CoreFoundation that already runs on Linux without Mach).
- **Apple's open-source releases.** The Objective-C runtime, dyld, and others, under APSL.
- **Wine.** Not for code, but for process: conformance tests run against the real OS, and strict contributor provenance rules.

---

## 4. What rule 1 costs

Choosing library-boundary translation over kernel emulation is a real trade, not a free simplification.

- **Mach is everywhere underneath.** Apple's frameworks use Mach ports for run loops, XPC, and service lookup. Because Cairn Layer reimplements those frameworks, it chooses their internals, and builds them on host primitives instead. But it means Apple's own open-source components that assume Mach need porting, not just compiling.
- **Apps that use Mach directly are limited.** A process-local subset is feasible: time, virtual memory, task and thread info, semaphores, ports used as local handles. Raw Mach messaging between processes is not provided. Chromium-based apps (including Electron) depend on it and are out of scope as a result. Crash reporters that install Mach exception handlers must get a clean error so they fall back to signals.
- **Every Darwin type crossing libSystem is translated by hand.** `struct stat`, `dirent`, socket addresses, errno values, signal numbers, flag constants, and more differ from the host's. Each is a place for subtle bugs.
- **Debuggers and process-inspection tools** are out.
- **Hybrid mode is mostly ruled out technically** (section 9).

---

## 5. Swift

Swift on macOS is ABI-stable: apps do not bundle the runtime, they link the system's. So Cairn Layer must provide a binary-compatible Swift runtime and standard library, and binary-compatible Swift framework modules.

**What helps**

- The runtime, standard library, concurrency runtime, and libdispatch are open source under Apache-2.0. The Swift ABI is publicly documented, which is more than can be said for AppKit.
- A growing part of Foundation's core is open source as swift-foundation. How much of macOS 26's Foundation it covers needs measuring.

**What is hard**

- On macOS, Swift is built with Objective-C interop. Swift classes are Objective-C classes. The Swift runtime therefore needs an Objective-C runtime that implements Apple's ABI. Apple's is APSL-licensed and assumes Darwin; the alternative is writing one.
- The open Swift libraries must be built for the Darwin ABI but against Cairn Layer's own SDK, on a non-Apple host. That toolchain setup is unproven and is a Phase 0 item.
- A Swift framework's ABI is far wider than an Objective-C one: mangled symbols for every declaration, type metadata, witness tables, resilient layouts. Code marked inlinable in Apple's SDK is compiled into apps, so apps also depend on symbols that are not part of the documented API.
- Swift-only frameworks (SwiftUI, Combine, Observation, SwiftData) can realistically only be reimplemented in Swift, with matching module names and declarations. So Swift is necessarily one of the project's implementation languages.
- SwiftUI is closed, very large, and built on private infrastructure. It is the single largest item in this plan.
- Swift interface files raise a sharper version of the SDK header question (see LEGAL.md).

---

## 6. Other things a macOS 26 app expects

- **Layer-backed views.** Apps linked against modern SDKs get them by default, so Core Animation compositing is a prerequisite for the first window.
- **Core Graphics, ImageIO, Core Image.** Closed, and underneath all drawing.
- **Compiled resources.** Nibs and storyboards, asset catalogs, string catalogs. Nearly every AppKit app loads a nib before it shows a window.
- **Services.** XPC, LaunchServices, preferences, pasteboard, notifications, Keychain, URL loading and TLS.
- **WebKit.** Many apps embed `WKWebView`.
- **Metal.** Deferring it excludes more than games.
- **System fonts and symbols.** Apps assume San Francisco and SF Symbols exist. Neither can be redistributed.
- **Text input, accessibility, printing, audio, video.**
- **Private APIs.** Real apps call them. How their behavior may be learned is a legal question (section 10).

Which of these matter most is an empirical question for the Phase 0 census.

---

## 7. Architecture sketch

1. **Loader.** An ordinary host executable that maps Mach-O images, applies fixups, sets up thread-local storage, and registers Objective-C and Swift metadata. Provides the dyld API. Port Apple's dyld or write a new one: open decision.
2. **libSystem.** Implemented on the host's POSIX libc, translating Darwin's types and constants. Non-POSIX needs (thread register setup, kqueue, low-level waiting) go through the host-port layer.
3. **Mach subset.** In process only, as described in section 4.
4. **Language runtimes.** Objective-C runtime with Apple's ABI; Swift runtime, standard library, and concurrency; libdispatch.
5. **Foundation.** CoreFoundation, Objective-C Foundation, Swift Foundation and the bridging between them.
6. **Services, by API and not by daemon.** XPC over host IPC with helpers spawned directly. Preferences as files. Pasteboard mapped to the host clipboard. LaunchServices mapped to host desktop conventions. Keychain mapped to the host secret store.
7. **Graphics and text.** Core Graphics, Core Text, Core Animation over host libraries, with a compositor presenting to the host windowing system.
8. **AppKit.**
9. **SwiftUI and the Swift-only frameworks.**
10. **Code signing and entitlements.** Parse and verify for real, answer queries truthfully, enforce nothing. A blanket "valid" would defeat apps' own integrity checks, and invented data produces undebuggable failures.
11. **Prefix.** An isolated macOS-like filesystem layout per installation.

x86_64 first. Darwin's arm64 ABI differs from the usual POSIX one in ways that have not been investigated (thread-local storage register, variadic calls, page size, pointer authentication).

---

## 8. Verification

Correct behavior is defined by a conformance test suite: small programs that exercise public API and assert on observable results.

- Every test must pass on real macOS 26 first. Hosted macOS CI runners are Apple hardware and can serve as the reference.
- The same test binary then runs under Cairn Layer.
- A behavior claim without a test that passes on real macOS is not accepted as a reason for an implementation.

The suite doubles as the project's clean-room record.

---

## 9. Hybrid mode

Hybrid means loading Apple's own framework binaries from a macOS installation the user supplies. It is neither planned nor ruled out. Two things limit it:

- **Technical.** Apple's frameworks talk Mach to system daemons. Under rule 1 there is nothing on the other end. Only libraries with few system dependencies could plausibly be loaded, which makes hybrid a narrow tool, not a shortcut past AppKit or SwiftUI.
- **Legal.** See LEGAL.md. The defensible case is narrow and needs counsel.

It will not be designed for until both a concrete use and a legal opinion exist.

---

## 10. Roadmap

Phases end on exit criteria, not dates.

### Phase 0: Evidence and decisions

No framework code. Exit when all of these exist:

- **License chosen** and a LICENSE file committed.
- **Legal questions in section 11 answered**, with input from counsel or a software freedom organization.
- **Prior-art survey** of the projects in section 3: what went wrong for in-process translation before, and which code is reusable under which license.
- **App census.** At least 30 Mac-only, non-App Store apps. For each: linked frameworks, imported symbols, UI stack (Objective-C AppKit, Swift with AppKit, SwiftUI, Catalyst, Electron, other), and direct Mach usage. Output: 3 to 5 milestone apps and a ranked list of frameworks and symbols.
- **Loader spike.** A C "hello world" Mach-O built by Apple's toolchain runs on Linux through a throwaway loader and libSystem shim, with no kernel component.
- **Toolchain spike.** The open-source Swift runtime built for the Darwin ABI on Linux, or a written account of why it cannot be.
- **Reference environment pinned** to an exact 26.x, with one conformance test running on real macOS in CI.

**Rescope trigger:** if the census shows most of the catalog depends on cross-process Mach, WebKit, or Metal, rewrite this plan before continuing.

### Phase 1: Command-line programs, Objective-C and Swift

Exit when unmodified binaries built with Xcode for macOS 26 run on x86_64 Linux and pass conformance tests covering: C and POSIX basics; Objective-C with Foundation; Swift with the standard library, concurrency, Dispatch, and Foundation.

### Phase 2: First window

Exit when two self-written AppKit apps, one Objective-C and one Swift, both loading a nib, show a window, draw, respond to a button and a menu, and quit cleanly.

### Phase 3: Named apps, and first SwiftUI

Exit when the AppKit milestone apps from the census are usable for their primary workflow, and a minimal SwiftUI app (a window with text, a button, and state) runs.

### Phase 4: Breadth

SwiftUI depth, wider app coverage, performance, packaging, a second host port.

---

## 11. Open decisions

1. **License.** Recommendation and reasoning in LEGAL.md.
2. **Status of SDK headers and Swift interface files as sources.**
3. **How private API behavior may be learned.**
4. **Objective-C runtime:** port Apple's (APSL) or write one.
5. **Loader:** port Apple's dyld (APSL) or write one.
6. **Hybrid mode:** whether a legally sound, technically useful form exists.
7. **Wayland or X11 first.**
8. **Exact reference version.**

---

## 12. Contribution model

- The census, the prior-art survey, and conformance tests are the useful contributions during Phase 0.
- Every PR carries the attestation in CONTRIBUTING.md.
- The design rules in section 1 are not up for debate inside this project.
- No public announcement or broad recruiting before Phase 1 exits.
