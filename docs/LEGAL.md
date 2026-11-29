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

**Open question: Swift interface files.** The same question, sharper. Matching a Swift module's ABI means reproducing its declarations exactly, and Apple's interface files also contain the bodies of inlinable functions, which are Apple's code. Working rule: declarations may be consulted as API facts; no body is ever copied or paraphrased.

**Open question: names from Apple binaries.** Whether exported symbol tables and Objective-C metadata of Apple's own binaries may be consulted (names only, no code) is undecided. Until it is, do not use them.

**May not be used:**

- Disassembly or decompilation of Apple binaries, or notes derived from it.
- Leaked, confidential, or NDA-covered Apple material, including source available only under restricted terms (for example corecrypto).
- Knowledge gained from access to Apple's proprietary source.
- Third-party reimplementations that were themselves produced by reverse-engineering Apple binaries, whatever their license. An open license on the result does not clean the method.

## Contributor eligibility

You may not contribute to a component if you have seen Apple's proprietary source for it, or have disassembled or decompiled Apple's implementation of it. This applies regardless of how the access came about. If you are unsure, ask before writing code.

## No Apple material in the repository

The project does not distribute:

- Apple frameworks, libraries, or any other Apple binaries.
- Apple fonts (including San Francisco), SF Symbols, system images, sounds, or localized system strings. Substitutes must be independently created or openly licensed.
- Third-party application binaries. Test fixtures are self-written apps or open-source apps built from source.
- Binaries built with Apple's toolchain, including the project's own tests. They can contain Apple's inlined SDK code and runtime support libraries. Tests are kept as source and built in CI.
- Imitations of Apple's artwork or visual design. The layer has its own theme.

## FairPlay and App Store binaries

Out of scope permanently. The project does not implement, distribute, or link to FairPlay decryption, and will not accept work whose purpose is running decrypted App Store binaries.

## Code signing, hardened runtime, entitlements

The layer does not enforce Apple's platform policy: unsigned and ad-hoc signed apps run, and hardened-runtime restrictions are not applied. That is a policy choice about a foreign host, comparable to running with Gatekeeper disabled.

The layer does not lie to applications. When an app asks whether a signature is valid or what entitlements a binary has, the answer is computed from the actual binary. Returning unconditional success would defeat apps' own tamper and license checks, which conflicts with the purpose stated above.

## Machine identity

Applications ask for hardware identifiers. The layer generates synthetic ones per installation. They are never copied from, or formatted to pass as, a real Apple device.

## Applications' own licenses

Some Mac applications are licensed for use on Apple hardware only. Whether a given application may be run under the layer is between its user and its vendor. The project gives no assurance either way and does not help bypass license enforcement.

## Hybrid mode

Hybrid means loading Apple's own framework binaries from a macOS installation the user supplies. It is undecided: not built, not ruled out. If it is ever built, all of these hold:

- The project never distributes, downloads, or extracts Apple binaries. The user supplies them.
- It is off by default, and nothing the project ships depends on it.
- Contributors do not use it to study Apple's implementation. Observing a real framework's internals through the layer counts as disassembly under the Sources rules.
- It is not merged until counsel has reviewed the specific design.

"It is the user's copy" does not settle the question on its own. Apple's macOS license limits the software to Apple-branded hardware, so on an ordinary PC the user would be outside their license and the project would be helping. The narrow case that looks defensible is a user running the layer on their own Mac under another operating system. Whether that holds, and whether jurisdictions with statutory interoperability rights widen it, is for a lawyer.

PLAN.md explains why hybrid is also of limited technical use.

## Licensing

Original code and documentation in this project are licensed **LGPL-3.0-or-later**. The LGPL text is in `COPYING.LESSER`; it incorporates the GPL, in `COPYING`.

**Why LGPL and not GPL.** Proprietary applications are loaded against these libraries at run time; that is the project's purpose. What the GPL adds over the LGPL is reach into programs that link the libraries. Here that reach either does not apply, and so adds nothing, or does apply, and so creates a problem for anyone distributing the layer alongside an application. The LGPL still requires changes to the layer itself to be published. Wine uses the LGPL for the same reason.

**Why version 3.** The Swift runtime and libdispatch are Apache-2.0, which is compatible with version 3 of the GPL family and not version 2.

**Imported components keep their own licenses**, recorded per component:

- Apache-2.0 (Swift, libdispatch), MIT (Cocotron), and LGPL (GNUstep) code can be used.
- APSL 2.0 code (Apple's Objective-C runtime, dyld) is considered GPL-incompatible by the FSF. It must stay a separate library with its license intact, never mixed into LGPL files. Whether an LGPL framework may link against an APSL runtime in the same process is believed fine, since the framework merely uses that library, but it is a question for counsel before one is adopted.
- GPLv3 code (Darling) makes any library it is compiled into GPLv3, which reintroduces the problem the LGPL choice avoids. Do not import it into a library that applications link.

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
