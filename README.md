# Cairn Layer

A planned compatibility layer for running macOS GUI applications on POSIX systems, Linux first, by reimplementing the libraries and frameworks they depend on. The target is one fixed release: macOS 26 (Tahoe), the last release that supports Intel Macs.

**Status: a statement of intent. There is no code, no schedule, and nothing runs.** The documents here define scope, legal posture, and the questions that must be answered before framework code is written. See the [plan](docs/PLAN.md) for what has to be true for this to work, and what is still undecided.

## Who it is for

People who want to run Mac-only applications without switching to a Mac, in the same spirit as people who run Windows applications under Wine.

## What it is

- A reimplementation of the macOS userland an app expects: loader, system libraries, Objective-C and Swift runtimes, Foundation, AppKit, SwiftUI, and the graphics and text stack underneath them.
- Translation, not emulation. Darwin and Mach interfaces are translated onto host facilities in user space. Nothing virtualizes or imitates the macOS kernel: no XNU code, no kernel module, no syscall interception.
- Swift is first-class. Swift binaries are targeted from the first phase.
- Not a CPU emulator. A binary runs only on a host of the same architecture. x86_64 is the first target; arm64 has known ABI and platform differences that are not yet investigated.
- Not a VM. The project does not ship Apple binaries.

## Scope

**In:** GUI applications that run on macOS 26 and are distributed outside the Mac App Store (Developer ID, ad-hoc signed, or unsigned), using public frameworks.

**Out:**

- App Store binaries and anything FairPlay-encrypted. Permanently out, not deferred.
- CPU translation (running arm64 slices on x86_64 or the reverse).
- An SDK. Nobody builds against the layer; apps are built on macOS with Apple's tools and run here unmodified.
- macOS releases after 26.
- Debuggers and other tools that need control over another process's tasks, threads, or memory.
- High-performance Metal and games, full private-framework coverage, kernel and system extensions. Deferred, possibly forever.

## Prior art

Darling, maloader, GNUstep, Cocotron, Wine, and the open-source Swift and Apple releases are all relevant. Cairn Layer is independent of all of them: it follows none of their architectures or goals, and reuses code only file by file where the code is useful and the license fits. See the plan.

## Documents

- [Project Plan](docs/PLAN.md): the bet, the risks, architecture, roadmap with exit criteria, open decisions.
- [Legal Posture](docs/LEGAL.md): what contributors may and may not use as sources. Not legal advice.
- [Contributing](docs/CONTRIBUTING.md): what can usefully be contributed today.
- [Governance](docs/GOVERNANCE.md): who decides, now and after the first milestone.
- [Security](SECURITY.md): what the layer does and does not protect against.

## License

LGPL-3.0-or-later. See [COPYING.LESSER](COPYING.LESSER) and [COPYING](COPYING). Imported third-party components keep their own licenses. The reasoning is in [LEGAL.md](docs/LEGAL.md#licensing).

Mac and macOS are trademarks of Apple Inc. This project is not affiliated with or endorsed by Apple.
