# Working agreements

These are agreements, not laws: we review them in every retro and change them when they stop working. Architecture decisions are different: they are recorded as ADRs in each project's `docs/adr/` folder, using the template there, and are never edited, only replaced by a new one.

## How we decide

We decide by **consent, not consensus**: a proposal goes ahead unless someone has a strong, reasoned objection. Not everyone has to love it; nobody has to be unable to live with it. If we get stuck, the lead breaks the tie.

How a decision is made depends on how hard it is to undo:

| Tier | Example | How |
| --- | --- | --- |
| Local | A function name, a library inside one feature | The pair decides it in the pull request |
| Affects others | A shared convention, a new dependency | Post it in `#decisions` on Discord; it goes ahead after 48 hours without a strong objection |
| Hard to undo | The stack, the data model, the license | Discuss it in a meeting and record it as an ADR in the project's `docs/adr/` |

When in doubt, treat a decision as the next tier up.

## How we work together

- **Pairs and vertical slices.** We work in pairs, and each pair builds a feature end to end. Pairs rotate every sprint, and reviews come from another pair.
- **Sprints of two weeks**, anchored to a shared weekend session on Discord voice. A sprint closes with a demo and a retro.
- **Fixed time, variable scope.** If a feature doesn't fit in the sprint, we cut scope, not the sprint.

## How code reaches `main`

See [CONTRIBUTING.md](CONTRIBUTING.md): short-lived branches, Conventional Commits, one approval from outside the pair, and merge commits only.
