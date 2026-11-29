# Legal Posture

This is not legal advice. It is the practical boundary the project intends to stay inside.

## Core Rules

- **No FairPlay.** App Store binaries that require decryption are out of scope. The project does not implement or distribute FairPlay decryption.
- **Clean-room preferred.** Observation (public headers, Apple open-source under APSL, black-box testing, runtime traces) is separated from implementation. Implementation is written from specifications, not from proprietary Apple source or decompiled output.
- **No distribution of Apple proprietary binaries.** The project does not ship Apple frameworks or libraries. A user may optionally point a hybrid mode at their own macOS installation; that is the user’s copy.
- **Signature, hardened runtime, and entitlement checks are shims.** Thin implementations that return success or plausible data. The project does not re-implement Apple’s security policy.
- **Approved sources only.** Public SDK headers, Apple open-source releases, published documentation, and behavioral tests. Leaked material, restricted repositories (e.g. corecrypto), and sources obtained under restrictive EULAs that prohibit reverse engineering are prohibited.
- **Interoperability purpose.** The work exists to achieve interoperability for existing or independently created applications with a reimplemented environment.

## Contributor Certification

Every contribution must be accompanied by a statement that the contributor has not introduced proprietary Apple code and has followed the clean-room rules. Maintainers review for compliance. AI-generated code is allowed only when a human can explain it and it satisfies the same rules.

## Hybrid Library Cache

Some related projects load frameworks from a user’s own macOS install. If Cairn Layer supports this, it must be clearly documented as using the user’s copy only. Pure reimplementation remains the safer default for anything the project itself distributes.

## Licensing

The project intends to use a GPL-compatible license so it can interoperate with Darling-style code. Exact license to be set by the maintainer.

Questions about specific contributions should be raised before the work is submitted.
