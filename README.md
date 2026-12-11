# realpolitik

An LLM-driven harness for map-based geopolitical scenarios, in the spirit of Pax Historia: players pick an actor, write orders in plain language, and a model adjudicates the turn. Scenarios are data packages that players author themselves.

The difference from other LLM sandboxes is that the player cannot talk the game into anything. **The model proposes, tools compute, the kernel commits.**

- A language model drives every turn, but it can only change the world through typed tools that a small trusted kernel validates.
- An isolated auditor judges each action from a normalized claim. It never sees the player's wording and never converses with the player.
- Dice, costs, magnitudes and geometry come from deterministic scripts, never from a model.
- A cheap, fast "System One" model handles everything code can check. A full model handles consequential judgments.
- Every turn is journaled and can be replayed without calling a model.

## Status

Design phase. There is no code yet. This repository previously held an earlier GeoSim MVP plan, now archived under [docs/legacy](docs/legacy/).

## Read this first

| Document | What it is |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | The full design: principles, turn loop, model tiering, tool layer, audit pipeline, scenario packages, testing, phases. |
| [docs/OPEN-QUESTIONS.md](docs/OPEN-QUESTIONS.md) | Decisions the owner has not made yet. Do not build past them. |
| [docs/decisions/](docs/decisions/) | Decision records. One file per accepted decision. |
| [CLAUDE.md](CLAUDE.md) | Working rules for AI agents and humans collaborating here. |

## Planned build order

1. **Kernel and journal.** State store, event log, keyed randomness, effect templates, validation gates. No model involved.
2. **Audited turn, text only.** Intake, precheck, readback, auditor, resolve, writer, for one human actor in one small scenario.
3. **Living world.** AI actors, contests, background tick, world step, fog, memory.
4. **Map and diplomacy.**
5. **Scenario packages and authoring.**
6. **Multiplayer.**

Phase 2 is the test of the whole idea. If the auditor cannot hold its verdicts under the red-team suite there, the design changes before anything else is built on it. Details and exit gates are in the architecture document.

## Contributing

This project is built by its owner, a collaborator, and their AI agents. See [CLAUDE.md](CLAUDE.md) for branch, review and decision rules. All changes go through pull requests.
