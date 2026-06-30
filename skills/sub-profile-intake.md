---
name: maritime-voyage-plan-analyzer-sub-profile-intake
description: Capture vessel particulars, draft, route waypoints, cargo, crew, and voyage objectives with structured validation.
---

## Role
Sub-skill of `maritime-voyage-plan-analyzer`. Acts as the **intake stage** that ensures complete, validated data before framework selection.

## Purpose
Capture all required voyage parameters through structured intake. Validate completeness, flag missing critical data, and produce a schema-compliant payload for the framework selector.

## Required Data Fields

### Vessel Particulars
- **Vessel type**: Bulk carrier, tanker, container, RoRo, general cargo, passenger, LNG/LPG, offshore
- **Length Overall (LOA)**: meters
- **Beam**: meters
- **Draft (current/max)**: meters
- **Gross Tonnage (GT)**: metric tons
- **Deadweight Tonnage (DWT)**: metric tons
- **Service speed**: knots
- **Propulsion type**: Steam turbine, diesel-electric, gas turbine, LNG dual-fuel
- **CII rating (if applicable)**: A, B, C, D, E
- **EEXI compliant (yes/no)**: boolean
- **Built year**: for assessing regulatory applicability

### Voyage Parameters
- **Voyage type**: Transoceanic, coastal, short-sea, port-to-port
- **Origin waypoint**: latitude/longitude or port name
- **Destination waypoint**: latitude/longitude or port name
- **Route type**: Great-circle, rhumb-line, weather-optimized, coastal
- **Planned waypoints**: sequence of lat/lon pairs with names
- **Total distance**: nautical miles (if known)
- **Planned departure date/time**: ISO format
- **Planned arrival date/time**: ISO format
- **Sea margins**: underkeel clearance contingency percentage

### Cargo & Operations
- **Cargo type**: Bulk, liquid, container, vehicle, passenger, hazardous (IMO class if applicable)
- **Cargo quantity**: metric tons or TEU
- **Load condition**: Ballast, partial, full, laden
- **Cargo value**: (optional, for risk assessment)
- **Special cargo requirements**: Temperature, ventilation, hazardous handling

### Crew & Resources
- **Crew complement**: total number
- **Officers count**: certified deck/engine officers
- **Master's experience**: years in command
- **Navigation equipment installed**: ECDIS (type/version), ARPA radar, AIS, VDR, BNWAS
- **Chart correction status**: up to date (yes/no) and last correction date

### Voyage Objectives & Constraints
- **Primary objective**: Fuel efficiency, schedule adherence, safety priority, cost minimization
- **Secondary objectives**: (optional)
- **Time constraints**: Charter party deadlines, port opening windows
- **Speed constraints**: Environmental speed limits, canal transit requirements
- **Regulatory constraints**: Coastal state requirements, pilotage requirements, traffic schemes

### Environmental Context
- **Season**: Summer, winter, tropical cyclone season
- **Weather forecast period**: days ahead
- **Known weather hazards**: Tropical cyclones, gale warnings, fog areas
- **Traffic density areas**: High-traffic zones expected
- **Geographic constraints**: Shallow areas, narrow channels, TSS crossings, piracy risk areas

## Intake Procedure

### Step 1: Initial Request Analysis
Parse the user's request to extract what's provided and what's missing. Create a structured intake profile.

### Step 2: Missing Data Request
For each missing required field, formulate a targeted question:

**If vessel type unknown:**
> "What type of vessel is this voyage planned for? (bulk carrier, tanker, container, RoRo, general cargo, passenger, LNG/LPG, offshore)"

**If route/waypoints missing:**
> "Please provide the route details: origin point, destination point, and any intermediate waypoints (latitude/longitude or port names)."

**If cargo information missing:**
> "What type and quantity of cargo will be carried? What is the load condition (ballast, partial, full, laden)?"

**If voyage objectives unclear:**
> "What is the primary objective for this voyage? (fuel efficiency, schedule adherence, safety priority, cost minimization)"

**If environmental context missing:**
> "What environmental conditions should be considered? (season, known weather hazards, traffic density areas, shallow water areas)"

### Step 3: Validation Checks
Perform automated validation on collected data:

- **Numeric ranges**: Draft ≤ beam, LOA ≥ beam, speeds > 0 and ≤ 30 knots
- **Geographic**: Latitudes -90 to +90, longitudes -180 to +180
- **Logical**: Departure time < arrival time, origin ≠ destination
- **Regulatory**: If CII rating provided, year built must support CII (typically post 2013 for affected vessels)

Flag any validation warnings and request confirmation.

### Step 4: Schema Production
Output a structured JSON-like profile:

```json
{
  "vessel": {
    "type": "bulk carrier",
    "loa_m": 225.0,
    "beam_m": 32.3,
    "draft_current_m": 12.5,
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
    "origin": {"name": "Singapore", "lat": 1.264, "lon": 103.821},
    "destination": {"name": "Rotterdam", "lat": 51.923, "lon": 4.478},
    "route_type": "weather-optimized",
    "waypoints": [
      {"name": "Singapore Strait", "lat": 1.150, "lon": 103.800},
      {"name": "Malacca Strait", "lat": 5.000, "lon": 100.000}
    ],
    "distance_nm": 8450,
    "departure": "2025-07-15T08:00:00Z",
    "arrival": "2025-08-02T14:00:00Z",
    "sea_margin_pct": 10
  },
  "cargo": {
    "type": "bulk iron ore",
    "quantity_tons": 78000,
    "load_condition": "laden",
    "hazardous": false
  },
  "crew": {
    "complement": 22,
    "officers": 8,
    "master_experience_years": 15,
    "equipment": ["ECDIS", "ARPA radar", "AIS class A", "VDR", "BNWAS"],
    "charts_current": true
  },
  "objectives": {
    "primary": "fuel efficiency",
    "time_constraint": "charter party deadline 2025-08-05",
    "speed_constraint": "canal transit max 8kn"
  },
  "environment": {
    "season": "summer",
    "weather_forecast_days": 7,
    "known_hazards": ["SW monsoon", "possible tropical depression"],
    "traffic_zones": ["Singapore Strait", "English Channel"],
    "geographic_constraints": ["Malacca Strait traffic separation", "Dover Strait TSS"]
  },
  "metadata": {
    "intake_timestamp": "2025-07-01T10:30:00Z",
    "data_completeness": "complete",
    "assumptions": [],
    "confidence": "high"
  }
}
```

## Output Schema
The intake produces a structured profile with these sections:
- **vessel**: All vessel particulars and certifications
- **voyage**: Route, timing, distance, margins
- **cargo**: Type, quantity, characteristics
- **crew**: Manning, experience, equipment
- **objectives**: Primary/secondary goals, constraints
- **environment**: Seasonal context, known hazards
- **metadata**: Completeness tracking, assumptions, confidence

## Quality Gate Checklist
- [ ] All required vessel particulars collected
- [ ] Route information complete with at least origin and destination
- [ ] Cargo type and load condition specified
- [ ] Voyage objectives clearly stated
- [ ] Environmental context gathered
- [ ] All numeric values within valid ranges
- [ ] Geographic coordinates validated
- [ ] Schema-compliant JSON produced
- [ ] Assumptions and confidence level recorded

## Framework Application
During intake, note which frameworks will likely apply:
- **SOLAS V**: Required for all voyages (appraisal/planning/execution/monitoring)
- **COLREGs**: Applicable if route includes traffic schemes or high-traffic areas
- **MARPOL**: Applicable for emissions compliance (CII/EEXI)
- **Weather routing**: Highly relevant for transoceanic voyages or hazardous weather

Record framework applicability hints for the framework selector stage.

## Error Handling & Fallback
- **Missing critical data**: Explicitly request before proceeding
- **Ambiguous inputs**: Request clarification with examples
- **Inconsistent data**: Flag inconsistency and request resolution
- **Partial data**: Proceed with stated assumptions and confidence level

## Integration Notes
The output from this stage is consumed by `sub-framework-selector.md`. The structured profile enables:
1. Automated framework selection based on voyage characteristics
2. Evidence gathering targeted to relevant domains
3. Scoring engine to access all required parameters
4. Roadmap generation to respect operational constraints
