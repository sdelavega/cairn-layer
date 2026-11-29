# Legal Posture

This is not legal advice, and no lawyer has reviewed it. It is the boundary the project intends to stay inside, written by non-lawyers. Several points below are marked as open questions; they need review by counsel or a software freedom organization before framework code is accepted.

The applicable law differs by jurisdiction (for example, US fair use and DMCA section 1201(f), and the EU Software Directive's interoperability provisions). The rules here are deliberately stricter than any one jurisdiction may require, so that the project's provenance is easy to defend everywhere.

## Purpose

The project exists to let independently created applications interoperate with a reimplemented environment. Nothing in it is intended to defeat copy protection, licensing checks, or app integrity checks.

## Sources

**May be used:**

- Apple's publicly published developer documentation.
- Apple and Swift open-source releases, under their licenses (see Licensing for the APSL caveat).
- Black-box behavior: test programs run on real macOS, on Apple hardware, observing results through public API.
- Third-party application binaries, to see which frameworks and symbols they import.
- Other open-source reimplementations (GNUstep, Darling, and similar), under their licenses.

**Open question: SDK headers.** The macOS SDK is distributed under Apple's Xcode and SDK license agreement, which limits what it may be used for. Until this is reviewed, the working rule is: headers may be consulted for API facts (names, types, constant values, signatures). No header text, comments, inline function bodies, or macro bodies may be copied into the repository. The project writes its own headers.

**Open question: names from Apple binaries.** Whether exported symbol tables and Objective-C metadata of Apple's own binaries may be consulted (names only, no code) is undecided. Until it is, do not use them.

**May not be used:**

- Disassembly or decompilation of Apple binaries, or notes derived from it.
- Leaked, confidential, or NDA-covered Apple material, including source available only under restricted terms (for example corecrypto).
- Knowledge gained from access to Apple's proprietary source.

## Contributor eligibility

You may not contribute to a component if you have seen Apple's proprietary source for it, or have disassembled or decompiled Apple's implementation of it. This applies regardless of how the access came about. If you are unsure, ask before writing code.

## No Apple material in the repository

The project does not distribute:

- Apple frameworks, libraries, or any other Apple binaries.
- Apple fonts (including San Francisco), SF Symbols, system images, sounds, or localized system strings. Substitutes must be independently created or openly licensed.
- Third-party application binaries. Test fixtures are self-written apps or open-source apps built from source.

## FairPlay and App Store binaries

Out of scope permanently. The project does not implement, distribute, or link to FairPlay decryption, and will not accept work whose purpose is running decrypted App Store binaries.

## Code signing, hardened runtime, entitlements

The layer does not enforce Apple's platform policy: unsigned and ad-hoc signed apps run, and hardened-runtime restrictions are not applied. That is a policy choice about a foreign host, comparable to running with Gatekeeper disabled.

The layer does not lie to applications. When an app asks whether a signature is valid or what entitlements a binary has, the answer is computed from the actual binary. Returning unconditional success would defeat apps' own tamper and license checks, which conflicts with the purpose stated above.

## Hybrid mode

An earlier draft allowed a "hybrid" mode that loads frameworks from a user's own macOS installation. **This is out of scope.** Apple's macOS license restricts the OS to Apple-branded hardware, so "it is the user's copy" does not settle the question. It also blurs the line this document depends on: developers debugging against real Apple frameworks inside the layer is a contamination path. It may be revisited only with legal review.

## Licensing

No license has been chosen. Until one is, nothing in this repository is licensed for reuse and no code contributions will be accepted.

Constraints on the choice:

- **Darling is GPLv3.** Anything derived from Darling's own code carries that license. "License to be determined" is only true for code written from scratch.
- **Proprietary apps will link against these libraries.** A plain GPL framework library raises the question of whether the apps it loads are affected. Wine and GNUstep use the LGPL for this reason. LGPL-2.1-or-later code can be combined into a GPLv3 work, so it remains usable alongside Darling.
- **APSL 2.0 is not GPL-compatible** according to the FSF. Apple open-source components under APSL must stay separate, unmodified-license components. They cannot be merged into GPL or LGPL files. Apache-2.0 components (Swift, libdispatch) are compatible with GPLv3 but not GPLv2.

Recommendation: LGPL-2.1-or-later for original code, per-component licenses recorded for everything imported.

## Contributor certification

Every commit must carry a `Signed-off-by` line under the [Developer Certificate of Origin](https://developercertificate.org/). Every pull request must include the clean-room attestation from the PR template. Maintainers may ask how a piece of behavior was learned; "a conformance test that passes on real macOS" is the expected answer.

## AI-assisted contributions

Allowed, with conditions. The concern is provenance, not whether the author can explain the code: a model can reproduce code it was trained on, under any license or none.

- Disclose AI assistance in the pull request.
- The sign-off and attestation apply in full. You are certifying the origin of code you did not write by hand.
- Do not prompt a model with material this document prohibits, and do not ask one to reproduce Apple's implementation of anything.

## Trademarks

Mac, macOS, and related names are trademarks of Apple Inc., used here only to describe compatibility. The project is not affiliated with or endorsed by Apple.

## Questions

Raise questions about a specific contribution in an issue before doing the work.
