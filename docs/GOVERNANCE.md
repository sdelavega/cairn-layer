# Governance

## Now: one maintainer

Until Phase 1 of the [plan](PLAN.md) has been delivered, the project's founder is the sole maintainer and gatekeeper. The maintainer decides what is merged, rules on the open decisions in the plan, and is responsible for enforcing [LEGAL.md](LEGAL.md).

This is a bootstrap arrangement, not the intended end state. A project with nothing running cannot sustain more structure, and a clean-room project needs one accountable person watching provenance from the first commit.

## After Phase 1

The maintainer does not intend to hold this role long-term. Once Phase 1 exits:

- Decision-making moves to a small group of maintainers drawn from regular contributors. The exact form is decided then, with the people who are actually present.
- The project applies to a software freedom organization for a legal home: access to counsel, a holder for the name, and a way to accept donations.
- The design rules in the plan stay fixed across the handover. Changing them is a decision for the new maintainers as a group, not for any individual.

## Contributions and copyright

- Contributors keep their copyright and certify each commit under the Developer Certificate of Origin. There is no contributor license agreement.
- The consequence is that license terms cannot later change without every contributor's consent. So any question that might require adding a permission to the license is settled first: **no outside code is merged until the question of linking LGPL frameworks against an APSL-licensed runtime (LEGAL.md) has a legal answer.** Documentation, census data, and tests as source are not affected.

## Before any public announcement

- Adopt a standard code of conduct, with a working contact address.
- Search for name and trademark conflicts on "Cairn Layer".
- Enable private vulnerability reporting on the repository.
