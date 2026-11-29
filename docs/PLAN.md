# Cairn Layer Project Plan

Planning draft. Scope summary lives in the [README](../README.md); this document does not repeat it.

---

## 1. The bet

Wine works partly because Win32 is a stable contract. macOS frameworks change every year. Cairn Layer's bet is that pinning to a single release (macOS 26) and to apps distributed outside the App Store makes the problem finite enough to finish a useful subset.

That bet is unproven, and "finite" is not the same as "tractable". For it to pay off, all of these have to be true:

1. **Churn is the binding constraint.** The evidence so far points the other way. GNUstep has worked on an AppKit reimplementation since the 1990s, Cocotron stalled, and Darling runs command-line tools far better than GUI apps. None of them are close enough to a current release for churn to be what stops them; sheer surface area and lack of contributors is. A fixed target does not fix that. It only guarantees the goalposts stop moving once you get near them.
2. **The apps worth running use a subset small enough to implement.** Apps built on cross-platform toolkits (Electron, Qt) touch a narrow slice of macOS, but they almost always ship Linux builds already. The apps people actually lack on Linux are Mac-only native apps, and those are the deepest users of AppKit, SwiftUI, and Apple-only services. The easy apps are the ones nobody needs.
3. **A frozen target stays useful.** Apps that run on macOS 26 today will raise their minimum OS over the following years. On x86_64 hosts the catalog is frozen from the start, because 26 is the last Intel release. The project is aiming at a snapshot whose value decays.
4. **There are enough contributors.** This plan currently has no people, no funding, and no timeline behind it.

None of this means the project should not exist. It means Phase 0 has to produce evidence for points 1 to 3 before anyone writes framework code.

---

## 2. What "macOS 26-era app" really means

The earlier draft of this plan talked only about AppKit, Core Animation, and Core Text. A GUI app that runs on macOS 26 typically also depends on some of the following, none of which had been accounted for:

- **Swift and SwiftUI.** The Swift runtime and standard library are open source. SwiftUI is not, it is large, and new native apps increasingly use it.
- **Layer-backed everything.** Apps linked against modern SDKs get layer-backed views by default, so Core Animation compositing is a prerequisite for the first window, not a later polish item.
- **Core Graphics (Quartz 2D), ImageIO, Core Image.** Closed, and underneath all drawing.
- **Compiled resources.** Nibs and storyboards, asset catalogs (`.car`), string catalogs. Nearly every AppKit app loads a nib before it shows a window.
- **Process and service plumbing.** XPC, launchd, LaunchServices, preferences (cfprefsd), pasteboard, notification center, Keychain, URL loading and TLS.
- **WebKit.** Many apps embed `WKWebView`.
- **Metal.** Deferring it excludes more than games: it sits under much of the modern rendering stack.
- **System fonts and symbols.** Apps assume San Francisco and SF Symbols exist. Neither can be redistributed (see LEGAL.md).
- **Text input, accessibility, printing, audio, video.**

Which of these actually matter is an empirical question. The app census in Phase 0 answers it.

---

## 3. Known hard problems

- **Darling's baseline.** Darling's system libraries track an older macOS release, and its GUI support is rudimentary. Binaries built with current toolchains use newer loader and runtime features. Bringing the base up to 26 may be a large project before any AppKit work starts. The Phase 0 spike measures this.
- **arm64.** Darwin's arm64 ABI differs from Linux's (thread-local storage register, variadic calling convention, page size assumptions, arm64e pointer authentication). "Matching architecture just runs" is an assumption, not a finding. x86_64 goes first; arm64 is a research item.
- **Private APIs.** Real apps call them. They have no public headers or documentation, and LEGAL.md bans disassembling Apple binaries. How private API behavior may be learned at all is an open legal decision (section 7), not a Phase 3 detail.
- **No specification exists.** Apple's documentation describes intent, not exact behavior. The only workable spec is a conformance test suite (section 5).
- **Lying shims.** See section 4, item 7.

---

## 4. Architecture sketch

1. **Mach-O loader and dyld.** Reuse Darling's. Must handle binaries produced by current toolchains.
2. **Userspace kernel server.** Mach IPC, Darwin syscalls, process and thread management (the darlingserver model). This is Linux-specific; other hosts are a non-goal until someone shows up to own one.
3. **System libraries.** libSystem, Objective-C runtime, libdispatch, CoreFoundation, Foundation, Swift runtime. Use Apple's and Swift's open-source releases where the license allows (see LEGAL.md on APSL).
4. **Services.** XPC, launchd, LaunchServices, preferences, pasteboard.
5. **Graphics and text.** Core Graphics, Core Text, and Core Animation, implemented over host libraries, with a compositor that presents to the host windowing system. Wayland or X11 first is undecided.
6. **AppKit.** Application and window lifecycle, nib loading, views, controls, menus, events, text.
7. **Code signing and entitlements.** Parse and verify signatures for real and answer queries truthfully. Do not *enforce* policy: unsigned and ad-hoc apps run, hardened-runtime restrictions are not applied. The earlier draft said shims should "return success or plausible data". That is wrong on two counts. Apps use these APIs to check their own integrity and that of their helpers and updates, so a blanket "valid" defeats the app's own protections. And invented data produces failures that are impossible to debug. A shim reports what is true or returns a documented error.
8. **Prefix.** An isolated macOS-like filesystem layout per installation.

SwiftUI, WebKit, and Metal have no slot above on purpose. Whether and how to cover them depends on the census.

---

## 5. Verification

Correct behavior is defined by a conformance test suite: small programs that exercise public API and assert on observable results.

- Every test must pass on real macOS 26 first. Hosted macOS CI runners are Apple hardware and can serve as the reference without the project owning a Mac.
- The same test binary then runs under Cairn Layer on Linux.
- A behavior claim without a test that passes on real macOS is not accepted as a reason for an implementation.

The suite doubles as the project's clean-room record: it documents how each piece of behavior was learned.

---

## 6. Roadmap

Phases end on exit criteria, not dates. There are no dates because there are no committed people yet.

### Phase 0: Evidence and decisions

No framework code. Exit when all of these exist:

- **License chosen** and a LICENSE file committed.
- **Darling relationship decided**, after talking to Darling's maintainers.
- **App census published.** At least 30 candidate apps (Mac-only, non-App Store, with a slice for the host architecture). For each: linked frameworks, imported symbols, and UI stack (Objective-C AppKit, Swift with AppKit, SwiftUI, Catalyst, Electron, other). Output: the 3 to 5 milestone apps, and a ranked list of frameworks and symbols.
- **Baseline spike written up.** Build a one-window AppKit app with the macOS 26 SDK, run it on current Darling, and document exactly where and why it fails.
- **Reference environment pinned** to an exact 26.x version, with one conformance test running on real macOS in CI.
- **Legal questions in section 7 answered**, ideally with input from counsel or a software freedom organization.

**Rescope trigger:** if the census shows most of the candidate catalog needs SwiftUI, WebKit, or Metal, stop and rewrite this plan before continuing.

### Phase 1: First window

Exit when two self-written test apps (one Objective-C, one Swift, both AppKit, both loading a nib) show a window, draw, respond to a button and a menu, and quit cleanly on x86_64 Linux, with the corresponding conformance tests passing on both macOS and Cairn Layer.

Implies: loader and server working for current-toolchain binaries, nib loading, layer-backed drawing, event loop, truthful signature queries.

### Phase 2: Named apps

Exit when the milestone apps from the census are usable for their primary workflow. Expected work: controls, text, scroll views, file dialogs, pasteboard, preferences, host integration (clipboard, HiDPI, window management), a public compatibility database.

### Phase 3: Breadth

Wider app coverage, performance, packaging for end users. Private API coverage and a Metal track only if section 7 and the census support them.

---

## 7. Open decisions

Ordered by how much they block.

1. **Relationship to Darling.** Fork, downstream distribution, or contribute upstream and keep only governance and the app-driven roadmap here. Recommendation: start upstream-first. A second project splitting a small contributor pool needs a stronger reason than a different roadmap.
2. **License.** Constrained by decision 1 (Darling is GPLv3) and by the fact that proprietary apps will link against these libraries. Details in LEGAL.md. Recommendation: LGPL-2.1-or-later for original framework code.
3. **How private API behavior may be learned.** Imports listed in third-party app binaries are fine. Whether symbol tables and Objective-C metadata of Apple's own binaries may be consulted needs a ruling.
4. **Status of SDK headers as a source.** See LEGAL.md.
5. **Hybrid mode** (loading frameworks from a user's macOS install). Currently out of scope; see LEGAL.md.
6. **Wayland or X11 first.**
7. **Exact reference version** (which 26.x).

---

## 8. Contribution model

- The conformance suite and the census are the entry points for new contributors, and the only useful contributions during Phase 0.
- Every PR carries the attestation in CONTRIBUTING.md.
- The fixed macOS 26 target is not up for debate inside this project.
- Do not announce the project or recruit broadly before Phase 1 exits. A compatibility layer with no running app attracts attention it cannot convert into contributions.

---

## 9. Immediate next steps

1. Contact Darling's maintainers; decide the relationship and the license.
2. Run the baseline spike.
3. Run the census.
4. Stand up the first conformance test on a macOS CI runner.
5. Get the legal questions in front of someone qualified.
