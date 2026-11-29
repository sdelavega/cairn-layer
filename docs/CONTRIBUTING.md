# Contributing to Cairn Layer

Read [PLAN.md](PLAN.md) and [LEGAL.md](LEGAL.md) first. The legal rules are not optional, and some of them restrict who may work on what.

## Where the project is

Phase 0. There is no code, no build system, and no test harness yet. Contributions are licensed LGPL-3.0-or-later. Outside code is not merged yet, for the reason given in [GOVERNANCE.md](GOVERNANCE.md).

## What is useful right now

- **App census entries.** Pick a Mac-only app distributed outside the App Store and record which frameworks and symbols it imports and what UI stack it uses. Do not attach the app binary.
- **Prior-art survey.** What existing projects (see PLAN.md) learned about in-process translation, and which of their code is reusable under which license.
- **Loader spike.** Get a C "hello world" Mach-O running on Linux with no kernel component.
- **Mach translation design.** A written proposal for mapping Mach ports and messages onto host IPC, including how port rights move between processes.
- **Conformance tests.** Small programs that exercise public API and assert on observable behavior, verified on real macOS 26.
- **Review of these documents**, especially by people with legal, Swift runtime, GNUstep, Darling, or Wine experience.

Framework implementations, stubs, and host-integration code are not useful yet. There is nowhere to put them and no way to test them.

## Process

1. Open an issue before starting anything larger than a typo fix.
2. Keep each pull request to one topic.
3. Sign off every commit (`git commit -s`), certifying the [Developer Certificate of Origin](https://developercertificate.org/).
4. Fill in the pull request template, including the clean-room attestation and AI disclosure.

## Rules that will apply to code

- Behavior claims need a conformance test that passes on real macOS 26. "The documentation says" is a starting point, not evidence.
- Match the macOS 26 reference, including its quirks. No speculative improvements.
- A shim reports the truth or returns a documented error. It never invents a plausible answer. The single exception is per-prefix machine identity, defined in PLAN.md.
- Darwin-side code never calls host libraries directly. Crossings go through the host boundary only.
- The design rules in PLAN.md section 1 are not up for debate.

Questions? Open an issue.
