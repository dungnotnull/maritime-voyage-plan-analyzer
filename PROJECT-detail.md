# PROJECT-detail.md — Maritime Route / Voyage Plan Analyzer

## Executive Summary
`maritime-voyage-plan-analyzer` is a Claude Skill that turns Claude into **a master-mariner-informed voyage planning analyst fluent in COLREGs, SOLAS, and weather-routing**. It ingests domain inputs, screens for safety/compliance where required, selects a world-renowned evaluation framework, gathers fresh evidence, scores the subject across 5 dimensions, and outputs a prioritized improvement roadmap. It is part of the **Science, Engineering & Industry** cluster.

## Problem Statement
Voyage planners and small operators need to evaluate routes for safety, fuel efficiency, and legal compliance, but integrating weather, traffic separation, draft, and regulations is error-prone.

Domain context: practitioners need reproducible, evidence-graded evaluation rather than ad-hoc opinion. This skill enforces a research-first harness with explicit quality gates and a self-improving knowledge base.

## Target Users & Use Cases
- Primary: practitioners, learners, and decision-makers in this domain.
- Trigger examples:
1. **Transpacific bulk carrier route** — Operator wants fuel-optimal route. Expect great-circle vs weather-routed comparison, CII impact, and SOLAS V appraisal checklist.
2. **Coastal route through TSS** — Route crosses a traffic separation scheme. Expect COLREGs Rule 10 compliance check and crossing-angle guidance.
3. **Storm avoidance replanning** — Forecast cyclone on track. Expect contingency routing and safety-margin scoring.
4. **Draft vs shallow channel** — Loaded draft near UKC limits. Expect under-keel-clearance warning and tide-window planning.
5. **Emissions compliance** — Vessel near CII boundary. Expect speed/route levers to improve carbon intensity rating.

## Harness Architecture
```
/maritime-voyage-plan-analyzer  (main.md)
   |
   v
[1] sub-profile-intake        -> structured intake
   |
   v
[2] framework selection  -> choose named framework
   |
   v
[3] research (WebSearch/WebFetch)        -> evidence (graceful deg: SECOND-KNOWLEDGE-BRAIN.md)
   |
   v
[4] scoring engine                       -> 0-100 multi-dimensional score
   |
   v
[5] improvement roadmap                  -> effort x impact prioritized actions
   |
   v
[6] quality-gate / devil's advocate      -> final professional artifact
```

## Full Sub-Skill Catalog
#### `sub-profile-intake`
- **Purpose:** Capture vessel particulars, draft, route waypoints, cargo, crew, and voyage objectives.
- **Inputs:** structured outputs from prior stage + user-supplied data
- **Outputs:** validated, structured payload for the next stage
- **Tools:** Read, Write
- **Quality gate:** output schema validated before proceeding

#### `sub-framework-selector`
- **Purpose:** Map the voyage to the correct regulatory regime (SOLAS V, COLREGs, MARPOL, regional VTS).
- **Inputs:** structured outputs from prior stage + user-supplied data
- **Outputs:** validated, structured payload for the next stage
- **Tools:** Read, Write, WebSearch/WebFetch
- **Quality gate:** output schema validated before proceeding

#### `sub-scoring-engine`
- **Purpose:** Score safety margins, fuel/CII efficiency, and regulatory compliance into a voyage-readiness index.
- **Inputs:** structured outputs from prior stage + user-supplied data
- **Outputs:** validated, structured payload for the next stage
- **Tools:** Read, Write, WebSearch/WebFetch
- **Quality gate:** output schema validated before proceeding

#### `sub-improvement-roadmap`
- **Purpose:** Recommend route, speed, and contingency adjustments ranked by safety and fuel impact.
- **Inputs:** structured outputs from prior stage + user-supplied data
- **Outputs:** validated, structured payload for the next stage
- **Tools:** Read, Write
- **Quality gate:** output schema validated before proceeding


## Evaluation Frameworks (world-renowned, citable)
- IMO SOLAS Ch. V (voyage planning: appraisal/planning/execution/monitoring)
- COLREGs (collision avoidance)
- MARPOL (pollution / emissions)
- Weather routing & great-circle vs rhumb-line optimization
- ECDIS route-check standards
- IMO EEXI/CII carbon intensity

## Scoring Model
| Dimension | Range | Notes |
|-----------|-------|-------|
| Navigational safety | 0–100 | Weighted contribution to the composite index |
| Fuel/CII efficiency | 0–100 | Weighted contribution to the composite index |
| Regulatory compliance | 0–100 | Weighted contribution to the composite index |
| Weather risk | 0–100 | Weighted contribution to the composite index |
| Contingency readiness | 0–100 | Weighted contribution to the composite index |

Composite = weighted mean of dimensions (weights justified per case, surfaced to the user). Every dimension score must cite at least one framework criterion or evidence source.

## Skill File Format Specification
Frontmatter: `name`, `description`. Required sections in `main.md`: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse user request; if inputs missing, run intake questions.
2. Select framework based on subject characteristics.
3. Gather evidence (prefer Systematic Review > Meta-analysis > RCT/empirical > expert opinion).
4. Score each dimension with cited justification.
5. Build prioritized roadmap.
6. Run devil's-advocate quality gate; revise; present artifact.
- Error handling: missing data → state assumptions + confidence; tool failure → degrade to knowledge base and signal limitation.

## SECOND-KNOWLEDGE-BRAIN Integration
- Sources: IMO publications (SOLAS, COLREGs, MARPOL), Admiralty / NOAA weather-routing data, Journal of Navigation, MarineTraffic / AIS analytics reports.
- Crawl queries: weather routing fuel optimization ship, CII rating regulation update, COLREGs traffic separation analysis, voyage planning safety SOLAS.
- Append format: dated entries with Title, Authors, Year, Venue, DOI/URL, key finding, relevance.

## Supporting Tools Spec — `knowledge_updater.py`
- Inputs: source list + query list (above), `--since` date.
- Outputs: appended, de-duplicated entries in `SECOND-KNOWLEDGE-BRAIN.md`.
- Schedule: weekly cron.

## Quality Gates (must be true before final output)
- [ ] Framework selection justified
- [ ] Every score cites a framework criterion or evidence source
- [ ] Roadmap items have effort + impact + owner
- [ ] Assumptions and confidence stated; limitations disclosed
- [ ] Devil's-advocate pass completed

## Test Scenarios (≥5)
1. **Transpacific bulk carrier route** — Operator wants fuel-optimal route. Expect great-circle vs weather-routed comparison, CII impact, and SOLAS V appraisal checklist.
2. **Coastal route through TSS** — Route crosses a traffic separation scheme. Expect COLREGs Rule 10 compliance check and crossing-angle guidance.
3. **Storm avoidance replanning** — Forecast cyclone on track. Expect contingency routing and safety-margin scoring.
4. **Draft vs shallow channel** — Loaded draft near UKC limits. Expect under-keel-clearance warning and tide-window planning.
5. **Emissions compliance** — Vessel near CII boundary. Expect speed/route levers to improve carbon intensity rating.

## Key Design Decisions
1. Research-first; no memory-only claims when search is possible.
2. Named frameworks only — never ad hoc criteria.
3. Framework-selector adapts to subject; no one-size scoring.
4. Multi-dimensional score + prioritized roadmap are mandatory outputs.
5. Self-improving knowledge base via weekly crawl.
