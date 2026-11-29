# Cairn Layer Project Plan
## macOS 26 Tahoe on POSIX — GUI Non-App Store Focus

**Status:** Initial public planning draft  
**Target:** macOS 26 Tahoe (last Intel major release)  
**Scope:** Non-App Store GUI apps. No FairPlay. Clean-room preferred. Signature/entitlement checks as optional shims.  
**CPU stance:** Universal binaries should run on matching host architecture (x86_64 or aarch64). ABI translation is out of scope for now.

---

## 1. Goals and Non-Goals

### Goals
- Run non-App Store macOS 26-era GUI applications on POSIX hosts (Linux first) without a full macOS VM.
- Publish a clear public standard, legal posture, and contribution process so others can staple work onto it.
- Freeze on macOS 26 so the ABI and frameworks are finite.
- Prioritize practical utility for apps that use public frameworks and normal coding practices.

### Non-Goals (initially)
- App Store / FairPlay-encrypted binaries.
- CPU ABI translation.
- Full private-framework or every-edge-case AppKit coverage.
- High-performance Metal/game graphics (later track).
- Chasing current or future macOS releases.

---

## 2. Why This Approach

Wine succeeds in part because Win32 is a stable long-term contract. macOS frameworks churn more. Pinning to macOS 26 removes the moving target. Restricting to non-App Store binaries removes FairPlay and most hard code-signing requirements. Treating signature, hardened runtime, and entitlement queries as shims removes OS-level policy that is not required on a foreign host.

The remaining hard problem is the size of AppKit, Core Animation, Core Text, and related frameworks. That surface is large but finite for a fixed release.

Darling already provides Mach-O loading, a userspace darlingserver, and partial framework work. Cairn Layer should build on or cleanly interoperate with that foundation rather than reimplement the loader and low-level services from scratch.

---

## 3. Architecture Sketch

1. **Mach-O loader** — Sufficient to launch dyld and the process. Prefer reusing or extending existing work.
2. **Userspace kernel server** — Mach IPC, Darwin syscalls, process/thread management (darlingserver model).
3. **libsystem / CoreFoundation / Foundation** — Lower-level frameworks; leverage Apple open-source where license-compatible.
4. **AppKit + Core Animation + Core Text** — Primary GUI surface. Start with windows, views, event loop, basic drawing, menus.
5. **Graphics backend** — Map ordinary GUI to host windowing system. Metal translation is later.
6. **Signature / Security shims** — Thin layers that return success or plausible data.
7. **Prefix / environment** — Isolated macOS-like filesystem layout.

Host: Linux first. Design kept host-agnostic enough for other POSIX systems later. All interfaces pinned to the macOS 26 SDK.

---

## 4. Phased Roadmap

### Phase 0: Foundation
- Public repository, LEGAL.md, CONTRIBUTING.md, this plan.
- Clean-room review process and issue templates.
- Identify exact macOS 26 reference environment for testing.

### Phase 1: Simple GUI
- Stable loader + userspace server for macOS 26-era binaries.
- Minimal AppKit path: NSApplication, NSWindow, NSView, event loop, basic drawing.
- Signature/entitlement shims.
- Small set of Hello World and self-written test apps.
- Compatibility tracking (AppDB-style).

### Phase 2: Useful Apps
- Expand common controls, text, menus, scroll views, basic Core Animation.
- File dialogs, pasteboard, and other frequent services.
- Curated list of real non-App Store apps (open-source first).
- Host integration (clipboard, windows, HiDPI).

### Phase 3: Broader Coverage
- High-frequency semi-private APIs.
- Visual and performance polish for the supported set.
- Optional Metal track.
- Packaging for end users.

Milestones are app-driven: “App X launches and is usable for its primary workflow.”

---

## 5. Contribution Model

- Clear documented interfaces at the macOS 26 level.
- Modular framework components where practical.
- Public compatibility database to guide prioritization.
- Issue/PR templates that require clean-room attestation and test cases.
- Lightweight governance; the fixed macOS 26 target is non-negotiable for the core project.
- Licensing intentionally GPL-compatible.

---

## 6. Immediate Next Steps

1. Stabilize or integrate low-level loader + server path for 26-era binaries.
2. Define 3–5 simple test apps (including ones written against the macOS 26 SDK).
3. Begin first AppKit milestone (window + basic view + event loop).
4. Announce scope and invite contributors who accept the fixed-target and clean-room rules.

---

This is a living document. Corrections and scoped contributions are welcome under the project’s rules.
