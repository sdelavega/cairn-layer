# Cairn Layer

A planned compatibility layer for running macOS GUI applications on Linux by reimplementing the frameworks and system services they depend on. The target is one fixed release: macOS 26 (Tahoe), the last release that supports Intel Macs.

**Status: planning only. There is no code and nothing runs.** The documents here define scope, legal posture, and the questions that must be answered before framework code is written. See the [plan](docs/PLAN.md) for what has to be true for this to work, and what is still undecided.

## What it is

- A reimplementation of the macOS userland an app expects: loader, system libraries, AppKit, and the graphics and text stack underneath it.
- Not a CPU emulator. A binary runs only on a host of the same architecture (an x86_64 slice on x86_64 Linux, an arm64 slice on aarch64 Linux). x86_64 is the first target; arm64 has known ABI and platform differences that are not yet investigated.
- Not a VM, and not a way to run Apple's own frameworks. The project does not ship or load Apple binaries.

## Scope

**In:** GUI applications that run on macOS 26 and are distributed outside the Mac App Store (Developer ID, ad-hoc signed, or unsigned), using public frameworks.

**Out:**

- App Store binaries and anything FairPlay-encrypted. Permanently out, not deferred.
- CPU translation (running arm64 slices on x86_64 or the reverse).
- macOS releases after 26.
- High-performance Metal and games, full private-framework coverage, kernel and system extensions. Deferred, possibly forever.
- Hosts other than Linux, for now.

## Relationship to Darling

[Darling](https://www.darlinghq.org/) already has a Mach-O loader, a userspace kernel server, and partial framework implementations. Cairn Layer does not intend to rebuild those. Whether it is a fork, a downstream, or a set of upstream contributions to Darling is the first open decision in the plan, and it constrains the license.

## Documents

- [Project Plan](docs/PLAN.md): the bet, the risks, architecture, roadmap with exit criteria, open decisions.
- [Legal Posture](docs/LEGAL.md): what contributors may and may not use as sources. Not legal advice.
- [Contributing](docs/CONTRIBUTING.md): what can usefully be contributed today.

## License

**Not yet chosen, which means nothing here is licensed for reuse yet.** No code will be accepted until a LICENSE file exists. The constraints on the choice are in [LEGAL.md](docs/LEGAL.md#licensing).

Mac and macOS are trademarks of Apple Inc. This project is not affiliated with or endorsed by Apple.
