# Cairn Layer

A macOS-on-POSIX compatibility layer. Target: macOS 26 Tahoe (last Intel release). Focus: GUI apps that are not App Store / FairPlay-encrypted. Clean-room (or carefully bounded hybrid) reimplementation. Signature, hardened runtime, and entitlement checks treated as optional shims.

This is not an emulator of the CPU. Universal (x86_64 / aarch64) binaries should just run on a matching host architecture. The hard work is the frameworks and system services that macOS apps expect.

## Status

Early planning and foundation stage. The goal is a public, contributable project with clear scope and legal posture so others can staple work onto it.

## Scope

- **In**: Non-App Store / Developer ID / ad-hoc GUI applications built for macOS 26-era public frameworks.
- **Out** (initially): App Store / FairPlay binaries, bare-metal game graphics, chasing every future macOS release, full private-framework coverage.

## Documents

- [Project Plan](docs/PLAN.md) — goals, architecture sketch, phased roadmap, contribution model.
- [Legal Posture](docs/LEGAL.md) — clean-room rules and boundaries (not legal advice).
- [Contributing](docs/CONTRIBUTING.md) — how to add work.

## Related Work

Darling provides an existing Mach-O loader, userspace kernel server, and partial framework reimplementations. Cairn Layer aims to build on or interoperate with that foundation under a fixed-target, GUI-focused, clean-room posture rather than reinvent the low-level stack.

## License

To be determined. Intentionally GPL-compatible so it can interoperate with Darling-style code. See LEGAL.md for contribution constraints.
