# CODEX_MVP_BUILD_PLAN.md
Version: 0.1
Date: 2026-03-23
Project: Singleplayer Geopolitical Simulator MVP
Audience: Codex / multi-agent dev team / human development team

---

## 0. Mission

Build a working singleplayer MVP of a geopolitical grand-strategy simulator with:
- one-month turns
- deterministic backend simulation
- AI-controlled NPC nations
- constrained multi-agent decision support for AI turns
- map-based province ownership/resources
- budget, trade, diplomacy, military readiness, and research
- desktop packaging suitable for Steam distribution

This MVP is **not**:
- a realtime game
- a fully open-ended invention sandbox
- a multiplayer release
- a fully historical simulation
- a fully generalized religious/social sim

The MVP must prioritize:
1. deterministic state updates
2. low-latency AI turns
3. debuggability
4. replayability
5. Steam-compatible desktop distribution

---

## 1. Product constraints

### 1.1 Hard constraints
- Singleplayer only.
- One turn = one month.
- Research is limited to four MVP fields:
  - military
  - industry
  - administration
  - economy/trade
- Each nation can run **one project per research field at a time**.
- Each research project has:
  - `min_ticks`
  - `max_ticks`
  - progress accumulation
  - uncertainty / breakthrough modifier
  - prerequisite constraints
- LLMs do **not** perform authoritative math.
- LLMs do **not** generate executable simulation logic during gameplay.
- All world-state writes go through deterministic services.
- Steam-capable desktop build is required.

### 1.2 Soft constraints
- AI turns should remain fast enough that a late-game monthly turn with several AI nations feels acceptable.
- Narrative quality matters, but not more than systems stability.
- The game should be able to ship first without Steam-specific social features enabled.

---

## 2. Recommended stack

## 2.1 Client / desktop shell
Use:
- React 19.x
- TypeScript
- Vite
- Tauri 2
- MapLibre GL JS for map rendering
- PixiJS for overlays if needed

Rationale:
- UI is mostly map + dashboards + reports + tables.
- Steam Overlay is not appropriate for a plain browser game.
- Tauri lets us ship a native desktop app while preserving web-stack productivity.
- Tauri can later use GitHub-based release workflows and native packaging.

Do **not** use Unity for MVP.
Do **not** use Godot for MVP.
Do **not** use a plain browser-only deployment for the Steam build.

## 2.2 Backend
Use:
- Python 3.12+
- FastAPI
- Pydantic v2
- SQLAlchemy 2.x
- PostgreSQL 16+
- pgvector
- Redis
- Alembic

## 2.3 Agent orchestration
Use:
- LangGraph for orchestration graph
- provider abstraction for LLMs
- structured JSON outputs only

## 2.4 Testing / CI
Use:
- pytest
- Playwright
- GitHub Actions
- OpenTelemetry tracing
- Ruff
- mypy

## 2.5 Steam / packaging
Use:
- Steamworks SDK
- SteamPipe / `steamcmd`
- Steam Cloud
- Steam stats / achievements
- optional leaderboards later
- `SteamAPI_RestartAppIfNecessary` for launch correctness in desktop builds

---

## 3. Architecture overview

```text
+-----------------------------+
| Desktop Client (Tauri)      |
| React UI + Map + Reports    |
+-------------+---------------+
              |
              | HTTP / IPC
              v
+-----------------------------+
| FastAPI Application         |
| - auth/session (local MVP)  |
| - turn endpoints            |
| - simulation endpoints      |
| - AI orchestration endpoints|
+-------------+---------------+
              |
     +--------+--------+
     |                 |
     v                 v
+---------+      +-------------+
| Postgres|      | Redis       |
| Canonical state| cache/queue |
| + pgvector     | transient   |
+---------+      +-------------+
      |
      v
+-----------------------------+
| Deterministic Simulation    |
| - economy                   |
| - research                  |
| - diplomacy                 |
| - military                  |
| - trade/logistics           |
| - events                    |
+-----------------------------+
      |
      v
+-----------------------------+
| LLM Orchestration Layer     |
| - nation orchestrator       |
| - conditional specialists   |
| - flavor writer             |
+-----------------------------+