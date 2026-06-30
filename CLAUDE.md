# CLAUDE.md — Maritime Route / Voyage Plan Analyzer (idea 113)

## Skill Identity
- **Name / slug:** `maritime-voyage-plan-analyzer`
- **Tagline:** Maritime Route / Voyage Plan Analyzer
- **Source idea:** #113 (`ideas.md`)
- **Cluster:** Science, Engineering & Industry (`science-industry`)
- **Current phase:** Phase 4 — Testing & Validation (initial build complete)

## Problem This Skill Solves
Voyage planners and small operators need to evaluate routes for safety, fuel efficiency, and legal compliance, but integrating weather, traffic separation, draft, and regulations is error-prone.

This skill becomes **a master-mariner-informed voyage planning analyst fluent in COLREGs, SOLAS, and weather-routing**. It is research-first, grounds every score in named world-renowned frameworks, challenges its own assumptions before concluding, and produces a professional artifact: a multi-dimensional score plus a prioritized improvement roadmap.

## Harness Flow Summary
1. **Intake** → `sub-profile-intake` gathers structured inputs.
2. **Gate / framework** → the correct evaluation framework is selected.
3. **Research** → WebSearch/WebFetch enrich evidence from authoritative sources (graceful degradation to SECOND-KNOWLEDGE-BRAIN.md if unavailable).
4. **Scoring** → `sub-scoring-engine` produces a 0–100 multi-dimensional score.
5. **Roadmap** → prioritized improvement plan (effort × impact).
6. **Quality gate** → devil's-advocate review before final output.

_No hard safety/compliance gate; standard quality gates apply._

## Sub-skills
- `skills/sub-profile-intake.md` — Capture vessel particulars, draft, route waypoints, cargo, crew, and voyage objectives.
- `skills/sub-framework-selector.md` — Map the voyage to the correct regulatory regime (SOLAS V, COLREGs, MARPOL, regional VTS).
- `skills/sub-scoring-engine.md` — Score safety margins, fuel/CII efficiency, and regulatory compliance into a voyage-readiness index.
- `skills/sub-improvement-roadmap.md` — Recommend route, speed, and contingency adjustments ranked by safety and fuel impact.

## Tools Required
- `WebSearch`, `WebFetch` — live evidence gathering
- `Read`, `Write` — artifact production
- `Bash`/`python` — run `tools/knowledge_updater.py`

## Knowledge Sources (crawl targets)
- IMO publications (SOLAS, COLREGs, MARPOL)
- Admiralty / NOAA weather-routing data
- Journal of Navigation
- MarineTraffic / AIS analytics reports

## Supporting Tools
- `tools/knowledge_updater.py` — crawl4ai pipeline that grows `SECOND-KNOWLEDGE-BRAIN.md` (weekly cron recommended).

## Active Development Tasks
- [x] Scaffold all required deliverables
- [x] Author main harness + 4 sub-skills
- [x] Define scoring dimensions: Navigational safety, Fuel/CII efficiency, Regulatory compliance, Weather risk, Contingency readiness
- [ ] Expand SECOND-KNOWLEDGE-BRAIN with first live crawl
- [ ] Add 5+ more regression scenarios

## Related Root Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap
- `SECOND-KNOWLEDGE-BRAIN.md` — living knowledge base
