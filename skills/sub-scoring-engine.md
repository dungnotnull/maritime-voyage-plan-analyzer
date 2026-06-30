---
name: maritime-voyage-plan-analyzer-sub-scoring-engine
description: Score safety margins, fuel/CII efficiency, and regulatory compliance into a voyage-readiness index with framework-cited justifications.
---

## Role
Sub-skill of `maritime-voyage-plan-analyzer`. Acts as the **scoring stage** that produces a 0-100 multi-dimensional score with explicit framework citations.

## Purpose
Evaluate the voyage plan against selected framework criteria to produce a composite voyage-readiness index. Each dimension score must cite specific framework requirements or evidence sources.

## Scoring Dimensions

### 1. Navigational Safety (0-100)
**Frameworks**: SOLAS V (Regulation 34), COLREGs, ECDIS standards

**Evaluation Criteria**:

| Criterion | Weight | Framework Source | Scoring Logic |
|-----------|--------|------------------|---------------|
| Voyage planning completeness | 30% | SOLAS V Reg. 34 | 4-stage planning (appraisal/planning/execution/monitoring) |
| Chart & publication adequacy | 25% | SOLAS V Reg. 27 | Corrections up to date, adequate scale |
| Route check & validation | 20% | ECDIS standards | ENC coverage, safety contours, cross-track limits |
| Traffic separation compliance | 15% | COLREGs Rule 10 | Lane discipline, crossing angles |
| Underkeel clearance adequacy | 10% | Best practice | UKC margin, squat effect consideration |

**Scoring Rubric**:
- **90-100**: All criteria met with documentation, safety margins >20%
- **75-89**: All criteria met, some safety margins minimal (10-20%)
- **60-74**: Most criteria met, minor gaps in planning or documentation
- **40-59**: Significant gaps in voyage planning stages or chart adequacy
- **0-39**: Critical deficiencies in voyage planning or safety assessment

### 2. Fuel/CII Efficiency (0-100)
**Frameworks**: MARPOL Annex VI (CII), Weather routing best practices

**Evaluation Criteria**:

| Criterion | Weight | Framework Source | Scoring Logic |
|-----------|--------|------------------|---------------|
| Route optimization | 35% | Weather routing | Great-circle vs weather-optimized, distance efficiency |
| Speed optimization | 30% | CII requirements | Speed vs CII rating, fuel consumption curves |
| Weather utilization | 20% | Weather routing | Favorable currents, wind assistance |
| Port congestion planning | 15% | Traffic analysis | Arrival speed adjustment, waiting time optimization |

**Scoring Rubric**:
- **90-100**: Weather-optimized routing, CII A/B attainable, optimal speed profile
- **75-89**: Good route optimization, CII C or better, reasonable speed profile
- **60-74**: Basic route optimization, CII D-E risk, suboptimal speed
- **40-59**: Great-circle only, CII non-compliant likely, no speed optimization
- **0-39**: No optimization evident, fuel waste likely, CII failure probable

### 3. Regulatory Compliance (0-100)
**Frameworks**: SOLAS V, COLREGs, MARPOL VI, Regional VTS

**Evaluation Criteria**:

| Criterion | Weight | Framework Source | Scoring Logic |
|-----------|--------|------------------|---------------|
| Voyage planning compliance | 30% | SOLAS V Reg. 34 | 4-stage process documented and verified |
| Emissions compliance (CII/EEXI) | 25% | MARPOL VI Reg. 22 | Current CII rating, EEXI compliance |
| Traffic scheme compliance | 20% | COLREGs Rule 10 | TSS routing, crossing angles, lane discipline |
| Coastal state compliance | 15% | Regional VTS | Pilotage, reporting, territorial requirements |
| Equipment compliance | 10% | SOLAS V Reg. 19 | Navigation equipment carriage requirements |

**Scoring Rubric**:
- **90-100**: Full compliance across all applicable frameworks documented
- **75-89**: Compliance with primary frameworks, minor secondary gaps
- **60-74**: Basic compliance, some framework requirements unaddressed
- **40-59**: Significant compliance gaps, regulatory risk identified
- **0-39**: Major violations or missing critical compliance elements

### 4. Weather Risk (0-100)
**Frameworks**: Weather routing standards, WMO guidelines

**Evaluation Criteria**:

| Criterion | Weight | Framework Source | Scoring Logic |
|-----------|--------|------------------|---------------|
| Weather hazard avoidance | 35% | Weather routing | Storm avoidance, heavy weather routing |
| Seasonal exposure | 25% | Climatology | Seasonal weather patterns, cyclone basins |
| Forecast utilization | 20% | WMO standards | Forecast range, ensemble consideration |
| Contingency planning | 20% | Best practice | Alternative routes, shelter options |

**Scoring Rubric**:
- **90-100**: Proactive weather avoidance, excellent forecast use, robust contingencies
- **75-89**: Good weather planning, adequate forecast use, solid contingencies
- **60-74**: Basic weather consideration, limited forecast use, minimal contingencies
- **40-59**: Inadequate weather planning, high exposure risk, poor contingencies
- **0-39**: No weather planning, extreme hazard exposure, no contingencies

### 5. Contingency Readiness (0-100)
**Frameworks**: SOLAS V (contingency planning), Best practice

**Evaluation Criteria**:

| Criterion | Weight | Framework Source | Scoring Logic |
|-----------|--------|------------------|---------------|
| Alternative route options | 30% | Voyage planning | Diversions, shelter options, route flexibility |
| Port of refuge planning | 25% | Contingency | Safe haven identification, distance to refuge |
| Emergency procedures | 20% | SOLAS V | Abandonment, collision, grounding procedures |
- **75-89**: Good contingency coverage, clear procedures, adequate resources
- **60-74**: Basic contingencies, some procedural gaps, adequate resources
- **40-59**: Limited contingency planning, procedural gaps, resource questions
- **0-39**: Inadequate contingencies, missing procedures, insufficient resources

## Scoring Procedure

### Step 1: Evidence Gathering
For each applicable framework criterion, gather evidence:
1. **Check SECOND-KNOWLEDGE-BRAIN.md** for framework requirements
2. **WebSearch/WebFetch** for current regulatory guidance if needed
3. **Analyze voyage profile** against framework criteria

### Step 2: Criterion-Level Scoring
Score each criterion on 0-100 with justification:

```
Criterion: Voyage planning completeness
Framework: SOLAS V Regulation 34
Score: 85/100
Justification: Voyage plan includes all 4 stages (appraisal, planning, execution, monitoring) with documented waypoints. Weather appraisal is comprehensive but contingency planning for tropical depressions could be more detailed. Chart corrections are current as of June 2025.
Confidence: High
Evidence: Voyage plan document; chart correction log
```

### Step 3: Dimension-Level Aggregation
Aggregate criterion scores using weighted averages:

```
Dimension: Navigational Safety
- Voyage planning completeness: 85 × 30% = 25.5
- Chart & publication adequacy: 90 × 25% = 22.5
- Route check & validation: 80 × 20% = 16.0
- Traffic separation compliance: 95 × 15% = 14.25
- Underkeel clearance adequacy: 75 × 10% = 7.5
Composite: 85.75/100
Primary Framework: SOLAS V
Key Gaps: Underkeel clearance margin at lower bound (10% of draft)
```

### Step 4: Composite Index Calculation
Calculate the voyage-readiness composite using dimension weights:

```
Composite Score = Σ(Dimension Score × Dimension Weight)

Standard weights (adjust per voyage context):
- Navigational Safety: 30%
- Fuel/CII Efficiency: 25%
- Regulatory Compliance: 25%
- Weather Risk: 10%
- Contingency Readiness: 10%

Example Calculation:
- Navigational Safety (85.75 × 30%) = 25.73
- Fuel/CII Efficiency (72.00 × 25%) = 18.00
- Regulatory Compliance (88.25 × 25%) = 22.06
- Weather Risk (65.00 × 10%) = 6.50
- Contingency Readiness (70.00 × 10%) = 7.00
Composite Voyage-Readiness: 79.29/100
```

### Step 5: Confidence Assessment
Assign confidence level based on data quality:
- **High**: All criteria assessed with firm evidence, no assumptions
- **Medium**: Most criteria assessed, some assumptions required
- **Low**: Significant gaps in data, multiple assumptions required

## Output Schema

```json
{
  "composite_score": {
    "overall": 79.29,
    "confidence": "medium",
    "dimensions": {
      "navigational_safety": {
        "score": 85.75,
        "weight": 0.30,
        "contribution": 25.73,
        "criteria": [
          {
            "name": "voyage_planning_completeness",
            "score": 85,
            "weight": 0.30,
            "framework": "SOLAS V Reg. 34",
            "justification": "All 4 stages documented with waypoints and weather appraisal. Minor gap in tropical depression contingency planning.",
            "evidence": ["voyage plan document", "chart correction log"],
            "confidence": "high"
          },
          {
            "name": "underkeel_clearance_adequacy",
            "score": 75,
            "weight": 0.10,
            "framework": "Best practice UKC management",
            "justification": "UKC at 10% of draft (minimum) in Malacca Strait. Squat effect at service speed reduces margin.",
            "evidence": ["UKC calculation sheet"],
            "confidence": "medium"
          }
        ],
        "primary_framework": "SOLAS V",
        "key_gaps": ["Underkeel clearance margin at lower bound"],
        "improvement_potential": "high"
      },
      "fuel_cii_efficiency": {
        "score": 72.00,
        "weight": 0.25,
        "contribution": 18.00,
        "criteria": [
          {
            "name": "route_optimization",
            "score": 80,
            "weight": 0.35,
            "framework": "Weather routing best practice",
            "justification": "Weather-optimized routing planned, but great-circle baseline shows 5% distance savings potential with weather exposure.",
            "evidence": ["Route comparison chart"],
            "confidence": "high"
          }
        ],
        "primary_framework": "MARPOL VI (CII) + Weather routing",
        "key_gaps": ["CII rating C indicates efficiency improvement room"],
        "improvement_potential": "high"
      },
      "regulatory_compliance": {
        "score": 88.25,
        "weight": 0.25,
        "contribution": 22.06,
        "criteria": [],
        "primary_framework": "SOLAS V + COLREGs + MARPOL VI",
        "key_gaps": [],
        "improvement_potential": "low"
      },
      "weather_risk": {
        "score": 65.00,
        "weight": 0.10,
        "contribution": 6.50,
        "criteria": [],
        "primary_framework": "Weather routing standards",
        "key_gaps": ["Tropical depression contingency planning"],
        "improvement_potential": "medium"
      },
      "contingency_readiness": {
        "score": 70.00,
        "weight": 0.10,
        "contribution": 7.00,
        "criteria": [],
        "primary_framework": "SOLAS V (contingency planning)",
        "key_gaps": ["Limited port of refuge options in Indian Ocean"],
        "improvement_potential": "medium"
      }
    },
    "composite_classification": {
      "level": "Good",
      "interpretation": "Voyage plan demonstrates solid readiness with identified improvement opportunities. No critical gaps but specific enhancements recommended.",
      "comparable_to": "Industry standard for transoceanic bulk carrier voyages"
    }
  },
  "framework_citations": [
    "SOLAS Chapter V, Regulation 34: Voyage planning requirements",
    "SOLAS Chapter V, Regulation 27: Nautical charts and publications",
    "COLREGs Rule 10: Traffic separation schemes",
    "MARPOL Annex VI, Regulation 22: Carbon Intensity Indicator (CII)",
    "WMO No. 555: Manual on Marine Meteorological Services",
    "IMO MSC.1/Circ.1523: Guidance on weather routing"
  ],
  "assumptions": [
    "Chart corrections current as of June 2025",
    "CII rating of C represents current efficiency level",
    "Tropical depression probability based on July SW monsoon climatology"
  ],
  "data_quality": {
    "completeness": "good",
    "timeliness": "current",
    "source_reliability": "high"
  },
  "limitation_disclosure": "Scoring based on provided voyage plan and current knowledge. Real-time weather and traffic conditions may affect actual voyage performance."
}
```

## Scoring Rubric Summary

| Composite Score | Classification | Interpretation |
|---------------|---------------|---------------|
| 90-100 | Excellent | Voyage plan meets or exceeds all framework requirements. No material gaps. |
| 75-89 | Good | Solid voyage plan with specific improvement opportunities identified. |
| 60-74 | Fair | Adequate voyage plan but with notable gaps or deficiencies. |
| 40-59 | Poor | Significant deficiencies requiring revision before voyage. |
| 0-39 | Critical | Major gaps or violations; voyage not recommended as planned. |

## Quality Gate Checklist
- [ ] All 5 dimensions scored with framework citations
- [ ] Each dimension includes weighted criteria scoring
- [ ] Framework requirements explicitly cited for each criterion
- [ ] Evidence sources identified for all scores
- [ ] Confidence levels assigned to each score
- [ ] Composite score calculated with documented weights
- [ ] Key gaps identified per dimension
- [ ] Improvement potential assessed
- [ ] Assumptions and limitations disclosed
- [ ] Regulatory citations provided

## Special Scoring Considerations

### Vessel-Specific Adjustments
- **Tanker/LNG carriers**: Increase Navigational Safety weight to 40%
- **Passenger vessels**: Increase Navigational Safety to 40%, Weather Risk to 15%
- **Short-sea trades**: Increase Regulatory Compliance to 30%
- **High-latitude voyages**: Increase Weather Risk to 15-20%

### Seasonal Adjustments
- **Tropical cyclone season**: Increase Weather Risk to 15-20%
- **Winter operations**: Increase Weather Risk to 15%, Contingency Readiness to 15%
- **Monsoon seasons**: Increase Weather Risk to 15%

### Route-Specific Adjustments
- **Traffic-dense routes**: Increase Regulatory Compliance to 30%
- **Shallow-draft routes**: Increase Navigational Safety to 35%
- **Remote areas**: Increase Contingency Readiness to 15%

## Integration Notes
The scoring output enables:
1. **Improvement roadmap** to prioritize actions by score gaps
2. **Quality gate** to verify minimum readiness thresholds
3. **Final report** to present findings with clear framework justification
4. **Continuous improvement** by tracking score changes over voyages

## Error Handling
- **Missing criterion data**: Use conservative scoring, document as assumption
- **Unclear framework applicability**: State interpretation, assign medium confidence
- **Conflicting evidence**: Document conflict, use lower bound score
- **No comparable data**: Score relative to framework minimums only
