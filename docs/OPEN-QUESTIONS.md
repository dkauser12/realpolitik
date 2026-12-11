# Open questions

These are the owner's to answer. Each answer becomes a record in [decisions/](decisions/) and is removed from this list.

| # | Question | Why it matters | Current recommendation |
| --- | --- | --- | --- |
| 1 | How does PaxSandboxLive's player-action auditing work, and where does it differ from the pipeline in the architecture document? | The audit pipeline was designed without access to it and should be reconciled before the audited-turn phase starts. | Compare before phase 2. |
| 2 | Is this a standalone product or a mode of a shared role-play engine? | Decides whether the turn engine and event log are shared with another project. | None yet. |
| 3 | What is the default audit profile for public scenarios: Strict or Standard? | Sets whether appeals and rewinds exist by default. | Standard. |
| 4 | Hosted keys, bring-your-own-key, or both at launch? | Decides how much billing work the platform phase holds. | Bring-your-own-key first. |
| 5 | Which stack? | The reusable pieces from earlier projects are TypeScript. | TypeScript: Node, Fastify, zod, SQLite, React, MapLibre. |
| 6 | What is the first scenario? | Sets the scope of the first playable slice. | A small two-power crisis before the 1890 concert of powers. |
| 7 | Which models fill the System One and full slots by default? | Drives cost per turn and prompt tuning. | Decide from measured results in phase 2. |
