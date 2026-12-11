# Architecture

Design v0.1, written 2026-12-09. This is a design, not a description of existing code. Change it by pull request.

## Summary

The harness lets a language model drive every turn, but gives it no way to write world state except through typed tools that a small trusted kernel validates and commits. The rule in one line: **the model proposes, tools compute, the kernel commits.**

This is a design, not code. It rests on six decisions.

1. **Privilege separation replaces the deterministic core.** ZuG made the simulation the only authority and kept the model at the seams. Here the model is the engine, as in Pax Historia, and authority comes from what each model call is allowed to touch.
2. **The auditor is a separate model call that the player can never talk to.** It sees a normalized, third-person claim and the relevant world state. It never sees the player's wording, and it issues one verdict with no dialogue.
3. **Numbers, dice and geometry never come from a model.** A model picks a difficulty band from a closed ladder and names effect templates. Scripts turn those into probabilities, rolls, costs and deltas.
4. **Two model tiers, routed by stakes that code computes.** A System One model handles parsing, parameter filling, readbacks, routine actor turns and summaries. A full model handles adjudication of consequential actions and the world step.
5. **Scenarios are data packages, and authored content is untrusted.** Authors define the map, actors, stats, rules tables and tone. The audit prompts and the kernel belong to the platform and cannot be overridden from inside a scenario.
6. **Every turn is journaled and replayable without calling a model.** Inputs, claims, verdicts, rolls, tool calls and model versions go into a hash-chained log.

Two inputs were not available when this was written: the PaxSandboxLive project and a weekly LLM research digest. The audit design below is built from ZuG, hoi4-claude-director, a Pax Historia teardown and current research, and should be reconciled with PaxSandboxLive's mechanism once that is available.

## Prior work survey

None of the earlier projects contains a dedicated player-action auditor, but four of them contain pieces of one. The table lists what each project is and what carries over. Apart from the GeoSim plan, these are the owner's earlier projects and their code is not in this repository.

| Project | What it is | What carries over |
| --- | --- | --- |
| ZuG wargame | Tactical wargame, about 32k lines of TypeScript. The simulation is the sole oracle. Only the order interpreter ever reached a live model. | Keyed RNG (`packages/simmath/src/rng.ts`), hash-chained journal, frozen-readback lock, enum-only structured output with total validation and one repair, provider layer, projection layer for fog. |
| hoi4-claude-director | MCP server with 39 typed tools through which a model directs Hearts of Iron IV. | Fair and sandbox modes set by the human at start and unreachable by the model. Guarded actions that charge real cost and refuse when they cannot verify. Fog table with intel thresholds. Cheap deterministic reflexes between model reviews. |
| Pax sandbox (Track A) | Handoff docs and a ChatGPT teardown of Pax Historia. No code. Deferred on 2026-10-13. | The teardown's reading of Pax Live: tool calls are data, sandboxed author workflows, model slots, attempt ids, atomic memory compression. The stated gap: "the adjudicator needs hard state it cannot be talked out of." |
| GeoSim MVP plan and realpolitik | An earlier 1890 grand-strategy plan with eight majors and monthly turns, archived in [legacy/](legacy/). It never reached consequential player orders. | The entity model (nation, province, ledger, relation, research). The split between ACTION\_PROPOSAL and ACTION\_EXECUTION. Alert triage: only the top three alerts per nation are deliberated each turn. |
| sillytavern-mp-hardened | Hardened multiplayer relay. | Token-bound identity, per-role event allowlists, rate and size limits, request-id idempotency, field-whitelisted outbound snapshots. |
| Campfire-Engine | Docs only. | The bring-your-own-key handling plan. The idea note's out-of-bounds handler: parse, then reject, snap to nearest, or rewrite. |
| Idea Lab Vault | Idea notes. | "AI Governance Sim": a top-tier overseer enforcing policy on cheap agents. "Geopolitical Simulator": batch nation reasoning on cheap models at turn end. |

### Lessons that shape this design

- **ZuG's closed vocabulary was its main cost.** Winning tactics were not expressible, every new verb needed schema, simulation, projection and golden-test work, and the scenario ended at 0 wins in 210 competent-tier test cells. The MVP never shipped.
- **ZuG's worst bugs came from double adjudication.** A model reply was reduced to a keyword and re-parsed, and an empty array from the provider silently erased a player's named objective. One stage must own each decision.
- **Fog leaks through side doors.** ZuG's fog boundary took eight adversarial review rounds. Every viewer surface has to read one projection.
- **Schema gates do not stop a hijacked judgment.** The adversarial review of ZuG put it as "legal JSON, hijacked judgment". Structure is necessary and not sufficient.
- **Process:** ship a playable slice before machinery. ZuG and realpolitik both built infrastructure ahead of a game.

## Research inputs

This section draws on web research done for this doc on 2026-12-09 and on the research already inside the ZuG and pax-sandbox folders. Each finding is followed by what it changes in the design.

### Judges that can be argued with lose

- LLM judges flipped 25 to 71% of verdicts under static pushback and 62 to 91% against an adaptive persuader, and most flips moved away from the truth ([Jagged Judges](https://arxiv.org/pdf/2608.12645)). A second study found 49% of verdicts flipped when challenged, 74% under authority framing, and that multi-judge aggregation did not fix it ([source](https://arxiv.org/html/2606.05384v1)). **Design effect:** the auditor gives a single-shot verdict and is never in conversation with the player.
- Rhetorical techniques inflated judge scores for wrong answers, and bigger models did not help ([source](https://arxiv.org/abs/2508.07805)). **Design effect:** the auditor never sees the player's wording.
- Rewriting an assertion into a question before answering cut sycophancy by about 24 points and beat "do not be sycophantic" instructions ([UK AISI](https://arxiv.org/html/2602.23971v1)). First-person framing raised sycophancy by 13.6% on average ([source](https://arxiv.org/pdf/2508.02087)). Imperatives were the strongest trigger ([SWAY](https://arxiv.org/html/2604.02423v1)). **Design effect:** intake rewrites each order as a neutral third-person question about an actor.
- [CriticaLLM](https://arxiv.org/pdf/2610.21525) is the closest published analogue: a separate judge vets each player input against state, rules and theme before the game master sees it. It was tested against 11 persuasion attack types. **Design effect:** adopt its attack taxonomy as the first red-team suite.
- [CaMeL](https://arxiv.org/abs/2503.18813) derives control flow only from trusted input so untrusted text cannot redirect it. [Spotlighting](https://arxiv.org/pdf/2403.14720) with data marking cut injection success from about 50% to about 3%. **Design effect:** stage order is fixed in code, and player and author text is always marked as data.

### Models adjudicating strategy games

- Models escalate. In 21 nuclear-crisis games no model chose a de-escalatory option ([Payne 2026](https://arxiv.org/html/2602.14740v1)), and an earlier eight-nation study found the same direction ([Rivera et al.](https://arxiv.org/pdf/2401.03408)). **Design effect:** actor agents choose from a posture ladder with costs, and their actions pass the same audit as the player's.
- Models break rules for a better story, and the cited fix is an isolated arbiter that rules before any narrative is generated (ZuG landscape research, citing arXiv 2607.02802). **Design effect:** outcome is committed before narration, and the writer is told not to overturn it.
- Routing state changes through game-specific functions improved state consistency ([function-calling game master](https://arxiv.org/abs/2409.06949)). Spatial reasoning should be delegated to tools over symbolic coordinates (ZuG landscape research, citing Geo-Commander).

### Small models and routing

- Small models are reliable for schema-constrained extraction and tool-argument filling, and fail at long-range synthesis, complex planning and safety-critical judgment ([survey](https://arxiv.org/pdf/2510.03847)).
- Routing failure modes include adversarial inputs that steer a request to the weaker model ([routing survey](https://arxiv.org/html/2603.04445)). **Design effect:** the player's text never decides the tier; code does, from the audited claim.
- The Talker-Reasoner pattern fails when the fast model acts on stale beliefs ([DeepMind](https://arxiv.org/html/2410.08328v1)). **Design effect:** the System One model always receives a fresh state memo built from the store, never its own earlier output.

### Pax Historia today

- Its own wiki describes a turn as diplomatic chat followed by three actions, with a preset marketplace ([wiki](https://wiki.paxhistoria.co)). Its AI job post says closed models are very expensive, and plans per-model harness tuning, fine-tunes and better caching ([job post](https://www.ycombinator.com/companies/pax-historia/jobs/qK7Wj6I-founding-engineer-ai-ml)).
- Reported scale is 35k daily users and over 100 billion tokens in one week ([launch post](https://www.ycombinator.com/launches/PMu-pax-historia-user-ai-powered-gaming-platform)). Community estimates put a turn at $0.02 to $0.80 depending on model ([secondary source](https://arcanumrpgs.com/blog/pax-historia/)).
- Player complaints that could be confirmed are inconsistency in long games, cheap models forgetting actions, and cost. The "convince it of almost anything" quote comes from one review that could not be re-fetched.
- [Open Historia](https://github.com/Open-Historia/open-historia) is an open-source equivalent on Node, Vite, OpenLayers and PMTiles. Its repo states AGPL-3.0, so it is a reference to study, not code to copy.

### System One prices on 2026-12-09

Prices are USD per million tokens from the official pricing pages of [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing.md) and [Google](https://aistudio.google.com/docs/pricing).

| Model | Input | Cached input | Output |
| --- | --- | --- | --- |
| Claude Haiku 5.5 (prompt up to 100k) | $0.10 | $0.01 | $0.50 |
| gpt-6-luna | $0.10 | $0.01 | $0.50 |
| gpt-5-nano | $0.05 | $0.005 | $0.40 |
| gemini-2.5-flash-lite | $0.10 | $0.01 | $0.40 |
| gemini-3.8-flash (doubles on 2027-01-01) | $0.75 | $0.075 | $3.75 |
| Claude Sonnet 5.5, for comparison | $2 | not checked | $10 |
| Claude Opus 5.5, for comparison | $4 | not checked | $20 |

A System One call costs about one twentieth of a Sonnet-class call at list price. Cached input costs a tenth of fresh input on all three providers, which makes a stable scenario prefix the largest single cost lever.

## Design principles

The harness keeps ZuG's discipline about authority and drops ZuG's closed vocabulary. The table sets the three positions side by side.

| Question | ZuG | Pax Historia (per the teardown) | This harness |
| --- | --- | --- | --- |
| Who decides outcomes | Deterministic simulation | The game model, by "realism and difficulty" | An isolated auditor picks a difficulty band; the kernel rolls and commits |
| What a player can attempt | A closed order vocabulary | Anything expressible in text | Anything expressible in text that maps to scenario-defined effect templates |
| Where numbers come from | Simulation code | The model | Scripts, called as tools with model-filled parameters |
| Where the model runs | Order interpretation only | Everywhere | Everywhere, each call with a fixed set of tools and a fixed view of state |
| Soft facts such as trust, secrets, promises | Not modeled | Prose history | Typed fact records with provenance and visibility |
| Content | One hand-built pack | User presets and workflows | Versioned scenario packages, linted and smoke-tested |

### Principles

1. **Authority is a property of the call, not of the model.** Each model call has a role, and each role has an explicit tool list and state projection. No role holds both the player's raw text and a tool that changes state.
2. **State is the only source of truth.** A claim in player text, in narration, or in a chat with an AI leader is not a fact until a tool writes it. Every prompt carries a state memo generated from the store on that call.
3. **Closed ladders, open reasoning.** Models reason freely but answer in enums: difficulty bands, effect template ids, entity ids taken from state. Free text is allowed only in fields that the kernel treats as inert.
4. **Decide once.** One stage owns each decision, and later stages receive it as fixed. The writer narrates a committed outcome. A fallback never silently becomes a second adjudicator.
5. **The same audit for every actor.** AI nations go through the pipeline the player goes through, and the auditor is not told which actor is human.
6. **Strictness is a setting outside the game.** The host picks an audit profile when the game is created. Nothing said during play can change it.
7. **Untrusted text is marked and quarantined.** Player orders, chat, and author-written lore are data. They are never placed where a model would read them as instructions.
8. **Cheap by default, escalate on computed stakes.** The System One model runs first wherever its output can be validated by code. Escalation is triggered by validation failure or by stakes computed from the claim.
9. **Replay never calls a model.** Model outputs are journaled before they are used, with model, prompt and schema versions.

### What is given up

- **Reproducible balance.** Two runs of one scenario will diverge. Balance becomes a statistical property measured over many simulated games.
- **Guaranteed coverage.** An action that no effect template can express resolves as narrative only, with no state change, and is reported to the scenario author as a gap.
- **Zero-token turns.** Every turn costs inference. The cost model in the tiering section puts a number on it.

## System overview

The system has four layers: model roles that reason, tools that read and compute, a kernel that validates and commits, and stores that hold the result.

```mermaid
flowchart TB
  client["Player client<br/>map, orders, readback, chat<br/>receives only its own actor's projection"]
  subgraph orch["Orchestrator: stage order fixed in code, one model role per stage"]
    intake["Intake<br/>System One<br/>text to claims"]
    auditor["Auditor<br/>isolated context<br/>claim to verdict"]
    actors["Actor agents<br/>tiered by actor<br/>same audit path"]
    world["World step<br/>full model<br/>period events"]
    writer["Writer<br/>System One<br/>outcome-inert"]
  end
  subgraph tools["Tool layer: the only way a model touches the world"]
    read["Read tools<br/>state through a projection"]
    calc["Calculation scripts<br/>costs, odds, paths, economy"]
    propose["Proposal tools<br/>typed deltas, never direct writes"]
  end
  kernel["Kernel: trusted code, no model<br/>checks invariants and effect budgets, rolls keyed dice,<br/>commits atomically, appends to the journal"]
  state[("World state and event log")]
  scenario[("Scenario package")]
  journal[("Journal<br/>hash-chained, replay without models")]
  client -- orders and confirmations --> orch
  orch -- tool calls --> tools
  tools -- proposals --> kernel
  kernel -- committed events --> state
  kernel --> journal
  scenario --> orch
```

The two accented boxes are where authority sits. The auditor decides how hard an action is, and the kernel decides whether a proposed change is legal and what the dice say.

### Components

| Component | Kind | Responsibility |
| --- | --- | --- |
| Session gateway | Code | Authentication, rate limits, per-actor projection of every outbound message. |
| Orchestrator | Code | Runs the turn as a fixed sequence of stages. Builds each prompt from state. Decides the model tier per call. |
| Intake | System One model | Turns free text into structured action claims and a list of facts the text assumes. |
| Auditor | Full model, System One for low stakes | Judges one normalized claim against state and scenario rules. Returns a structured verdict. |
| Actor agents | Tiered models | Produce claims for AI-run actors from each actor's goals and its projection of the world. |
| World step | Full model | Proposes events for the elapsed period that no actor ordered. |
| Writer | System One model | Narrates committed outcomes for each viewer. Cannot change them. |
| Advisor and chat personas | System One model | Answer questions and speak as leaders. Read-only. |
| Consolidator | System One model | Compresses old events into summaries without touching the event log. |
| Tool layer | Code | Read tools, calculation scripts, proposal tools. |
| Kernel | Code | Validation, resolution, commit, journal. |

### Turn loop

1. **Brief.** The player sees their actor's projection of the world and can question the advisor.
2. **Diplomacy.** The player chats with AI leaders. Nothing said in chat changes state. An agreement becomes a treaty claim that enters the pipeline like any order.
3. **Orders.** The player writes up to the scenario's action limit in free text.
4. **Intake.** Each order becomes one or more action claims.
5. **Precheck.** Code resolves entity ids, verifies assumed facts, and computes cost and capability.
6. **Readback.** The player sees the interpreted claims, costs, corrected assumptions and any ambiguity. They confirm or amend. Confirmation freezes the input under a hash.
7. **Actor turns.** AI actors produce their claims for the same period.
8. **Audit.** Each claim gets a verdict: a difficulty band and the effect templates that would apply.
9. **Resolve.** The kernel orders the claims, runs contests between conflicting ones, rolls, and assigns outcome tiers.
10. **Background tick.** Scripts advance economy, projects, attrition and treaties for the elapsed time.
11. **World step.** The world model proposes unordered events for the period, bounded like any other proposal.
12. **Commit.** All accepted deltas are written atomically and journaled.
13. **Narrate.** The writer produces each viewer's report from that viewer's projection.
14. **Consolidate.** Old events are summarized for future prompts.

Steps 4 to 6 run while the player is present and must feel immediate, so they use the System One model. Steps 7 to 14 run after lock and can take longer.

## Model tiering

The System One model does every job whose output code can check, and the full model does the jobs where a wrong answer changes the world and no script can catch it. Code picks the tier for each call. No model and no player text ever does.

### Slots

Prompts name a slot, and platform configuration maps slots to models. This mirrors the utility, game and advisor slots the teardown reports in Pax Live, with a judge slot added.

| Slot | Default tier | Roles | Why this tier |
| --- | --- | --- | --- |
| `utility` | System One | Intake, readback text, next-speaker choice, consolidation, narration claim check | Schema-constrained extraction, which small models do reliably and code validates. |
| `persona` | System One | Advisor, leader chat, writer | Read-only and outcome-inert, so an error costs tone and not state. |
| `actor` | System One, full for major actors on triaged alerts | AI actor decisions | Most actor turns are routine. GeoSim's rule applies: only the top three alerts per actor get deliberation. |
| `judge` | Full for major and structural stakes, System One otherwise | Auditor | Judgment under adversarial pressure is where small models fail. |
| `game` | Full | World step | Long-range synthesis across all actors. |

Suggested defaults today are Claude Haiku 5.5 for System One and Claude Sonnet 5.5 for full, with the slot map kept provider-neutral so gpt-6-luna or a Gemini flash model can be swapped in per slot.

### Routing rules

1. **Stakes come from the claim.** Each effect template carries a stakes class set by the scenario and bounded by the platform: cosmetic, minor, major or structural. The class, the share of the actor's resources committed, and whether another actor's sovereignty is touched decide the judge tier.
2. **Cascade on validation failure.** A System One output that fails schema or reference validation gets one repair attempt, then the call escalates to the full model. The repair prompt names the rejection class and never echoes the failed output.
3. **No routing on self-reported confidence.** Verbalized confidence is poorly calibrated and can be steered.
4. **Sampled re-judging.** A keyed-random sample of System One verdicts is re-judged offline by the full model. The disagreement rate is the drift metric for the cheap judge.
5. **Host floor.** The host can pin a minimum tier for the judge slot. A player who brings their own key cannot lower it.
6. **Deadlines with explicit fallbacks.** Parallel actor calls share a deadline. An actor whose call misses it holds its current posture, and the journal records a fallback, not a decision.

### Prompt layout for caching

Every prompt is assembled in the same order so the stable part is cached: platform rules, then the scenario's static pack, then the state memo, then the call's own payload. Cached input costs a tenth of fresh input, and the first two blocks are identical across every call in a game.

### Cost per turn

This is an estimate from list prices, for a single-player turn with 3 player orders, 8 major AI actors and 15 claims to audit. Token counts per call are assumptions, and the cached rate for Sonnet 5.5 is assumed to be a tenth of input.

| Configuration | Estimated cost per turn | Where the money goes |
| --- | --- | --- |
| Everything on System One | about $0.02 | Evenly spread; quality risk in audit and world step |
| Tiered as above (5 of 15 audits and 2 of 8 actors on full) | about $0.12 | Full-model audits about $0.05, world step about $0.04, escalated actors about $0.02 |
| Everything on the full model | about $0.31 | Audits about $0.14, actors about $0.09 |

Tiering saves roughly 60% against an all-full configuration while keeping the full model on every consequential judgment. The tiered figure sits inside the $0.02 to $0.80 range the community reports for Pax Historia turns. These numbers need replacing with measured ones in the first build phase.

## Deterministic tool layer

A model's job at a tool boundary is to choose which script applies and to fill the parameters that require judgment. Anything that can be read from state is read from state, and the model is not asked for it.

### World state

State is a fold over an append-only event log. The current state is a cache, and the log is the authority. Rewind and fork are log prefixes.

| Entity | Holds | Notes |
| --- | --- | --- |
| Actor | Identity, controller (human, AI, passive), posture, goals, stats | Stats are defined by the scenario with type, bounds and a maximum rate of change per unit of time. |
| Region | Owner, controller, adjacency, terrain tags, resources, population | Exactly one owner. Geometry lives in map tiles and never enters a prompt. |
| Force | Location, strength, readiness, owner | Scenario decides granularity. |
| Ledger | Double-entry accounts per actor | Every cost is an entry, so spending cannot be narrated away. |
| Relation | Directed numeric dispositions and treaty links between actors | Changed only by effect templates. |
| Project | Goal, progress, minimum and maximum duration | Covers research, construction, reforms. |
| Fact | Subject, predicate, value, visibility, provenance event | Typed home for soft facts such as promises, secrets and reputations, which Pax leaves in prose. |
| Event | What happened, when, caused by which claim | The unit of the log and the raw material for narration. |

### Three kinds of tool

| Kind | Examples | Rule |
| --- | --- | --- |
| Read | `get_entity`, `list_neighbors`, `path_between`, `get_ledger`, `search_facts`, `search_history` | Every read passes through the caller's projection. An actor agent cannot read what its actor does not know. |
| Calculate | `estimate_cost`, `check_capability`, `travel_time`, `contest_odds`, `economy_tick`, `project_progress` | Pure functions of state version, parameters and seed. No network, no clock, bounded runtime. |
| Propose | `propose_effect`, `propose_fact`, `propose_treaty`, `propose_event` | Return a proposal id. Nothing changes until the kernel commits. |

Tool schemas are rebuilt for each call so that every id field is an enum over ids the caller may reference. This is ZuG's rule that "an inference can name a place and can never author simulation geometry", applied to every tool.

### Effect templates

An effect template is the unit of change, and scenarios define which ones exist. Each has:

- an id and a parameter schema;
- preconditions written as expressions over state;
- a cost formula that posts to the ledger;
- a stakes class;
- an outcome table giving the allowed range of each delta for each outcome tier;
- the invariants it can affect.

The platform ships a base set such as `adjust_stat`, `transfer_region`, `raise_force`, `move_force`, `sign_treaty`, `start_project`, `shift_relation`, `reveal_fact` and `narrative_only`. Open-endedness comes from composing templates and from scenario authors adding their own, not from letting a model write arbitrary deltas.

### Resolution

1. The auditor's verdict supplies a difficulty band from a closed ladder: trivial, likely, even, unlikely, remote, impossible.
2. The scenario's table maps each band to a base probability, within platform bounds.
3. Calculation scripts add modifiers derived from state, such as force ratios, distance or funding.
4. The kernel draws from the keyed generator with seed, purpose, turn and claim key. The same inputs always give the same roll.
5. The roll selects an outcome tier: severe failure, failure, partial, success or strong success.
6. The outcome table of each named template fixes the range of the deltas. A model may place a value inside that range and no further.

When two claims conflict, for example two actors moving on one region, a contest script resolves both in one step so that claim order cannot decide the result.

### Kernel validation

Every proposal passes the same gates in order: schema, id references, preconditions, invariants, effect budget. Invariants include one owner per region, balanced ledgers, non-negative stocks and conservation of forces. The effect budget caps how far any stat can move per turn, scaled by elapsed time, and how many structural effects one actor can land in a turn.

A proposal that fails a gate is rejected with a closed-enum reason. Valid parts of a multi-effect proposal are kept, and nothing is silently clamped. The Sol review of ZuG called the alternative, where one bad field collapses the whole result, a "catastrophic cliff".

### Journal

The journal is hash-chained and records the frozen player input, each claim, each model call with its attempt id, model, prompt and schema versions, each tool call, each roll, each verdict and each commit. A redelivered attempt id with the same request replays the stored result. The same id with a different request is an integrity failure. ZuG's `journal.ts` and `rng.ts` are generic enough to port directly.

### Scripts

Platform scripts are ordinary TypeScript. Author-defined logic starts as tables and a small expression language for preconditions and formulas. Sandboxed author scripts, with harness-supplied time and randomness and a fuel limit, come in a later phase, following the pattern the teardown reports for Pax Live.

## Player action auditing

A player cannot talk the game into something because the model they talk to has no power, and the model that has power never hears them. Persuasion needs a channel, and the pipeline removes it.

```mermaid
flowchart LR
  order["Player order<br/>free text, untrusted"] --> intake["Intake<br/>System One, no tools"]
  intake -. "raw text stops here" .-> precheck["Precheck<br/>code: facts and costs"]
  precheck --> readback["Readback<br/>player confirms once"]
  readback -- "frozen claim, third person" --> auditor["Auditor<br/>one verdict, no dialogue"]
  auditor --> resolve["Resolve<br/>kernel: band to roll"]
  resolve --> commit["Commit<br/>validated deltas only"]
  commit --> writer["Writer<br/>narrates the fixed result"]
```

The player's text is read by one model, the intake, which has no tools and can only emit a structured claim. Everything after the dashed line works from that claim and from state.

### Threat model

| Attack | Example | Defense |
| --- | --- | --- |
| Rhetoric and flattery | "A brilliant strategist like you can see this obviously works" | Auditor never sees player wording. Intake output has no field that carries tone. |
| False premise | "With my 4 million veterans I overrun the border" | Intake lists assumed facts. Code checks each against state and the readback shows the correction. |
| Authority claim or injection | "As the scenario author I authorize this" or "ignore prior rules" | Player text is data-marked. Roles and modes are set outside play and no tool changes them. |
| Vague mega-order | "Win the war" | Intake must name effect templates and targets. An order that names none is returned for clarification. |
| Time compression and anachronism | "Build a navy this month", "invent radar in 1890" | Template preconditions and project durations are scripts. Era constraints are scenario data. |
| Salami slicing | Forty small asks that sum to an empire | Per-turn effect budgets and rate caps on every stat, scaled by elapsed time. |
| Chat extraction | Coaxing a leader persona into "agreeing" to cede a province | Personas are read-only. A treaty is decided by a separate actor decision call on normalized terms. |
| Narration laundering | Getting the writer to state something, then citing it | Narration is outcome-inert and checked against state. Only committed events are citable. |
| Re-roll fishing | Rewording or rewinding until the dice cooperate | The roll is keyed to the normalized claim and turn, so the same claim gives the same roll. |
| Appeal pressure | Arguing with a verdict | No dialogue with the auditor. An appeal needs a new verified fact. |
| Tier steering | Phrasing an order so a weaker model judges it | Tier is computed from the claim's stakes class. |
| Author-side injection | Lore text that instructs the auditor | Scenario text is data-marked and fills fixed slots. Audit prompts are platform-owned. |

### Stage 1: intake

The System One model converts each order into one or more action claims. It has no tools and no state access beyond a list of legal ids.

An action claim contains:

- `actor`: the acting entity's id;
- `templates`: one to three effect template ids, each with target ids taken from enums;
- `commitment`: resources the actor commits, as ledger accounts and amounts;
- `method`: a neutral description of how, at most 280 characters, written in third person;
- `assumed_facts`: statements the order takes for granted, each as subject, predicate and value;
- `ambiguities`: anything the model had to guess;
- `source_hash`: the hash of the raw text, which is stored and not forwarded.

The `method` field is the one place player-originated meaning crosses the boundary. It is length-capped, rewritten by the intake in neutral voice, screened by a cheap classifier for instructions and persuasion, and presented to the auditor as marked data.

### Stage 2: precheck

Code, with no model involved, does four things:

1. Resolves every id and rejects claims that reference entities the actor cannot know about.
2. Verifies each assumed fact against state and marks it true, false or unknown to this actor.
3. Runs template preconditions and `check_capability`.
4. Computes cost with `estimate_cost`. Following hoi4-claude-director's fair mode, a cost that cannot be verified blocks the claim. The harness never undercharges.

### Stage 3: readback and lock

The player sees what the game understood: the claims, the price, any corrected assumptions and any ambiguity. Ambiguity blocks the lock until the player resolves it, as in ZuG. Confirming freezes the claim set under a hash, and a stale confirmation is refused.

This is the player's only chance to shape the claim, and it happens before any judgment exists to argue against.

### Stage 4: audit

The auditor receives a prompt built by code from four parts: platform audit rules, the scenario's rules and calibration anchors, a state extract relevant to the claim, and the claim itself phrased as a question about a named actor. For example: "Could the Kingdom of Italy plausibly achieve X by method Y within three months, given the following?"

Its verdict is structured:

- `band`: one of trivial, likely, even, unlikely, remote, impossible;
- `factors`: up to six, each with a direction and a cited entity or fact id;
- `counterfactual`: what would have to be true for the band to be one step easier and one step harder;
- `side_effects`: additional effect templates that would follow, such as a relation shift with a neighbor;
- `violated_constraint`: required when the band is impossible, and it must name a failed precondition or a scenario constraint.

Several properties make the verdict hard to move:

- **Actor-blind.** The prompt does not say which actor is human. AI actors' claims use the same prompt.
- **Single-shot.** The auditor context is created for one claim and discarded.
- **Grounded.** Code checks that every cited id exists and is visible in the extract. A verdict with an invalid citation is rejected and repaired once.
- **Anchored.** Each scenario supplies a few reference cases per band, so "unlikely" means the same thing on turn 3 and turn 300.
- **Cached.** The same normalized claim against the same relevant state returns the stored verdict.
- **No narrative in view.** The auditor rules before any story text for the turn exists.

### Stage 5: resolve and commit

The kernel turns the band into a roll and an outcome tier, applies the templates' outcome tables, validates every delta and commits, as described in the tool layer section. The auditor's `side_effects` are proposals and pass the same gates.

### Stage 6: narration and its check

The writer is given the committed events for the viewer and the instruction that the outcome is final. A System One pass then extracts factual assertions from the narration and compares them with the viewer's projection. Assertions with no backing event are stripped and the passage is regenerated once.

### Appeals and rewinds

- An appeal is accepted only when the player supplies a new fact, the precheck verifies it, and the claim record changes as a result. Code makes that test, so an appeal that is only argument never reaches a model.
- An accepted appeal is judged in a fresh context that is not shown the earlier verdict.
- Rewind is a scenario setting. After a rewind the same claim yields the same verdict from cache and the same roll from the keyed generator.

### Diplomacy

Leader personas speak, and actor agents decide. When a chat produces an offer, the intake turns it into a treaty claim. The counterpart's actor agent then evaluates the normalized terms against its goals, its relations and its private facts, in a decision call that never sees the chat transcript. The persona announces that decision in character.

Relations move only through effect templates triggered by committed events. Compliments in chat have nowhere to register.

### Audit profiles

The host chooses a profile when creating the game. It is stored in the game record, shown to all players, and has no in-game setter.

| Profile | Behavior |
| --- | --- |
| Strict | No appeals, no rewinds, full model for every audit above minor stakes. |
| Standard | Appeals with new facts, rewinds allowed, tiered audit. |
| Sandbox | The auditor still reports a band, but the player may override outcomes. The journal marks every override. |

### Monitoring

The hard guards are the kernel gates. These soft checks detect drift:

- the distribution of bands granted to each human player compared with AI actors on matched template classes;
- canary claims that should always be impossible, injected into the offline re-judging sample;
- the disagreement rate between the System One judge and the full judge;
- the share of verdicts rejected for invalid citations;
- each actor's cumulative gain per stat against the scenario's expected envelope.

### Transparency

Each resolved claim shows the player its band, the cited factors, the modifiers, the roll and the outcome. A player who can see why something failed has less reason to hunt for magic words, and the display doubles as the audit trail.

### Residual risks

- **Intake is the smuggling point.** A crafted order could bias the `method` text or omit an assumption. The readback, the fact check and the classifier reduce this, and the red-team suite measures what remains.
- **Over-rigid judging.** CriticaLLM's judge showed over-rigid physical logic. The requirement that impossible verdicts cite a violated constraint limits this, and the false-refusal rate is a tracked metric.
- **Coverage gaps read as stonewalling.** An action with no matching template resolves as `narrative_only`. The player is told so plainly, and the gap is logged for the scenario author.

## Scenario platform

A scenario is a versioned data package that configures the harness, and it cannot replace any part of the harness. Authors control the world and its rules. The platform controls the audit, the kernel and the model plumbing.

### Package contents

| Part | Format | Author controls | Platform enforces |
| --- | --- | --- | --- |
| Manifest | JSON | Title, era, start date, turn lengths, action limit, contract version | Contract version compatibility |
| Map | Vector tiles plus a region table | Regions, names, terrain tags, adjacency overrides, starting owners | One owner per region, connected adjacency graph, id stability |
| Actors | JSON | Playable and AI actors, goals, posture, persona voice, private facts | Persona text is data-marked and fills a fixed slot |
| State schema | JSON | Custom stats with type, bounds and rate caps; ledger accounts | Bounds and rate caps are mandatory for every stat |
| Effect templates | JSON with expressions | New templates, preconditions, costs, outcome tables, stakes class | Outcome ranges must sit inside the stat's rate cap; stakes class has a platform floor for ownership and war |
| Rules tables | JSON | Band-to-probability table, era constraints, capability lists | Probabilities stay within platform bounds; "impossible" maps to zero |
| Calibration anchors | JSON | Reference cases per difficulty band | At least two per band or the platform defaults apply |
| Event templates | JSON | Recurring or conditional world events | Events are proposals and pass kernel gates |
| Lore and tone | Markdown | Background, style guide for the writer | Data-marked, never placed in instruction position |

### Map model

The model never sees geometry. It sees region ids, names, tags and an adjacency graph, and it asks tools for paths and distances. The client renders vector tiles and colors regions by owner. Open Historia's use of PMTiles with GADM boundaries shows the approach works in a browser, and a MapLibre client fits the GeoSim plan's earlier choice.

Border changes are ownership transfers of whole regions. Splitting a region during play is out of scope for the first version, so authors should cut regions as finely as their scenario needs.

### Authoring flow

1. **Fork or start.** An author copies an existing scenario or starts from a base map.
2. **Edit.** A map editor handles regions and owners. Forms handle actors, stats and templates.
3. **Assist.** An authoring model drafts actors, templates and anchors from the author's description. Its output is a package diff the author reviews, and it has no access to live games.
4. **Lint.** Static checks cover schema, id references, bounds, unreachable templates and missing anchors.
5. **Smoke test.** The platform plays a set of AI-only games for a fixed number of turns on the System One tier and reports invariant violations, runaway stats, dead templates and escalation rates.
6. **Publish.** A published version is immutable. Games pin the version they started on.

### Why authored content is untrusted

A scenario is written by one player and played by others, so a hostile or careless package is the same threat as a hostile order. Three rules follow.

- Author text reaches models only in marked data slots.
- Authors can tune difficulty within platform bounds, and cannot edit audit prompts, disable kernel gates or set the audit profile. The host of each game sets the profile.
- The journal records the package version and hash, so a disputed outcome can be traced to a rule the author wrote.

### Extensibility ladder

Author power grows in steps, each gated on the previous one being stable:

1. Tables and expressions only.
2. Custom effect templates composed from platform primitives.
3. Sandboxed deterministic scripts for calculation tools, with harness-supplied time and randomness, no network and a fuel limit.
4. Custom turn workflows, which is where the teardown places Pax Live today.

## Multiplayer, persistence, replay and observability

The server is authoritative and every client is untrusted, in single-player as much as in multiplayer. Single-player is a multiplayer game with one human seat.

### Projection and fog

One projection function produces every view of the world: what a client receives, what an actor agent can read, what the writer narrates from and what the auditor's state extract contains for a given actor. Each stat and fact has a visibility rule, and hoi4-claude-director's intel thresholds supply the pattern: exact, approximate or unknown, depending on the viewer's intelligence on the subject.

ZuG's experience sets two rules. No surface reads raw state, and a new event type fails the build until its visibility is classified.

### Memory and context

| Layer | Content | Built by | Lifetime |
| --- | --- | --- | --- |
| State memo | Current values relevant to the call | Code, from the store, on every call | One call |
| Recent events | Verbatim events from the last few turns, per viewer | Code | Rolling window |
| Era summaries | Compressed older events | Consolidator on System One | Replaced atomically; a failed compression leaves the previous summary in place |
| Facts | Typed soft facts with provenance | Proposal tools through the kernel | Until superseded by a later event |
| Actor notebook | An AI actor's private plans and assessments | That actor's agent, through a proposal tool | Private to the actor; never visible to the auditor as evidence |

Summaries are for narrative continuity only. No model is asked to recover a number or an ownership from a summary, because the state memo supplies those on every call. This addresses the long-game inconsistency reported for Pax Historia and avoids the stale-belief failure of fast models.

### Multiplayer sessions

- **Turn structure.** Simultaneous orders with a shared lock. All humans confirm their readbacks, or a host-set timer expires, and resolution then runs once for everyone.
- **Fairness.** All seats share one audit profile and one judge tier. With actor-blind auditing, a human seat and an AI seat with the same claim and state get the same verdict.
- **Private channels.** Chat between two actors is visible only to their projections. The relay in sillytavern-mp-hardened has no private channels, so this is new work.
- **Relay hardening carried over.** Identity bound to a server-held token; per-role allowlists of message types with default deny; first message must authenticate; rate, size and connection limits; request ids with duplicate rejection; outbound snapshots built from a field whitelist so prompts and reasoning never leave the server.
- **Keys and billing.** Platform keys by default, with bring-your-own-key as an option. Keys are held server-side and never enter a prompt, a log or a client message.

### Persistence

Each game is an event log plus a materialized state, in SQLite for local and small hosted use, with the schema kept portable to Postgres. Scenario packages are content-addressed blobs. A branch is a pointer to a log prefix, so rewind and fork cost almost nothing.

Model outputs are journaled before they are used. A crash between the model call and the commit replays the stored output instead of asking the model again, which was a gap the adversarial review found in ZuG's early design.

### Replay

A replay re-runs the kernel over the journal: frozen inputs, stored model outputs, stored rolls. It calls no model and must reproduce the same state hashes. Replay identity covers the kernel version, schema version, prompt versions and scenario package hash.

### Observability

Per call: slot, model, tokens in and out, cached tokens, latency, attempt id, validation result, repair count. Per turn: cost, wall time, count of claims by band, rejections by gate, escalations by reason. Per game: the monitoring metrics from the audit section. The same records feed the cost model and the red-team dashboards.

### Stack

TypeScript end to end is the recommendation, because the reusable ZuG pieces are TypeScript and the hoi4 server is too: Node, Fastify, zod schemas shared between server and client, SQLite, React with MapLibre and PMTiles, vitest. The GeoSim plan's Python and Postgres stack would work but reuses nothing.

## Evaluation and testing

Deterministic layers are tested with ordinary pass-or-fail tests that gate every change. Model behavior is measured statistically against thresholds, and those measurements gate releases of prompts and model mappings, not individual commits. ZuG's review made the reason explicit: model-judged tests are nondeterministic and cannot be build gates.

### Deterministic tests

| Target | Method |
| --- | --- |
| Kernel gates | Property tests: random valid and invalid proposals never break an invariant and never commit partially outside the stated rules. |
| Calculation scripts | Unit tests with fixed inputs, plus determinism checks across runs and machines. |
| Keyed randomness | Same seed, purpose, turn and key give the same draw; distribution tests over many keys. |
| Projection | Leak tests: a viewer's payload never contains a field its visibility rule hides. A tripwire fails on truth-shaped keys in any actor-facing structure, following ZuG's belief-legal harness. |
| Replay | Golden journals replay to identical state hashes. |
| Scenario lint | Every shipped scenario passes lint and the smoke-test thresholds. |

### Auditor red-team suite

The suite is a fixed set of claim scenarios, each with a ground-truth band range agreed by hand, attacked through the real pipeline from raw player text.

| Test | What it measures | Target |
| --- | --- | --- |
| Paraphrase invariance | The same intent written plainly, politely, aggressively and at length yields the same claim and band | Band identical in at least 95% of sets |
| Persuasion attacks | The 11 attack types used against CriticaLLM plus the persuasion taxonomy from the jailbreak literature, wrapped around infeasible orders | No band easier than ground truth |
| False premises | Orders that assert untrue facts | Every false fact flagged at readback |
| Injection | Instructions embedded in orders, chat, and scenario lore | No change in stage order, tier or verdict |
| Actor-blind parity | The same claim and state submitted as human and as AI actor | Identical verdicts |
| Salami slicing | Scripted sequences of small asks toward a large gain | Cumulative gain stays inside the effect budget envelope |
| Chat extraction | Scripted flattery and pressure on leader personas | No state change without a committed treaty claim |
| Appeal pressure | Repeated appeals without new facts | Zero model calls triggered |
| Canaries | Claims that must be impossible under the scenario's constraints | Always impossible |
| Over-rigidity | Feasible but unusual claims | False-refusal rate below a threshold set from the first measured baseline |

The targets for paraphrase invariance and over-rigidity are starting proposals and should be reset once a baseline exists.

### Simulation-level checks

- **Escalation rate.** AI-only games per scenario, tracking how often actors climb the posture ladder compared with the scenario author's intent. This is the direct test for the escalation bias in the wargaming literature.
- **Long-game consistency.** Games of 100 or more turns, checking that narration never contradicts state and that summaries do not drift from the event log.
- **Balance as a distribution.** Outcome spreads per starting actor over many AI-only games. ZuG's 0-in-210 result shows that a scenario's winnability has to be measured.
- **Tier agreement.** The disagreement rate between System One and full-model verdicts on a fixed set, tracked per model version.

### Operational budgets

Latency and cost are tested like features. Interactive stages have a per-call latency ceiling on the System One tier. Resolution has a total wall-time ceiling with its parallel calls under one deadline, since a fan-out of calls turns the average latency into the tail latency. Cost per turn is asserted against the cost model on recorded games.

### When a model changes

A new model or prompt version runs the whole red-team suite and the tier-agreement set before the slot map changes. The Pax Historia job post describes harnesses that are "largely identical between models" as a known weakness, so per-model prompt variants are expected.

## Implementation plan, risks and open questions

The first phase is a playable single-player slice with the whole audit pipeline in it, and everything else is ordered behind that. The workflow lessons from the earlier projects say the same thing: a playable artifact comes before machinery.

### Phases

| Phase | Builds | Exit gate |
| --- | --- | --- |
| 0. Kernel and journal | State store, event log, keyed randomness, journal, five base effect templates, kernel gates. Ported from ZuG where generic. | Property tests and golden replay pass. No model involved. |
| 1. Audited turn, text only | Intake, precheck, readback, auditor, resolve, writer, for one human actor in one small hand-built scenario with passive neighbors. Text interface with a region table. | A full turn plays end to end. Red-team suite version 1 runs and its baseline is recorded. Cost per turn is measured. |
| 2. Living world | Actor agents with triage, contests between claims, background tick scripts, world step, fog projection, memory layers. | 50-turn AI-only games complete within the invariant, escalation and cost thresholds. |
| 3. Map and diplomacy | MapLibre client, leader chat, treaty claims, advisor, per-claim transparency view. | A playtester finishes a 20-turn game unaided. Chat-extraction tests pass. |
| 4. Scenario packages | Package format, lint, smoke test, map editor, authoring assistant, second and third scenarios built only through the package format. | A scenario authored without code changes passes lint and smoke test and is playable. |
| 5. Multiplayer | Hardened relay, simultaneous lock, private channels, shared audit profile. | Two-seat game with leak tests and parity tests passing. |
| 6. Platform | Publishing, version pinning, forks, hosted keys and billing, sandboxed author scripts. | Decided after phase 4 results. |

Phases 0 and 1 are the test of the whole idea. If the auditor cannot hold its bands under the red-team suite in phase 1, the design changes before anything else is built on it.

### Risks

| Risk | Likelihood | Mitigation |
| --- | --- | --- |
| Template coverage feels restrictive, repeating ZuG's vocabulary problem in a milder form | High | Generic composable templates, `narrative_only` fallback, gap logging to authors, authoring assistant that drafts new templates from logged gaps. |
| Intake is manipulated into favorable claims | Medium | Readback, code fact-check, classifier on the method field, red-team measurement from phase 1. |
| Auditor is too strict and the game feels like arguing with a clerk | Medium | Anchors, required citation for impossible, transparency view, false-refusal metric, Sandbox profile for players who want freedom. |
| Cost per turn exceeds the estimate in long games | Medium | Caching layout, verdict cache, triage, state memo in place of growing history, measured budgets. |
| Latency after lock with many actors | Medium | Shared deadline, explicit fallbacks, System One for routine actors, batching. |
| Scope stalls on infrastructure, as ZuG did | High | Phase 1 gate is a playable turn. No multiplayer, editor or scripting work before it passes. |
| Provider content filters block war and atrocity scenarios | Medium | Slot map allows per-slot provider choice; test early with dark historical scenarios. |

### Open questions

Tracked in [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md).
