# CROSS-SKILL-INTEGRATION.md — Maritime Voyage Plan Analyzer

## Cluster Context

This skill (`maritime-voyage-plan-analyzer`) belongs to the **Science, Engineering & Industry** cluster. It shares patterns, sub-skills, and knowledge frameworks with sibling skills in this cluster.

## Cluster: Science, Engineering & Industry

### Related Skills
- `maritime-voyage-plan-analyzer` (this skill)
- `aviation-flight-planner` (future skill)
- `supply-chain-logistics-optimizer` (future skill)
- `industrial-safety-assessor` (future skill)
- `environmental-compliance-auditor` (future skill)

### Shared Characteristics
- Domain-specific regulatory frameworks
- Multi-dimensional scoring (safety, efficiency, compliance, risk, readiness)
- Evidence-first research approach
- Quality gates with devil's-advocate review
- Self-improving knowledge bases
- Prioritized improvement roadmaps

## Reusable Components

### 1. Research-First Harness Pattern

**Shared pattern**: All domain analysis skills follow this flow:
```
Intake → Framework Selection → Evidence Gathering → Scoring → Roadmap → Quality Gate
```

**Implementation**:
- `skills/main.md` provides the template
- Each domain instantiates with specific frameworks and dimensions
- Quality gates are consistent across skills

**Benefits**:
- Predictable user experience
- Easier skill maintenance
- Consistent output formats

### 2. Evidence Hierarchy

**Shared across cluster**: All skills use the same evidence quality hierarchy:
1. Systematic Reviews (highest)
2. Meta-Analyses
3. RCT/Empirical Studies
4. Cohort Studies
5. Expert Opinion
6. Blogs/Informal (lowest)

**Implementation**:
- Defined in `skills/main.md`
- Applied consistently in `sub-scoring-engine.md`
- Enables cross-domain evidence comparison

### 3. Scoring Dimensions Template

**Shared pattern**: Multi-dimensional scoring with:
- 5-7 domain-specific dimensions
- 0-100 scoring per dimension
- Weighted composite calculation
- Framework-cited justifications
- Confidence assessment

**Domain-specific dimensions**:
- Maritime: Navigational safety, Fuel/CII efficiency, Regulatory compliance, Weather risk, Contingency readiness
- Aviation: Flight safety, Fuel efficiency, ATC compliance, Weather risk, Emergency readiness
- Supply Chain: Inventory optimization, Transportation efficiency, Compliance risk, Disruption risk, Cost optimization

### 4. Knowledge Base Structure

**Shared pattern**: `SECOND-KNOWLEDGE-BRAIN.md` follows this structure:
```markdown
## 1. Core Concepts & Frameworks
## 2. Key Research Papers
## 3. State-of-the-Art Methods & Tools
## 4. Authoritative Data Sources
## 5. Analytical Frameworks
## 6. Self-Update Protocol
## 7. Knowledge Update Log
```

**Implementation**:
- Domain-specific sources and queries in `tools/knowledge_updater.py`
- Consistent append format with hash-based deduplication
- Weekly crawl schedule (configurable per domain)

### 5. Quality Gate Checklist

**Shared across cluster**: All skills use this gate structure:
- [ ] Data completeness
- [ ] Framework justification
- [ ] Scoring rigor
- [ ] Recommendation quality
- [ ] Transparency
- [ ] Devil's advocate review

**Implementation**: Each skill customizes the specific checks but maintains the 6-gate structure.

## Sub-Skill Sharing Opportunities

### 1. Profile Intake Pattern

**Reusable**: The structured intake approach from `sub-profile-intake.md` can be adapted:
- Domain-specific required fields
- Validation logic (ranges, geography, logic)
- Schema output format

**Implementation**:
```yaml
# Template structure
required_fields:
  - asset_particulars
  - route_voyage_parameters
  - cargo_payload
  - crew_resources
  - objectives_constraints
```

**Shared elements**:
- Missing data request logic
- Validation check patterns
- Schema output format

### 2. Framework Selector Pattern

**Reusable**: The framework selection logic from `sub-framework-selector.md`:
- Framework applicability assessment
- Primary vs secondary classification
- Explicit justification requirement
- Regulatory citation standards

**Implementation**:
- Framework library maintained per domain
- Applicability criteria documented
- Relevance weight calculation shared

### 3. Scoring Engine Pattern

**Reusable**: The scoring methodology from `sub-scoring-engine.md`:
- Criterion-level scoring (0-100)
- Weighted aggregation
- Framework citation requirements
- Confidence assessment

**Shared elements**:
- Scoring rubric structure
- Composite calculation formula
- Evidence requirement per score
- Confidence assignment logic

### 4. Roadmap Generator Pattern

**Reusable**: The roadmap generation logic from `sub-improvement-roadmap.md`:
- Gap analysis from scoring
- Effort × impact prioritization
- Implementation guidance
- Outcome quantification

**Shared elements**:
- Priority matrix calculation
- Effort/impact assessment criteria
- Implementation step structure
- Expected outcome quantification

## Integration Points

### 1. Cross-Domain Analysis

**Use case**: Multi-modal journey analysis (sea + air + land)

**Integration**:
- Maritime skill outputs become aviation skill inputs
- Shared voyage/mission profile schema
- Composite risk assessment across domains

**Example workflow**:
```
Maritime analysis (port to port)
  ↓
Aviation analysis (hub to hub)
  ↓
Supply chain integration (last mile)
  ↓
Composite risk assessment
```

### 2. Shared Regulatory Knowledge

**Use case**: Multi-regulatory compliance assessment

**Integration**:
- Shared entries in knowledge bases for overlapping regulations
- Cross-referenced regulatory frameworks
- Harmonized compliance scoring

**Example shared regulations**:
- IMO emissions ↔ ICAO emissions (both address carbon intensity)
- Maritime safety ↔ Aviation safety (both address weather risk management)

### 3. Shared Weather Intelligence

**Use case**: Route optimization across domains

**Integration**:
- Shared weather routing research across skills
- Common weather risk assessment methodology
- Coordinated contingency planning for severe weather

**Example**:
- Maritime skill: Tropical cyclone avoidance at sea
- Aviation skill: Tropical cyclone avoidance for flights
- Shared: Cyclone track forecasting and impact assessment

### 4. Shared Safety Frameworks

**Use case**: Comparative safety analysis

**Integration**:
- Shared safety culture principles
- Common risk assessment methodologies
- Harmonized emergency response procedures

**Example**:
- SOLAS V voyage planning ↔ ICAO flight planning
- Both require 4-stage planning: appraisal, planning, execution, monitoring
- Both require contingency procedures

## Cluster-Level Documentation

### CLAUDE.md Integration

**Shared instructions** (in cluster-level CLAUDE.md):
- Research-first approach
- Evidence hierarchy enforcement
- Quality gate requirements
- Output formatting standards

**Domain-specific instructions** (in skill-specific CLAUDE.md):
- Domain frameworks and regulations
- Specialized terminology
- Domain-specific constraints

### Knowledge Base Coordination

**Shared crawl targets**:
- International organization publications (IMO, ICAO, etc.)
- Safety investigation reports
- Weather routing research
- Fuel efficiency studies

**Domain-specific crawl targets**:
- Maritime: IMO publications, Admiralty data, Journal of Navigation
- Aviation: ICAO documents, FAA studies, aviation safety journals
- Supply chain: Logistics research, industry reports

### Scoring Scale Alignment

**Shared**: 0-100 scale for all dimensions

**Standardized classifications**:
- 90-100: Excellent
- 75-89: Good
- 60-74: Fair
- 40-59: Poor
- 0-39: Critical

**Shared weight ranges**:
- Primary dimensions: 25-35% weight
- Secondary dimensions: 10-20% weight
- Contextual adjustments documented

## Future Cluster Skills

### Aviation Flight Planner (Proposed)

**Planned components**:
- `sub-profile-intake`: Aircraft particulars, flight plan, payload, crew
- `sub-framework-selector`: ICAO standards, FAA regulations, Eurocontrol
- `sub-scoring-engine`: Flight safety, fuel efficiency, ATC compliance, weather risk, emergency readiness
- `sub-improvement-roadmap`: Route optimization, altitude selection, speed adjustments

**Shared with maritime**:
- Research-first harness
- Weather routing integration
- Regulatory compliance scoring
- Contingency planning methodology

### Supply Chain Logistics Optimizer (Proposed)

**Planned components**:
- `sub-profile-intake`: Supply chain nodes, inventory, transportation modes
- `sub-framework-selector`: Incoterms, trade regulations, customs requirements
- `sub-scoring-engine`: Inventory optimization, transportation efficiency, compliance risk, disruption risk, cost optimization
- `sub-improvement-roadmap`: Route optimization, inventory policies, contingency stock

**Shared with maritime**:
- Multi-dimensional scoring
- Risk assessment methodology
- Contingency planning
- Regulatory compliance

### Industrial Safety Assessor (Proposed)

**Planned components**:
- `sub-profile-intake`: Facility particulars, hazards, workforce, operations
- `sub-framework-selector`: OSHA standards, industry regulations, best practices
- `sub-scoring-engine`: Process safety, occupational health, emergency preparedness, regulatory compliance, risk mitigation
- `sub-improvement-roadmap`: Safety procedures, equipment upgrades, training programs

**Shared with maritime**:
- Regulatory framework analysis
- Safety risk assessment
- Emergency preparedness evaluation
- Compliance verification

## Maintenance & Evolution

### Cluster-Level Updates

**When regulatory changes affect multiple domains**:
- Update all affected knowledge bases simultaneously
- Coordinate scoring adjustments across skills
- Communicate framework changes to all skills

**When new research emerges**:
- Identify cross-domain applicability
- Update shared knowledge bases
- Revise scoring criteria if research impacts methodologies

### Skill Evolution

**Adding new dimensions**:
- Follow established dimension template
- Use consistent 0-100 scoring
- Provide framework citations
- Weight appropriately in composite

**Adding new frameworks**:
- Document applicability criteria
- Provide regulatory citations
- Assess impact on existing dimensions
- Update scoring rubrics

### Version Coordination

**Cluster-wide versioning**:
- Major version: Framework changes, dimension additions
- Minor version: Knowledge base updates, scoring refinements
- Patch version: Bug fixes, documentation updates

**Coordinated updates**:
- Test cluster interactions after version changes
- Validate cross-skill integrations
- Update cluster-level documentation

## Performance Considerations

### Knowledge Base Size

**Current maritime skill**:
- 20 initial entries (post-crawl)
- Expected growth: 5-10 entries per week
- Recommended cleanup: Review and archive entries older than 3 years with low relevance scores

**Cluster-wide management**:
- Shared crawl infrastructure possible
- Centralized knowledge base updates
- Cross-domain entry deduplication

### Scoring Complexity

**Current maritime skill**:
- 5 dimensions × ~5 criteria each = 25 criterion scores
- Expected runtime: 5-10 minutes for comprehensive analysis

**Optimization opportunities**:
- Cached framework lookups
- Pre-computed weight calculations
- Shared evidence sources across dimensions

### Integration Overhead

**Cross-domain analysis**:
- Additional time for skill coordination
- Schema translation between skills
- Composite scoring across domains

**Estimated overhead**: +20-30% time for multi-domain analysis

## Documentation Standards

### Cluster-Level Docs

**Required documents**:
- `CLAUDE.md`: Shared instructions and patterns
- `PROJECT-detail.md`: Cluster overview and skill catalog
- `CROSS-SKILL-INTEGRATION.md`: This document

**Optional documents**:
- `CLUSTER-PATTERNS.md`: Shared design patterns
- `CLUSTER-GLOSSARY.md`: Cross-domain terminology
- `CLUSTER-ROADMAP.md`: Future skill development

### Skill-Level Docs

**Required documents**:
- `CLAUDE.md`: Skill-specific instructions
- `PROJECT-detail.md`: Skill technical specification
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md`: Development progress
- `SECOND-KNOWLEDGE-BRAIN.md`: Domain knowledge base

**Optional documents**:
- `DOMAIN-FRAMEWORKS.md`: Framework reference
- `SCORING-GUIDE.md`: Scoring methodology
- `TESTING-PLAN.md`: Test scenarios and validation

## Conclusion

The `maritime-voyage-plan-analyzer` skill establishes patterns and components that can be reused across the Science, Engineering & Industry cluster. By maintaining consistent structures, sharing common components, and documenting integration points, the cluster achieves:

1. **Faster skill development**: Reusable patterns reduce development time
2. **Consistent user experience**: Predictable interactions across domains
3. **Cross-domain analysis**: Skills can work together for complex scenarios
4. **Easier maintenance**: Shared components updated once
5. **Quality assurance**: Consistent quality gates across skills

As new skills are added to the cluster, they should follow the patterns established by this skill and contribute to the shared components library.
