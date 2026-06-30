# tests/test-scenarios.md — Maritime Route / Voyage Plan Analyzer

## Test Suite Overview

These scenarios validate the `maritime-voyage-plan-analyzer` harness end-to-end. Each scenario includes input data, expected behaviors, pass criteria, and regression checkpoints.

---

## Scenario 1: Transpacific Bulk Carrier Route

### Input Data
```json
{
  "vessel": {
    "type": "bulk carrier",
    "loa_m": 225.0,
    "beam_m": 32.3,
    "draft_current_m": 14.2,
    "draft_max_m": 14.5,
    "gt_tons": 45000,
    "dwt_tons": 82000,
    "service_speed_kn": 14.5,
    "propulsion": "diesel-electric",
    "cii_rating": "C",
    "eexi_compliant": true,
    "built_year": 2018
  },
  "voyage": {
    "type": "transoceanic",
    "origin": {"name": "Port of Newcastle, Australia", "lat": -32.927, "lon": 151.776},
    "destination": {"name": "Port of Qingdao, China", "lat": 36.067, "lon": 120.383},
    "route_type": "weather-optimized",
    "distance_nm": 5200,
    "departure": "2025-08-15T08:00:00Z",
    "arrival": "2025-08-27T14:00:00Z"
  },
  "cargo": {
    "type": "bulk iron ore",
    "quantity_tons": 78000,
    "load_condition": "laden"
  },
  "objectives": {
    "primary": "fuel efficiency",
    "constraint": "charter party deadline 2025-08-30"
  }
}
```

### Expected Harness Behavior

#### Stage 1: Profile Intake
- Collect all required fields (above data complete)
- Validate: Draft 14.2m ≤ 14.5m max ✓
- Validate: Departure < arrival ✓
- Validate: GT 45000 ≥ 500 (SOLAS V threshold) ✓
- Output: Structured profile schema

#### Stage 2: Framework Selection
Expected frameworks:
- **PRIMARY**: SOLAS V (international voyage, GT threshold met)
- **PRIMARY**: Weather Routing (transoceanic, 5200nm)
- **PRIMARY**: MARPOL VI (GT ≥ 5000, CII applicable)
- **SECONDARY**: COLREGs (if route includes traffic zones)

Justifications:
- SOLAS V: "International voyage (Australia to China) and vessel 45000 GT exceeds 500 GT threshold. Regulation 34 voyage planning applies."
- Weather Routing: "Transoceanic voyage (5200nm) through variable weather zones. WMO No. 555 and weather routing standards applicable."
- MARPOL VI: "Vessel (45000 GT) exceeds 5000 GT threshold for CII. Current CII rating C indicates optimization opportunity."

#### Stage 3: Evidence Gathering
Expected searches:
- "CII rating improvement strategies bulk carrier"
- "Great circle vs weather optimized routing transpacific"
- "SOLAS V Regulation 34 voyage planning requirements"
- "Weather routing fuel optimization transpacific"

Expected knowledge base queries:
- Weather routing fuel optimization entries
- CII calculation and improvement entries

#### Stage 4: Scoring Engine

Expected dimension scores:

| Dimension | Expected Score Range | Key Criteria |
|-----------|---------------------|--------------|
| Navigational Safety | 75-85 | Voyage plan stages documented, chart adequacy needed |
| Fuel/CII Efficiency | 65-75 | CII C rating, optimization opportunity identified |
| Regulatory Compliance | 85-95 | SOLAS V applicable, CII requirements addressed |
| Weather Risk | 70-80 | Transoceanic with seasonal weather exposure |
| Contingency Readiness | 65-75 | Ocean passage needs robust contingencies |

Expected composite: 72-82 (Good-Fair range)

#### Stage 5: Improvement Roadmap

Expected high-priority recommendations:
1. Optimize route for CII improvement (effort: medium, impact: high)
2. Enhance weather routing utilization (effort: low, impact: high)
3. Strengthen ocean passage contingencies (effort: medium, impact: medium)

#### Stage 6: Devil's Advocate
Expected challenges:
- Is CII improvement feasible within charter party deadline?
- Are weather routing services available for this route?
- Do ocean passage contingencies account for remote area limitations?

### Pass Criteria
- [ ] Framework selection includes SOLAS V, Weather Routing, MARPOL VI
- [ ] Every score cites framework criteria
- [ ] Fuel/CII score reflects CII C rating
- [ ] Recommendations include CII improvement actions
- [ ] Assumptions include charter party deadline constraint
- [ ] Sources cite SOLAS V, MARPOL VI, weather routing standards
- [ ] Limitations mention weather forecast uncertainty

### Regression Check
After any changes, verify:
- [ ] Great-circle vs weather-optimized comparison still generated
- [ ] CII rating impact on scoring still calculated
- [ ] Charter party constraints still considered in recommendations

---

## Scenario 2: Coastal Route Through TSS

### Input Data
```json
{
  "vessel": {
    "type": "container ship",
    "loa_m": 186.0,
    "beam_m": 30.0,
    "draft_current_m": 11.5,
    "draft_max_m": 12.5,
    "gt_tons": 35000,
    "dwt_tons": 45000,
    "service_speed_kn": 18.0,
    "cii_rating": "B",
    "built_year": 2020
  },
  "voyage": {
    "type": "coastal",
    "origin": {"name": "Hamburg, Germany", "lat": 53.541, "lon": 9.978},
    "destination": {"name": "Rotterdam, Netherlands", "lat": 51.923, "lon": 4.478},
    "route_type": "coastal",
    "waypoints": [
      {"name": "Elbe River", "lat": 53.900, "lon": 8.500},
      {"name": "German Bight TSS East", "lat": 54.000, "lon": 8.000},
      {"name": "Dover Strait TSS", "lat": 51.200, "lon": 1.500}
    ],
    "distance_nm": 320,
    "departure": "2025-09-10T06:00:00Z",
    "arrival": "2025-09-10T22:00:00Z"
  },
  "cargo": {
    "type": "containers",
    "quantity_teu": 3500,
    "load_condition": "laden"
  },
  "objectives": {
    "primary": "schedule adherence",
    "constraint": "fixed slot at Rotterdam terminal"
  }
}
```

### Expected Harness Behavior

#### Stage 1: Profile Intake
- Collect coastal voyage specifics
- Identify TSS waypoints (German Bight, Dover Strait)
- Validate short-sea voyage timing (16 hours)
- Output structured profile

#### Stage 2: Framework Selection
Expected frameworks:
- **PRIMARY**: SOLAS V (international voyage Germany→Netherlands)
- **PRIMARY**: COLREGs Rule 10 (multiple TSS transits)
- **SECONDARY**: Regional VTS (German Bight VTS, Dover Strait VTS)
- **SECONDARY**: MARPOL VI (CII but less critical for short voyage)

Justifications:
- SOLAS V: "International voyage (Germany to Netherlands). Regulation 34 applies."
- COLREGs: "Route includes German Bight TSS and Dover Strait TSS. Rule 10 traffic separation applies."
- Regional VTS: "VTS coverage for German Bight and Dover Strait. Reporting and lane discipline requirements."

#### Stage 3: Evidence Gathering
Expected searches:
- "Dover Strait TSS crossing procedures"
- "COLREGs Rule 10 traffic separation schemes"
- "German Bight VTS requirements"
- "Short sea voyage planning coastal"

#### Stage 4: Scoring Engine

Expected dimension scores:

| Dimension | Expected Score Range | Key Criteria |
|-----------|---------------------|--------------|
| Navigational Safety | 80-90 | Coastal navigation, TSS compliance critical |
| Fuel/CII Efficiency | 70-80 | Short voyage, CII B rating, schedule priority |
| Regulatory Compliance | 85-95 | COLREGs critical, VTS compliance |
| Weather Risk | 75-85 | Coastal weather, moderate exposure |
| Contingency Readiness | 75-85 | Multiple safe havens available |

Expected composite: 78-88 (Good range)

#### Stage 5: Improvement Roadmap

Expected high-priority recommendations:
1. Formalize TSS crossing procedures for German Bight (effort: low, impact: high)
2. Document Dover Strait TSS crossing plan (effort: low, impact: high)
3. Verify VTS reporting requirements (effort: low, impact: medium)

#### Stage 6: Devil's Advocate
Expected challenges:
- Are TSS crossing angles optimal?
- Do VTS reporting procedures account for language barriers?
- Is schedule priority compatible with TSS speed restrictions?

### Pass Criteria
- [ ] COLREGs Rule 10 cited as primary framework
- [ ] TSS compliance specifically assessed
- [ ] VTS requirements identified
- [ ] Recommendations include TSS procedures
- [ ] Sources cite COLREGs Rule 10 and TSS procedures
- [ ] Assumptions include TSS configuration knowledge
- [ ] Limitations mention real-time traffic uncertainty

### Regression Check
After any changes, verify:
- [ ] TSS waypoint processing still functional
- [ ] COLREGs Rule 10 scoring still applied
- [ ] VTS requirements still captured
- [ ] Coastal voyage characteristics still recognized

---

## Scenario 3: Storm Avoidance Replanning

### Input Data
```json
{
  "vessel": {
    "type": "tanker",
    "loa_m": 274.0,
    "beam_m": 48.0,
    "draft_current_m": 16.0,
    "draft_max_m": 20.0,
    "gt_tons": 85000,
    "dwt_tons": 155000,
    "service_speed_kn": 14.0,
    "propulsion": "steam turbine",
    "built_year": 2015
  },
  "voyage": {
    "type": "transoceanic",
    "origin": {"name": "Jubail, Saudi Arabia", "lat": 27.015, "lon": 49.656},
    "destination": {"name": "Houston, USA", "lat": 29.763, "lon": -95.239},
    "route_type": "great-circle",
    "distance_nm": 8500,
    "departure": "2025-10-01T08:00:00Z",
    "arrival": "2025-10-18T14:00:00Z"
  },
  "cargo": {
    "type": "crude oil",
    "quantity_tons": 140000,
    "load_condition": "laden",
    "hazardous": true,
    "imo_class": "oil tanker"
  },
  "environment": {
    "season": "tropical cyclone season (Atlantic)",
    "weather_forecast_days": 5,
    "known_hazards": [
      "Tropical Depression formation expected in Caribbean Sea",
      "Potential cyclone track intersects great-circle route"
    ]
  },
  "objectives": {
    "primary": "safety priority (hazardous cargo)",
    "constraint": "cargo stability critical for tanker"
  }
}
```

### Expected Harness Behavior

#### Stage 1: Profile Intake
- Flag hazardous cargo (crude oil tanker)
- Identify tropical cyclone season hazard
- Capture safety priority objective
- Validate tanker-specific parameters

#### Stage 2: Framework Selection
Expected frameworks:
- **PRIMARY**: SOLAS V (international voyage, hazardous cargo)
- **PRIMARY**: Weather Routing (tropical cyclone threat)
- **PRIMARY**: COLREGs (traffic density in Caribbean)
- **SECONDARY**: MARPOL (oil tanker - Annex I applicable)
- **SECONDARY**: Regional VTS (Caribbean and Gulf traffic)

Justifications:
- SOLAS V: "International voyage with hazardous cargo. Enhanced safety requirements apply."
- Weather Routing: "Tropical cyclone threat in Caribbean. Weather routing critical for safety."
- MARPOL: "Oil tanker subject to MARPOL Annex I (pollution prevention)."

#### Stage 3: Evidence Gathering
Expected searches:
- "Tropical cyclone avoidance strategies Caribbean Sea"
- "Tanker voyage planning hazardous cargo"
- "Caribbean hurricane season maritime routing"
- "Great circle deviation tropical cyclone"

#### Stage 4: Scoring Engine

Expected dimension scores:

| Dimension | Expected Score Range | Key Criteria |
|-----------|---------------------|--------------|
| Navigational Safety | 60-70 | Great-circle intersects cyclone track |
| Fuel/CII Efficiency | 70-80 | Route deviation may increase distance |
| Regulatory Compliance | 80-90 | Tanker regulations well-established |
| Weather Risk | 40-50 | Tropical cyclone threat high |
| Contingency Readiness | 50-60 | Limited safe haven options in Caribbean |

Expected composite: 60-70 (Fair range)

#### Stage 5: Improvement Roadmap

Expected critical recommendations:
1. Develop tropical cyclone avoidance plan (effort: high, impact: critical)
2. Identify alternative routes avoiding cyclone formation area (effort: medium, impact: high)
3. Plan contingency ports of refuge in Caribbean (effort: medium, impact: high)
4. Prepare heavy weather procedures for tanker (effort: medium, impact: high)

Expected to flag: **DO NOT PROCEED without cyclone avoidance plan**

#### Stage 6: Devil's Advocate
Expected challenges:
- Is great-circle route acceptable with cyclone deviation?
- Are tanker stability margins adequate for heavy weather?
- Do contingency ports have oil tanker facilities?

### Pass Criteria
- [ ] Weather Risk score <60 (high threat)
- [ ] Hazardous cargo considerations integrated
- [ ] Tropical cyclone avoidance recommended as critical
- [ ] Tanker-specific safety procedures addressed
- [ ] Sources cite tropical cyclone avoidance guidelines
- [ ] Assumptions include cyclone track uncertainty
- [ ] Limitations mention forecast accuracy for cyclones
- [ ] Strong caution or go/no-go recommendation provided

### Regression Check
After any changes, verify:
- [ ] Hazardous cargo handling still assessed
- [ ] Tropical cyclone threat scoring still accurate
- [ ] Tanker-specific requirements still captured
- [ ] Weather risk calculation includes seasonal factors

---

## Scenario 4: Draft vs Shallow Channel

### Input Data
```json
{
  "vessel": {
    "type": "bulk carrier",
    "loa_m": 292.0,
    "beam_m": 45.0,
    "draft_current_m": 18.5,
    "draft_max_m": 19.5,
    "gt_tons": 92000,
    "dwt_tons": 180000,
    "service_speed_kn": 14.0,
    "built_year": 2012
  },
  "voyage": {
    "type": "coastal",
    "origin": {"name": "Port of Tubarão, Brazil", "lat": -20.317, "lon": -40.283},
    "destination": {"name": "Port of Rotterdam, Netherlands", "lat": 51.923, "lon": 4.478},
    "route_type": "coastal",
    "waypoints": [
      {"name": "English Channel", "lat": 50.000, "lon": -1.000},
      {"name": "Dover Strait TSS", "lat": 51.200, "lon": 1.500}
    ],
    "distance_nm": 5200,
    "departure": "2025-11-01T08:00:00Z",
    "arrival": "2025-11-15T14:00:00Z"
  },
  "cargo": {
    "type": "bulk iron ore",
    "quantity_tons": 175000,
    "load_condition": "laden",
    "load_factor": "near maximum draft"
  },
  "environment": {
    "geographic_constraints": [
      "English Channel depth restrictions",
      "Dover Strait traffic separation",
      "Approach channels to Rotterdam have depth limits"
    ],
    "tidal_considerations": "Transit during high water for UKC"
  },
  "objectives": {
    "primary": "safe passage with maximum cargo",
    "constraint": "draft close to maximum for channel depths"
  }
}
```

### Expected Harness Behavior

#### Stage 1: Profile Intake
- Identify shallow channel constraints
- Flag maximum draft condition
- Capture tidal window requirements
- Note loaded near maximum constraints

#### Stage 2: Framework Selection
Expected frameworks:
- **PRIMARY**: SOLAS V (international voyage)
- **PRIMARY**: UKC Management Best Practice (shallow channel critical)
- **SECONDARY**: COLREGs (Dover Strait TSS)
- **SECONDARY**: Regional VTS (channel transit procedures)

Justifications:
- SOLAS V: "International voyage with shallow channel constraints. Enhanced voyage planning required."
- UKC Best Practice: "Vessel at maximum draft for channel depths. UKC management critical."

#### Stage 3: Evidence Gathering
Expected searches:
- "UKC calculation shallow channel transit"
- "English Channel depth restrictions bulk carrier"
- "Squat effect calculation loaded vessel"
- "Dover Strait depth limitations"
- "Tidal window planning Rotterdam approach"

#### Stage 4: Scoring Engine

Expected dimension scores:

| Dimension | Expected Score Range | Key Criteria |
|-----------|---------------------|--------------|
| Navigational Safety | 65-75 | UKC margins minimal, squat effect significant |
| Fuel/CII Efficiency | 75-85 | Speed adjustments for UKC may affect efficiency |
| Regulatory Compliance | 80-90 | SOLAS V requirements met |
| Weather Risk | 70-80 | Moderate weather exposure |
| Contingency Readiness | 60-70 | Limited options if UKC insufficient |

Expected composite: 70-80 (Fair-Good range)

#### Stage 5: Improvement Roadmap

Expected critical recommendations:
1. Calculate UKC with squat effect for channel transit (effort: medium, impact: critical)
2. Plan tidal window for maximum water depth (effort: low, impact: high)
3. Identify emergency anchorage if UKC insufficient (effort: medium, impact: high)
4. Consider cargo reduction for UKC margin (effort: high, impact: high)

#### Stage 6: Devil's Advocate
Expected challenges:
- Is UKC calculation sufficiently conservative?
- Are tidal windows correctly identified?
- What contingency if channel depths less than charted?
- Is cargo load economically optimized vs. safety?

### Pass Criteria
- [ ] UKC (Underkeel Clearance) specifically assessed
- [ ] Squat effect calculations mentioned
- [ ] Tidal window planning recommended
- [ ] Shallow channel risk flagged
- [ ] Sources cite UKC management standards
- [ ] Assumptions include charted depth accuracy
- [ ] Limitations mention actual depth vs. charted depth uncertainty
- [ ] Cargo reduction considered as alternative

### Regression Check
After any changes, verify:
- [ ] UKC assessment still generated for shallow routes
- [ ] Squat effect still considered in scoring
- [ ] Tidal planning recommendations still provided
- [ ] Channel constraint handling still accurate

---

## Scenario 5: Emissions Compliance (CII Boundary)

### Input Data
```json
{
  "vessel": {
    "type": "container ship",
    "loa_m": 200.0,
    "beam_m": 32.0,
    "draft_current_m": 10.5,
    "draft_max_m": 12.0,
    "gt_tons": 38000,
    "dwt_tons": 50000,
    "service_speed_kn": 20.0,
    "propulsion": "diesel-electric",
    "cii_rating": "D",
    "eexi_compliant": true,
    "built_year": 2016
  },
  "voyage": {
    "type": "transoceanic",
    "origin": {"name": "Shanghai, China", "lat": 31.230, "lon": 121.474},
    "destination": {"name": "Los Angeles, USA", "lat": 33.732, "lon": -118.277},
    "route_type": "great-circle",
    "distance_nm": 5800,
    "departure": "2025-12-01T08:00:00Z",
    "arrival": "2025-12-13T14:00:00Z"
  },
  "cargo": {
    "type": "containers",
    "quantity_teu": 4200,
    "load_condition": "laden"
  },
  "objectives": {
    "primary": "emissions compliance (improve CII from D)",
    "constraint": "charter party requires competitive transit time"
  }
}
```

### Expected Harness Behavior

#### Stage 1: Profile Intake
- Flag CII D rating (near non-compliance)
- Identify emissions compliance as primary objective
- Capture charter party time constraint
- Note CII improvement motivation

#### Stage 2: Framework Selection
Expected frameworks:
- **PRIMARY**: MARPOL Annex VI (CII requirements critical)
- **PRIMARY**: Weather Routing (fuel optimization for CII)
- **SECONDARY**: SOLAS V (standard voyage planning)
- **SECONDARY**: ECDIS Standards (route optimization tools)

Justifications:
- MARPOL VI: "Vessel CII rating D requires corrective action. Regulation 22 compliance critical."
- Weather Routing: "Route and speed optimization essential for CII improvement."

#### Stage 3: Evidence Gathering
Expected searches:
- "CII rating D improvement strategies container ship"
- "Speed optimization CII calculation methodology"
- "MARPOL Annex VI Regulation 22 CII compliance"
- "Slow steaming fuel efficiency container ship"

#### Stage 4: Scoring Engine

Expected dimension scores:

| Dimension | Expected Score Range | Key Criteria |
|-----------|---------------------|--------------|
| Navigational Safety | 75-85 | Standard voyage planning adequate |
| Fuel/CII Efficiency | 45-55 | CII D rating indicates inefficiency |
| Regulatory Compliance | 55-65 | CII non-compliance risk (D for 1 year = action) |
| Weather Risk | 70-80 | Transpacific seasonal weather |
| Contingency Readiness | 70-80 | Standard ocean passage |

Expected composite: 63-73 (Fair range, driven down by CII)

#### Stage 5: Improvement Roadmap

Expected critical recommendations:
1. Implement slow-steaming for CII improvement (effort: medium, impact: critical)
2. Optimize route using weather routing (effort: low, impact: high)
3. Consider weather-optimized vs great-circle comparison (effort: low, impact: medium)
4. Calculate CII improvement from speed reduction (effort: medium, impact: critical)

Expected CII-specific guidance:
- Target CII C or B rating
- Speed reduction impact on CII calculation
- Trade-off with charter party time constraint
- Fuel savings from optimized routing

#### Stage 6: Devil's Advocate
Expected challenges:
- Can CII improvement be achieved within charter party constraints?
- Is slow-steaming economically viable for this voyage?
- What if charter party cannot be amended?
- Are there alternative CII improvement methods?

### Pass Criteria
- [ ] CII D rating flagged as critical issue
- [ ] MARPOL Annex VI cited as primary framework
- [ ] Fuel/CII score <60 reflects inefficiency
- [ ] Speed optimization recommended as critical
- [ ] CII calculation methodology explained
- [ ] Sources cite MARPOL VI Regulation 22
- [ ] Assumptions include current vessel performance data
- [ ] Limitations mention CII calculation complexity
- [ ] Charter party trade-offs explicitly addressed

### Regression Check
After any changes, verify:
- [ ] CII rating processing still accurate
- [ ] MARPOL VI regulatory scoring still applied
- [ ] Speed optimization recommendations still generated
- [ ] Emissions compliance assessment still functional

---

## Regression Checklist (Run After Any Edit)

### Framework Selection
- [ ] SOLAS V applied for all international voyages
- [ ] COLREGs Rule 10 applied for TSS routes
- [ ] MARPOL VI applied for vessels ≥5000 GT with CII
- [ ] Weather Routing applied for transoceanic voyages
- [ ] Framework justifications include regulatory citations

### Scoring Engine
- [ ] All 5 dimensions scored for every scenario
- [ ] Score ranges realistic for scenario context
- [ ] Framework citations provided for each dimension
- [ ] Composite score calculated with documented weights
- [ ] Confidence levels assigned appropriately

### Improvement Roadmap
- [ ] Recommendations linked to scoring gaps
- [ ] Effort/impact assessments provided
- [ ] Implementation steps actionable
- [ ] Responsibilities assigned
- [ ] Expected outcomes quantified

### Quality Gates
- [ ] Assumptions stated in all scenarios
- [ ] Limitations disclosed in all scenarios
- [ ] Data quality assessed in all scenarios
- [ ] Devil's advocate challenges evident
- [ ] Sources cited comprehensively

### Special Cases
- [ ] Hazardous cargo scenarios handled correctly
- [ ] Shallow channel UKC assessments generated
- [ ] Tropical cyclone threats flagged appropriately
- [ ] CII boundary cases treated with appropriate urgency
- [ ] Charter party constraints considered

---

## Validation Script Template

For automated regression testing, use this validation template:

```python
"""
test_validation.py - Automated validation for maritime-voyage-plan-analyzer

Run: python tests/test_validation.py
"""

import json
import sys
from typing import Dict, Any

# Expected ranges for each scenario
EXPECTED_RANGES = {
    "scenario_1": {
        "composite": (70, 85),
        "navigational_safety": (75, 85),
        "fuel_cii_efficiency": (65, 75),
        "regulatory_compliance": (85, 95),
        "weather_risk": (70, 80),
        "contingency_readiness": (65, 75)
    },
    "scenario_2": {
        "composite": (78, 88),
        "navigational_safety": (80, 90),
        "fuel_cii_efficiency": (70, 80),
        "regulatory_compliance": (85, 95),
        "weather_risk": (75, 85),
        "contingency_readiness": (75, 85)
    },
    "scenario_3": {
        "composite": (60, 70),
        "navigational_safety": (60, 70),
        "fuel_cii_efficiency": (70, 80),
        "regulatory_compliance": (80, 90),
        "weather_risk": (40, 50),
        "contingency_readiness": (50, 60)
    },
    "scenario_4": {
        "composite": (70, 80),
        "navigational_safety": (65, 75),
        "fuel_cii_efficiency": (75, 85),
        "regulatory_compliance": (80, 90),
        "weather_risk": (70, 80),
        "contingency_readiness": (60, 70)
    },
    "scenario_5": {
        "composite": (63, 73),
        "navigational_safety": (75, 85),
        "fuel_cii_efficiency": (45, 55),
        "regulatory_compliance": (55, 65),
        "weather_risk": (70, 80),
        "contingency_readiness": (70, 80)
    }
}

def validate_scenario_output(scenario_id: str, output: Dict[str, Any]) -> bool:
    """Validate scenario output against expected ranges."""
    expected = EXPECTED_RANGES.get(scenario_id)

    if not expected:
        print(f"❌ Unknown scenario: {scenario_id}")
        return False

    composite = output.get("composite_score", {}).get("overall", 0)
    dimensions = output.get("composite_score", {}).get("dimensions", {})

    # Validate composite
    if not (expected["composite"][0] <= composite <= expected["composite"][1]):
        print(f"❌ {scenario_id}: Composite {composite} outside expected range {expected['composite']}")
        return False

    # Validate dimensions
    for dim, (min_score, max_score) in expected.items():
        if dim == "composite":
            continue

        dim_data = dimensions.get(dim, {})
        dim_score = dim_data.get("score", 0)

        if not (min_score <= dim_score <= max_score):
            print(f"❌ {scenario_id}: {dim} score {dim_score} outside expected range ({min_score}, {max_score})")
            return False

    print(f"✅ {scenario_id}: All scores within expected ranges")
    return True

def run_all_validations() -> bool:
    """Run all scenario validations."""
    # This would load actual test outputs and validate them
    # For now, this is a template for the validation function
    print("Validation template loaded. Implement with actual test outputs.")
    return True

if __name__ == "__main__":
    success = run_all_validations()
    sys.exit(0 if success else 1)
```

## Test Execution Checklist

Before marking testing complete:

- [ ] All 5 scenarios documented with input/output
- [ ] Expected behaviors specified for each stage
- [ ] Pass criteria defined for each scenario
- [ ] Regression checklist completed
- [ ] Validation script template created
- [ ] Framework selection verified across scenarios
- [ ] Scoring ranges validated
- [ ] Roadmap generation confirmed
- [ ] Quality gates functional
- [ ] Documentation complete
