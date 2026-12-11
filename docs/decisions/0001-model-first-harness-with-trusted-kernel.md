# 0001: Model-first harness with a trusted kernel

Status: accepted
Date: 2026-12-09
Decided by: repository owner

## Context

Earlier designs for this project put a deterministic simulation at the center and used language models only at the edges. That approach limits players to a closed vocabulary of actions and makes user-authored scenarios expensive, because every new kind of action needs new simulation code. The goal is now a platform on which players create their own scenarios.

Games that let a model adjudicate everything have the opposite problem: players can argue the model into implausible outcomes.

## Decision

Every turn runs through a language model, which calls deterministic tools to perform what the player requests. Where determinism is needed, a model supplies parameters and a script performs the calculation. A cheap, fast "System One" model is used wherever its output can be checked by code, and a full model is used otherwise.

Player actions are audited so that a player cannot obtain an outcome by manipulating a compliant model. Authority to change world state sits in a trusted kernel and not in any model.

## Consequences

- The repository's earlier GeoSim MVP plan is superseded and archived in `docs/legacy/`.
- Outcomes are no longer reproducible from rules alone. Balance is measured statistically, and replay works from journaled model outputs.
- The audit pipeline becomes the riskiest component and is tested first.
- The design is described in `docs/ARCHITECTURE.md`.
