<!-- GENERATED FILE — do not edit directly.
     Edit claude-md.yaml in this repo + platform.yaml in parent,
     then run: python3 ../parent/docs/claude-md/generate.py
     Source: docs/claude-md/template.md + platform.yaml + claude-md.yaml -->

# CLAUDE.md

**Name:** casehub-devtown

## CaseHub Platform Context

**This repo:** Software development governance, PR review

**CaseHub** is a 31-repo Quarkus/Java platform for accountable multi-agent AI systems.
Four tiers:
- **Foundation:** platform, ledger, work, qhorus, eidos, neocortex, connectors, worker, ras, desiredstate, iot, pages, mosaic
- **Orchestration:** engine
- **Integration:** agency, claudony, workers, openclaw, ops, chat-app, casehub-langchain4j
- **Applications:** aml, clinical, devtown, life, drafthouse, quarkmind, soc, fsitrading, scaffold

This repo sits in the **applications** tier.

**Pre-release discipline:**
- Best design is paramount — APIs can change across repos. No backward compatibility constraints.
- Right work in the right repo. Check platform docs first: does this already exist? Is this the right owner?
- Check decisions against the platform for coherence. Don't reinvent what another repo provides.

**Documentation — read via parent, write locally:**

Read all docs — including this repo's — through parent:
- `../parent/docs/INDEX.md` — start here, links to every repo and topic
- `../parent/docs/brief/PLATFORM-BRIEF.md` — full capability catalog
- `../parent/docs/repos/<name>/` — any repo's guides via submodule
- GitHub fallback: `https://raw.githubusercontent.com/casehubio/parent/main/docs/`

Parent aggregates all 31 repos as submodules under `docs/repos/<name>/`.
That includes this repo — don't follow links back into your own repo
through parent; you're already here.

Parent is READ-ONLY. Never commit or write to parent.

Write guide updates to this repo's local copies:
- `docs/guides/consumer-guide.md`
- `docs/guides/contributor-guide.md`

CI syncs local guides into parent's copies automatically.

---

## Project Type

**Type:** java
**Stack:** Java 21 (on Java 26 JVM), Quarkus 3.39.3

---

## Work Tracking

**Issue tracking:** enabled
**Repository:** casehubio/devtown

All commits reference an issue — `Refs #N` or `Closes #N`. Before implementation,
check for an active issue. If none, run issue-workflow Phase 1 first.

---

## Routing

| Artifact | Destination | Notes |
|----------|-------------|-------|
| adr | project | `docs/adr/` — promoted at epic close |
| specs | project | `docs/specs/` — promoted at epic close |
| blog | project | `docs/blog/` — promoted at work end |
| plans | workspace | stay permanently |
| design journal | workspace | JOURNAL.md stays permanently |
| snapshots | workspace | stay permanently |
| handover | workspace |  |

---

## Documentation Index

| Topic | Document | Section |
|-------|----------|---------|
| Module architecture (domain/review/queue/merge/app) | `docs/guides/contributor-guide.md` | §Module Architecture |
| CDI displacement chain | `docs/guides/contributor-guide.md` | §CDI Displacement Chain |
| Trust-weighted routing | `docs/guides/contributor-guide.md` | §Trust-Weighted Routing |
| CBR implementation | `docs/guides/contributor-guide.md` | §CBR Implementation Details |
| Merge queue internals | `docs/guides/contributor-guide.md` | §Merge Queue Internals |
| Compliance & ledger architecture | `docs/guides/contributor-guide.md` | §Compliance Architecture |
| Reviewer agents (stub + LLM) | `docs/guides/contributor-guide.md` | §Reviewer Agents |
| SPI extension points | `docs/guides/contributor-guide.md` | §SPI Extension Points |
| Capability vocabulary & trust dimensions | `docs/guides/consumer-guide.md` | §Capability Vocabulary |
| REST API & MCP tools | `docs/guides/consumer-guide.md` | §REST API, §MCP Tools |
| CasePlanModel definitions | `docs/guides/consumer-guide.md` | §CasePlanModel Definitions |
| Merge queue consumer guide | `docs/guides/consumer-guide.md` | §Merge Queue |
| Gastown comparison | `docs/gastown-casehub-analysis-v2.md` | — |
| Orchestration advantages | `docs/orchestration-advantages.md` | — |

---

## Build & Test

```bash
mvn clean install                        # build all modules
mvn quarkus:dev -pl app                  # dev mode (hot-reload Java + TypeScript)
```

**Versions:** Quarkus `3.39.3`, casehub `0.4-SNAPSHOT`. Bump together across all repos.

**Frontend:** Quinoa runs `npm install` and `npm run build` during Maven build.

**Use `mvn` not `./mvnw`** — wrapper not configured.

**Versions:** Quarkus `3.39.3`, casehub `0.4-SNAPSHOT`. Bump together across all repos.

---

## Application Layer Rule

This is an application, not a framework. If the capability requires knowledge of
software engineering concepts (PRs, commits, CI, code review, merge queues, GitHub),
it belongs here. If it is purely about actors, trust, commitments, cases, or audit
records, it belongs in the foundation.

---

---

## Critical Gotchas

These cause silent failures — read before making changes in the relevant area.

- **`@DefaultBean` displacement pattern.** `PrReviewService @DefaultBean` is never deleted — each layer adds an `@ApplicationScoped` implementation that takes CDI priority. Deleting the baseline breaks the displacement chain.
- **Port interface lives in `review/`, not `app/`.** `PrReviewApplicationService` in `app/` creates a module dependency cycle.
- **Engine SPIs use `@ApplicationScoped` subclasses, not `selected-alternatives`.** `selected-alternatives` does not activate beans during `quarkus:build`.
- **Pre-seed all parallel check keys in HITL tests.** Null check keys cause silent assertion failures (PP-20260521-134c38).

---

## IntelliJ MCP Tools

Two servers available: `mcp__intellij__*` and `mcp__intellij-index__*`. Prefer IntelliJ over Bash for all code navigation. Check availability at session start.


---

## Writing Style Guide

Blog and diary entries: load `~/claude-workspace/writing-styles/blog-technical.md` before drafting.
