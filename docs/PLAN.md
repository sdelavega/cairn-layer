# Cairn Layer Project Plan

Planning draft. Scope summary lives in the [README](../README.md); this document does not repeat it.

---

## 1. Design rules

These are fixed. Everything else in this plan follows from them.

1. **Translate, do not emulate the kernel.** Nothing virtualizes or imitates XNU: no XNU code, no kernel module, no syscall interception, no process that plays the role of the kernel. Darwin and Mach interfaces are translated in user space onto host facilities. This is possible because macOS applications reach the kernel only through libSystem: Apple supports neither static linking nor a stable syscall ABI. A Mach translation layer is part of the design (section 4).
2. **POSIX is the target; Linux is the first port.** Code is written against POSIX plus a small, explicit host-port layer. Anything Linux-specific lives in that layer and nowhere else.
3. **Swift is first-class.** Swift binaries are a Phase 1 target, not a later addition, and SwiftUI is on the roadmap as its own track.
4. **Independent of Darling.** Cairn Layer does not build on Darling's architecture or follow its direction. Darling is prior art to learn from and, file by file, a possible source of code where that code is useful and its license fits. The same goes for every other project in section 3.
5. **Stapled to macOS 26.** One release, pinned to an exact 26.x version. The project does not chase a moving target. The target may advance only when developers have broadly stopped shipping Intel builds, by an explicit decision, and in whole releases. Since every later macOS is arm64-only, advancing also means arm64 hosts; until then x86_64 is the only supported architecture.
6. **Two worlds, one boundary.** A process contains Mach-O code built for the Darwin ABI and host libraries built for the host's. They never call each other directly. Every crossing goes through a defined boundary inside the layer's own libraries (section 7).

---

## 2. The goal and the bet

**Who it is for.** The same people Wine is for. Wine's users could buy a Windows machine, usually for less than the alternative, and choose not to: they want to stay on the system they picked and still run a few applications that were never ported to it. Cairn Layer is for people who feel that way about the Mac. The competition is therefore not a cheaper Mac. It is doing without the app.

Two consequences:

- App priority follows demand. What matters is which Mac-only apps people on other systems actually want, not which are easiest to support.
- Integration with the host desktop matters as much as fidelity. These users chose their system and do not want a Mac desktop inside it.

One caution about the comparison: Wine's audience is large because a great deal of must-have software is Windows-only. The Mac-only catalog is smaller, and much of it is sold through the App Store or leans on Metal, both outside scope. Whether enough wanted apps remain is a question for the census.

**The bet.** Wine works partly because Win32 is a stable contract. macOS frameworks change every year. The bet is that pinning to one release, and to apps distributed outside the App Store, makes the problem finite enough to finish a useful subset.

"Finite" is not "tractable". For the bet to pay off, these have to be true:

1. **Churn is the binding constraint.** The evidence so far points the other way. GNUstep has worked on AppKit since the 1990s and Cocotron stalled. Neither is close enough to a current release for churn to be what stops it; surface area and too few contributors are. A fixed target only guarantees the goalposts stop moving once you get near them.
2. **The apps worth running use a subset small enough to implement.** Apps built on cross-platform toolkits touch a narrow slice of macOS but usually ship Linux builds already. The apps people lack on Linux are Mac-only native apps, which are the deepest users of AppKit, SwiftUI, and Apple-only services.
3. **A frozen target stays useful.** Apps that run on macOS 26 today will raise their minimum OS over time. On x86_64 hosts the catalog is frozen from the start, because 26 is the last Intel release.
4. **There are enough contributors.** There are currently no people, funding, or timeline behind this plan.

Phase 0 has to produce evidence for points 1 to 3 before framework code is written.

---

## 3. Prior art

To be surveyed in Phase 0 for lessons and for reusable code. None of these sets Cairn Layer's direction.

- **Darling.** Mach-O loading and Apple's open-source system libraries on Linux, with a userspace server that reimplements XNU's interfaces wholesale. That is the kernel imitation rule 1 excludes. Our understanding is that Darling's earliest versions translated at the libSystem boundary, as chosen here, and moved away from it. Phase 0 must find out why, because those reasons are the best available list of what will go wrong.
- **maloader.** A small in-process Mach-O loader for Linux that maps libSystem calls onto the host libc. Closest existing match to rule 1.
- **GNUstep, Cocotron.** Source-level reimplementations of Foundation and AppKit. Not binary compatible with Apple's Objective-C ABI as they stand.
- **Open-source Swift.** The Swift runtime and standard library, libdispatch, swift-foundation, and swift-corelibs-foundation (which includes a CoreFoundation that already runs on Linux without Mach).
- **Apple's open-source releases.** The Objective-C runtime, dyld, and others, under APSL.
- **Wine.** Not for code, but for process: conformance tests run against the real OS, and strict contributor provenance rules.

---

## 4. Mach translation, and where the line is

Mach cannot be avoided. Apple's frameworks and many apps use Mach ports and messages for run loops, XPC, service lookup, and their own IPC. Cairn Layer provides the Mach API and implements it by translation.

**What the layer does**

- Local calls map directly: time, virtual memory, semaphores, task and thread information about the calling process.
- Ports and messages are implemented in user space over host IPC (sockets, descriptor passing, shared memory). Port rights can be sent between cooperating processes.
- Service lookup (the bootstrap role) is handled by a small per-session broker. The broker introduces processes to each other and tracks names. It is an IPC service, not a kernel.

**What keeps it from becoming a fake kernel**

A complete Mach implementation with a central broker drifts toward exactly what rule 1 forbids. These limits hold the line:

- The broker owns no process, thread, or memory state. It never schedules, maps memory, or delivers signals.
- No process gets control of another through Mach. Task and thread ports for other processes are not provided.
- Semantics are implemented to the extent applications observe them, not to match XNU's internals.

**What this still costs**

- Mach IPC semantics (right types, dead-name and no-senders notifications, port sets, out-of-line memory) are intricate. Getting them right over host IPC is a major piece of work and a major source of subtle bugs. It needs a design document before code.
- Apple's open-source components that assume Mach will run against the translation layer, so its fidelity bounds theirs.
- Every Darwin type crossing libSystem is translated by hand: `struct stat`, `dirent`, socket addresses, errno values, signal numbers, flag constants.
- Debuggers and process-inspection tools are out.
- Chromium-based apps, including Electron, are no longer excluded outright, but they are among the heaviest Mach users and also need GPU surface sharing. Treat them as late and hard.

---

## 5. Swift

Swift on macOS is ABI-stable: apps do not bundle the runtime, they link the system's. So Cairn Layer must provide a binary-compatible Swift runtime and standard library, and binary-compatible Swift framework modules.

**What helps**

- The runtime, standard library, concurrency runtime, and libdispatch are open source under Apache-2.0. The Swift ABI is publicly documented, which is more than can be said for AppKit.
- A growing part of Foundation's core is open source as swift-foundation. How much of macOS 26's Foundation it covers needs measuring.

**What is hard**

- On macOS, Swift is built with Objective-C interop. Swift classes are Objective-C classes. The Swift runtime therefore needs an Objective-C runtime that implements Apple's ABI. Apple's is APSL-licensed and assumes Darwin; the alternative is writing one.
- The open Swift libraries must be built for the Darwin ABI on a non-Apple host, against the layer's internal headers (section 7) instead of Apple's SDK. That toolchain setup is unproven and is a Phase 0 item.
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
- **System fonts and symbols.** Apps assume San Francisco and SF Symbols exist. Neither can be redistributed, and no metric-compatible substitutes exist today. Until they do, text will truncate and layouts will shift.
- **Apple's current look.** Apps built for macOS 26 pick up the system's visual style automatically. The goal is compatible behavior and layout with an original theme, not a pixel-identical copy. That is both cheaper and legally safer.
- **Machine identity.** Apps ask for model, serial number, hardware UUID, and OS build, often for licensing.
- **Text input, accessibility, printing, audio, video.**
- **Private APIs.** Real apps call them. How their behavior may be learned is a legal question (section 11).

Which of these matter most is an empirical question for the Phase 0 census.

---

## 7. Architecture sketch

### The host boundary

This is the largest unproven part of the design. Mach-O code uses Cairn Layer's libSystem; the host's windowing, GPU, font, and audio libraries use the host libc. Sharing one process raises questions that must be settled before anything is built on top:

- Two allocators. Memory allocated on one side must never be freed on the other.
- Two thread-local storage schemes, and on x86_64 two thread registers to keep valid at once.
- Threads. A thread started by Darwin-side code must also be a valid host thread before it may enter a host library, and the reverse for callbacks.
- Signals, `fork`, and `errno`, each of which both sides believe they own.

The rule (design rule 6): only the layer's own libraries cross, through a narrow, audited set of entry points that switch whatever state needs switching. Wine's separation of Windows-side and Unix-side code is the model to study. If the boundary proves unworkable in process, the fallback is to move host-facing work such as rendering into a helper process, which is costly for graphics.

### No SDK

Cairn Layer does not offer an SDK. Nobody builds applications against it. Applications, and the project's own test programs, are built on macOS with Apple's tools, and the layer's job is to run the result unmodified.

The layer's own libraries still have to compile against each other: its AppKit needs declarations for its Foundation, which needs them for its libSystem. Those are internal build headers and Swift modules. They are written by the project, cover only what the project's own code uses, are not installed, and carry no compatibility promise. A real SDK, one whose output also runs on macOS, is something to consider only if the layer ever becomes mature enough to deserve it.

### Languages and build

Memory-safe languages are preferred wherever the binary interface allows.

- **Rust** for the loader, the Mach broker, the host-port layer, the host side of the boundary, and as much of libSystem and the Mach layer as practical. The loader and broker parse untrusted input and are ordinary host programs, so Rust fits them without complication.
- **C and assembly** only where Rust cannot express the interface: C-variadic entry points such as `printf` and `open`, `setjmp`/`longjmp`, and low-level stubs. Darwin-side Rust cannot use the standard library, because it would be building the libc that library depends on, so expect `no_std` code with a dense unsafe surface at the ABI edge. The safety benefit there is real but smaller than usual.
- **Swift** for the Swift-only frameworks, and for the Objective-C frameworks where it can produce the exact Objective-C binary interface: classes an app can subclass, with matching symbols and instance-variable layout. Recent Swift can implement a class declared in an Objective-C header, which is the intended route. Whether that is sufficient for AppKit and Foundation is unproven.
- **Objective-C** where Swift cannot match the interface. Rust is not an option here: it can register classes at run time but cannot export the static class and instance-variable symbols that app binaries link against.
- **CMake** drives the whole build, including the Rust and Swift parts.

Cost to acknowledge: four languages and three toolchains, each cross-targeting the Darwin ABI from a non-Apple host, narrows the pool of people who can work across the stack.

### Layers

1. **Loader.** An ordinary host executable that maps Mach-O images, applies fixups, sets up thread-local storage, and registers Objective-C and Swift metadata. Provides the dyld API. Port Apple's dyld or write a new one: open decision.
2. **libSystem.** Implemented on the host's POSIX libc, translating Darwin's types and constants. Non-POSIX needs (thread register setup, kqueue, low-level waiting) go through the host-port layer.
3. **Mach translation layer.** Ports, messages, and local Mach calls over host IPC, with a per-session broker for service lookup (section 4).
4. **Language runtimes.** Objective-C runtime with Apple's ABI; Swift runtime, standard library, and concurrency; libdispatch.
5. **Foundation.** CoreFoundation, Objective-C Foundation, Swift Foundation and the bridging between them.
6. **Services, by API and not by daemon.** XPC over host IPC with helpers spawned directly. Preferences as files. Pasteboard mapped to the host clipboard. LaunchServices mapped to host desktop conventions. Keychain mapped to the host secret store.
7. **Graphics and text.** Core Graphics, Core Text, Core Animation over host libraries, with a compositor presenting to the host windowing system. The 2D renderer, text shaper, and GPU API are not chosen. No mature implementation of Metal on a portable GPU API is known to exist to borrow from, so the Metal deferral is larger than it looks.
8. **AppKit.**
9. **SwiftUI and the Swift-only frameworks.**
10. **Code signing and entitlements.** Parse and verify for real, answer queries truthfully, enforce nothing. A blanket "valid" would defeat apps' own integrity checks, and invented data produces undebuggable failures.
11. **Prefix.** An isolated macOS-like filesystem layout per installation. A prefix is an organizational convenience, not a sandbox (see SECURITY.md).
12. **Machine identity.** Each prefix gets stable, synthetic identifiers (serial, hardware UUID, model) that are consistent across calls and recognizably not Apple's. This is the one place the layer must make up an answer; it does so once, openly, and never imitates a real device.
13. **Tracing and debugging.** Per-subsystem trace channels in every library, and enough loader support for a host debugger to see Mach-O images and symbols. Without these nobody can diagnose a failing app, so they are part of Phase 1, not tooling for later.

x86_64 only for now (design rule 5). Designs should still avoid baking in x86 assumptions, because any later target is arm64. Darwin's arm64 ABI differs from the usual POSIX one in ways that have not been investigated (thread-local storage register, variadic calls, page size, pointer authentication).

---

## 8. Verification

Correct behavior is defined by a conformance test suite: small programs that exercise public API and assert on observable results.

- Every test must pass on real macOS 26 first. Hosted macOS CI runners are Apple hardware and can serve as the reference.
- The same test binary then runs under Cairn Layer.
- Tests live in the repository as source and are built in CI. Binaries built with Apple's toolchain can contain Apple's code and are not committed or redistributed.
- A behavior claim without a test that passes on real macOS is not accepted as a reason for an implementation.

The suite doubles as the project's clean-room record.

**Measuring progress.** Two numbers, published: the conformance pass rate, and the share of symbols imported by census apps that are implemented (not merely present).

---

## 9. Hybrid mode

Hybrid means loading Apple's own framework binaries from a macOS installation the user supplies. It is neither planned nor ruled out. Two things limit it:

- **Technical.** Apple's frameworks expect Apple's system daemons and kernel services behind their Mach calls. The translation layer carries messages; it does not supply those peers. Only libraries with few system dependencies could plausibly be loaded, which makes hybrid a narrow tool, not a shortcut past AppKit or SwiftUI.
- **Legal.** See LEGAL.md. The defensible case is narrow and needs counsel.

It will not be designed for until both a concrete use and a legal opinion exist.

---

## 10. Roadmap

Phases end on exit criteria, not dates.

### Phase 0: Evidence and decisions

No framework code. The spikes are throwaway and are ordered to retire the largest unknowns first: the host boundary, the Swift runtime on a translated libSystem, and Mach translation. Graphics is hard but understood, and comes later.

**No schedule.** There is no timeline and no one committed to the work yet. This plan is a statement of intent: it exists so the idea is written down precisely enough for others to judge, correct, or pick up.

Exit when all of these exist:

- **Legal questions in section 11 answered**, with input from counsel or a software freedom organization.
- **Prior-art survey** of the projects in section 3: what went wrong for in-process translation before, and which code is reusable under which license.
- **App census.** At least 30 Mac-only, non-App Store apps. For each: linked frameworks, imported symbols, UI stack (Objective-C AppKit, Swift with AppKit, SwiftUI, Catalyst, Electron, other), and direct Mach usage. Candidates come from demand: what people on other systems ask for. Output: 3 to 5 milestone apps and a ranked list of frameworks and symbols.
- **Loader spike.** A C "hello world" Mach-O built by Apple's toolchain runs on Linux through a throwaway loader and libSystem shim, with no kernel component.
- **Boundary spike.** The same program opens a host window through a host library from Mach-O code, with threads on both sides, and a written boundary design comes out of it.
- **Mach translation design document**, covering port rights across processes, the broker's responsibilities, and the limits in section 4.
- **Toolchain spike.** The open-source Swift runtime built for the Darwin ABI on Linux, or a written account of why it cannot be.
- **Language spikes.** A Rust library built for the Darwin ABI without the standard library and loaded by the loader spike. An Objective-C class implemented in Swift that an Xcode-built test program subclasses and calls, with instance variables.
- **Reference environment pinned** to an exact 26.x, with one conformance test running on real macOS in CI.

**Rescope trigger:** if the census shows most of the catalog depends on WebKit or Metal, rewrite this plan before continuing.

### Phase 1: Command-line programs, Objective-C and Swift

Exit when unmodified binaries built with Xcode for macOS 26 run on x86_64 Linux and pass conformance tests covering: C and POSIX basics; Objective-C with Foundation; Swift with the standard library, concurrency, Dispatch, and Foundation. Trace channels work, and a host debugger can show a symbolized backtrace through Mach-O frames.

### Phase 2: First window

Exit when two self-written AppKit apps, one Objective-C and one Swift, both loading a nib, show a window, draw, respond to a button and a menu, and quit cleanly.

### Phase 3: Named apps, and first SwiftUI

Exit when the AppKit milestone apps from the census are usable for their primary workflow, and a minimal SwiftUI app (a window with text, a button, and state) runs.

### Phase 4: Breadth

SwiftUI depth, wider app coverage, performance, packaging, a second host port.

---

## 11. Open decisions

1. **Status of SDK headers and Swift interface files as sources.**
2. **How private API behavior may be learned.**
3. **Mach translation design:** transport, broker scope, how far semantics go.
4. **Objective-C runtime:** port Apple's (APSL) or write one.
5. **Loader:** port Apple's dyld (APSL) or write one.
6. **Hybrid mode:** whether a legally sound, technically useful form exists.
7. **Graphics stack:** 2D renderer, text shaper, GPU API; Wayland or X11 first.
8. **Exact reference version.**

---

## 12. Contribution model

- The census, the prior-art survey, and conformance tests are the useful contributions during Phase 0.
- Every PR carries the attestation in CONTRIBUTING.md.
- The design rules in section 1 are not up for debate inside this project.
- Decision-making is described in GOVERNANCE.md.
- These documents are public on purpose; stating the idea is the point. What the project will not do before Phase 1 exits is promise working software or recruit on the strength of it.
