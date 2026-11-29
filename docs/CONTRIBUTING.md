# Contributing to Cairn Layer

Cairn Layer is a macOS-on-POSIX compatibility layer focused on macOS 26 Tahoe GUI apps that are not App Store / FairPlay-encrypted. Contributions are welcome if they stay inside the project’s scope and clean-room rules.

## Before You Start

- Read [PLAN.md](PLAN.md) and [LEGAL.md](LEGAL.md).
- The fixed macOS 26 target is non-negotiable for core work.
- Do not introduce proprietary Apple code, FairPlay decryption, or material obtained under restrictive EULAs.

## How to Contribute

1. Open an issue describing the problem or proposed work. Include a test case or behavioral note when possible.
2. For larger changes, discuss the approach first.
3. Submit a pull request that:
   - Follows the clean-room rules in LEGAL.md.
   - Includes a clean-room attestation in the PR description (e.g. “I have not used proprietary Apple source or decompiled output for this change”).
   - Contains tests or a clear manual test plan.
   - Documents any new public interface or behavioral expectation at the macOS 26 level.

## Good First Areas

- Test apps written against the macOS 26 SDK.
- Stubs or reimplementations of specific AppKit classes or methods needed by a real app.
- Compatibility database entries.
- Documentation improvements.
- Host-integration pieces (clipboard, window management, etc.).

## Code Style and Process

- Keep changes focused.
- Prefer behavior that matches the macOS 26 reference over speculative improvements.
- AI-assisted code is acceptable when you can explain and justify it and it meets the clean-room rules.

Questions? Open an issue.
