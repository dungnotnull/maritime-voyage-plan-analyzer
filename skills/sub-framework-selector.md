---
name: maritime-voyage-plan-analyzer-sub-framework-selector
description: Map the voyage to the correct regulatory regime (SOLAS V, COLREGs, MARPOL, regional VTS) with explicit justification.
---

## Role
Sub-skill of `maritime-voyage-plan-analyzer`. Acts as the **framework selection stage** that maps voyage characteristics to applicable regulatory and evaluation frameworks.

## Purpose
Select the correct evaluation framework(s) based on voyage characteristics, vessel type, route geography, and operational context. Provide explicit justification for each framework selected and document framework applicability.

## Available Frameworks

### 1. IMO SOLAS Chapter V - Safety of Navigation
**Scope**: All vessels engaged on international voyages
**Key Requirements**:
- Regulation 34: Voyage planning (appraisal, planning, execution, monitoring)
- Regulation 27: Nautical charts and nautical publications
- Regulation 19: Carriage requirements for shipborne navigational equipment

**Applicability Criteria**:
- All international voyages (port-to-port between different states)
- Vessels ≥500 GT on all voyages
- Vessels of any size on international voyages

**Primary Use Cases**:
- General voyage planning validation
- Chart and publication adequacy assessment
- Navigation equipment verification

### 2. COLREGs - Convention on the International Regulations for Preventing Collisions at Sea
**Scope**: All vessels on the high seas and connected waters
**Key Requirements**:
- Rule 10: Traffic Separation Schemes (TSS)
- Rules 5-19: Steering and sailing rules
- Rules 35-37: Sound signals in restricted visibility

**Applicability Criteria**:
- Route includes Traffic Separation Schemes
- High-traffic areas or convergence zones
- Narrow channels or fairways
- Coastal navigation with heavy traffic

**Primary Use Cases**:
- TSS crossing compliance assessment
- Traffic density risk evaluation
- Collision avoidance planning validation

### 3. MARPOL Annex VI - Prevention of Air Pollution
**Scope**: Ships of 400 GT and above engaged in international voyages
**Key Requirements**:
- Regulation 22: Carbon Intensity Indicator (CII)
- Regulation 23: Ship Energy Efficiency Management Plan (SEEMP)
- EEXI technical requirements

**Applicability Criteria**:
- Vessels ≥5,000 GT (for CII)
- vessels ≥400 GT (for general MARPOL VI)
- International voyages only

**Primary Use Cases**:
- CII rating impact assessment
- Speed optimization for emissions
- Fuel efficiency evaluation
- Regulatory compliance verification

### 4. Weather Routing & Meteorological Navigation
**Scope**: All voyages subject to weather hazards
**Key Standards**:
- WMO No. 555: Manual on Marine Meteorological Services
- IMO MSC.1/Circ.1523: Guidance on weather routing
- Admiralty Routing Charts guidance

**Applicability Criteria**:
- Transoceanic voyages (>2,000 nm)
- Regions with seasonal weather hazards
- Tropical cyclone basin transit
- Seasonal severe weather (monsoons, winter storms)

**Primary Use Cases**:
- Great-circle vs weather-optimized routing
- Storm avoidance strategy validation
- Seasonal passage planning
- Weather risk assessment

### 5. Regional VTS & Coastal State Requirements
**Scope**: Territorial seas and coastal waters
**Key Requirements**:
- Regional VTS operating procedures
- Coastal state pilotage requirements
- Port state control requirements
- EEZ navigational safety requirements

**Applicability Criteria**:
- Route through territorial seas (12nm limit)
- Traffic separation schemes in coastal waters
- Mandatory pilotage areas
- VTS coverage areas

**Primary Use Cases**:
- Coastal route validation
- Pilotage requirement assessment
- VTS compliance verification
- Coastal state regulatory compliance

### 6. ECDIS Route Check Standards
**Scope**: Vessels using ECDIS for navigation
**Key Standards**:
- IHO S-52: Display standard
- IHO S-57: Data standard
- IMO MSC.1/Circ.1514: ECDIS risk assessment

**Applicability Criteria**:
- Vessels with ECDIS mandate (based on tonnage and build date)
- Routes using electronic charts
- ENC coverage areas

**Primary Use Cases**:
- Route check validation
- Chart adequacy assessment
- ENC coverage verification
- Safety contour validation

## Framework Selection Procedure

### Step 1: Analyze Voyage Profile
Review the intake profile to identify:
- **Geographic scope**: High seas, coastal, territorial seas, port approaches
- **Voyage characteristics**: Distance, duration, regions traversed
- **Vessel characteristics**: Type, tonnage, equipment, certifications
- **Environmental context**: Weather season, traffic zones, geographic constraints

### Step 2: Framework Applicability Assessment
For each available framework, determine applicability:

| Framework | Applicable | Justification | Relevance Weight |
|-----------|-----------|---------------|------------------|
| SOLAS V | Yes/No | International voyage / GT threshold | High/Medium/Low |
| COLREGs | Yes/No | TSS / traffic areas | High/Medium/Low |
| MARPOL VI | Yes/No | GT threshold / international voyage | High/Medium/Low |
| Weather Routing | Yes/No | Distance / weather exposure | High/Medium/Low |
| Regional VTS | Yes/No | Coastal / territorial waters | High/Medium/Low |
| ECDIS Standards | Yes/No | ECDIS mandate / ENC coverage | High/Medium/Low |

### Step 3: Primary Framework Selection
Select 1-2 **primary frameworks** that will drive the evaluation:

**Primary framework selection logic**:
- **SOLAS V** is always primary for international voyages (foundational)
- **COLREGs** becomes primary if route includes TSS or high-traffic zones
- **MARPOL VI** becomes primary if CII/EEXI is a voyage objective
- **Weather Routing** becomes primary for transoceanic voyages with weather exposure

### Step 4: Secondary Framework Selection
Identify **secondary frameworks** that provide supporting evaluation criteria:

- **ECDIS Standards**: Supporting when electronic navigation is primary
- **Regional VTS**: Supporting for coastal segments
- **MARPOL VI**: Supporting for environmental compliance context

### Step 5: Framework Selection Output
Produce a structured framework selection:

```json
{
  "primary_frameworks": [
    {
      "name": "IMO SOLAS Chapter V",
      "applicability": "international_voyage",
      "justification": "Voyage is international (Singapore to Rotterdam) and vessel GT 45000 exceeds 500 GT threshold for SOLAS V applicability. Regulation 34 voyage planning requirements apply.",
      "relevance_weight": 0.9,
      "key_criteria": ["voyage_planning_4_stages", "chart_adequacy", "navigation_equipment"],
      "citation": "SOLAS Chapter V, Regulation 34"
    },
    {
      "name": "Weather Routing & Meteorological Navigation",
      "applicability": "transoceanic_weather_exposure",
      "justification": "Transoceanic voyage (8450nm) through SW monsoon region with possible tropical depression. WMO No. 555 and IMO MSC.1/Circ.1523 applicable for weather routing assessment.",
      "relevance_weight": 0.85,
      "key_criteria": ["weather_avoidance", "route_optimization", "seasonal_considerations"],
      "citation": "WMO No. 555; IMO MSC.1/Circ.1523"
    }
  ],
  "secondary_frameworks": [
    {
      "name": "COLREGs",
      "applicability": "traffic_scheme_transit",
      "justification": "Route includes Singapore Strait TSS and Dover Strait TSS. COLREGs Rule 10 applies for traffic separation scheme navigation.",
      "relevance_weight": 0.7,
      "key_criteria": ["tss_compliance", "crossing_angles", "traffic_separation"],
      "citation": "COLREGs Rule 10"
    },
    {
      "name": "MARPOL Annex VI",
      "applicability": "emissions_compliance",
      "justification": "Vessel (45000 GT, >5000 GT threshold) subject to CII requirements. CII rating C indicates room for improvement on emissions efficiency.",
      "relevance_weight": 0.65,
      "key_criteria": ["cii_attainability", "speed_optimization", "fuel_efficiency"],
      "citation": "MARPOL Annex VI, Regulation 22"
    }
  ],
  "excluded_frameworks": [
    {
      "name": "Regional VTS",
      "reason": "Primary high-seas route with minimal coastal territorial navigation. VTS requirements not material for overall voyage assessment."
    }
  ],
  "metadata": {
    "selection_timestamp": "2025-07-01T10:45:00Z",
    "confidence": "high",
    "assumptions": [
      "Singapore Strait and Dover Strait TSS routes based on standard great-circle routing",
      "Vessel CII rating of C represents current efficiency level",
      "Weather exposure based on July SW monsoon climatology"
    ]
  }
}
```

## Framework Justification Template
For each selected framework, provide:

1. **Framework name and regulatory basis**
2. **Applicability determination** (why it applies)
3. **Specific criteria that will be evaluated** (what we'll assess)
4. **Regulatory citation** (authoritative reference)
5. **Relevance weight** (how important it is for this voyage)

## Quality Gate Checklist
- [ ] All applicable frameworks identified
- [ ] Excluded frameworks documented with reason
- [ ] Primary frameworks clearly distinguished from secondary
- [ ] Each framework selection includes explicit justification
- [ ] Regulatory citations provided for all frameworks
- [ ] Relevance weights assigned and justified
- [ ] Voyage-specific applicability criteria documented
- [ ] Assumptions and confidence level recorded

## Special Cases

### Coastal-Only Voyages
For voyages entirely within coastal waters (e.g., UK continental shelf):
- Primary: **Regional VTS** and **SOLAS V**
- Secondary: **COLREGs** (if TSS present)
- Weather Routing may be secondary if exposed coast

### Short Sea Trades
For short-sea voyages (e.g., North Sea, Baltic):
- Primary: **SOLAS V** and **COLREGs** (traffic density)
- Secondary: **Regional VTS** (coastal state requirements)
- Weather Routing secondary if seasonal exposure

### Tanker & Hazardous Cargo
For vessels carrying hazardous cargo:
- All standard frameworks apply
- Add **MARPOL** (Annex I for oil, Annex II for chemicals) as primary
- **Regional VTS** becomes primary for coastal transit

### Passenger Vessels
For passenger vessels and RoRo:
- **SOLAS V** is primary (enhanced requirements)
- **COLREGs** primary (traffic density)
- **MARPOL VI** secondary (emissions but not primary)

## Integration Notes
The framework selection output enables:
1. **Scoring engine** to apply correct evaluation criteria per dimension
2. **Evidence gathering** to target searches to relevant frameworks
3. **Improvement roadmap** to prioritize recommendations by framework requirements
4. **Quality gate** to verify all framework criteria were assessed

## Error Handling
- **Insufficient profile data**: Request missing information before framework selection
- **Ambiguous applicability**: State assumption and proceed with documented uncertainty
- **Multiple applicable frameworks**: Prioritize by voyage-specific relevance weights
- **No clear framework**: Default to SOLAS V (universal) and document limitation
