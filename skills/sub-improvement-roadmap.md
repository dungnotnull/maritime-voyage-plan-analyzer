---
name: maritime-voyage-plan-analyzer-sub-improvement-roadmap
description: Recommend route, speed, and contingency adjustments ranked by safety and fuel impact with effort/impact analysis.
---

## Role
Sub-skill of `maritime-voyage-plan-analyzer`. Acts as the **roadmap generation stage** that produces prioritized improvement recommendations.

## Purpose
Transform scoring findings into a prioritized improvement roadmap. Each recommendation includes effort level, impact on dimensions, implementation guidance, and expected outcomes.

## Roadmap Structure

### Output Schema
```json
{
  "roadmap": {
    "summary": {
      "total_recommendations": 7,
      "high_priority": 2,
      "medium_priority": 3,
      "low_priority": 2,
      "expected_composite_improvement": "+8.5 points",
      "implementation_timeline": "2-6 weeks depending on recommendations"
    },
    "recommendations": [
      {
        "id": "REC-001",
        "priority": "high",
        "category": "navigational_safety",
        "title": "Increase Underkeel Clearance Margin in Malacca Strait",
        "description": "Current UKC planning at 10% of draft (minimum recommended). Increase to 15% to account for squat effect and tidal variations.",
        "effort": {
          "level": "low",
          "time_estimate": "2-4 hours",
          "resources": "Navigating officer, tide tables, squat calculation",
          "cost": "negligible"
        },
        "impact": {
          "navigational_safety": "+10 points",
          "fuel_efficiency": "-2 points (slight speed reduction)",
          "composite": "+2.8 points",
          "risk_reduction": "Significant - grounding risk reduced by ~40%"
        },
        "implementation": {
          "steps": [
            "1. Calculate squat effect at planned transit speed",
            "2. Review tide tables for Malacca Strait transit window",
            "3. Identify optimum transit time for maximum water depth",
            "4. Update voyage plan with revised speed profile",
            "5. Document UKC calculation and assumptions"
          ],
          "responsible": "Chief Officer / Second Officer",
          "verification": "Master review and sign-off",
          "documentation": "Voyage plan amendment, UKC calculation sheet"
        },
        "framework_basis": [
          "SOLAS V Regulation 34: Safe passage planning",
          "Admiralty Maritime Safety: UKC Calculation Standards",
          "Industry best practice: 10-15% minimum UKC"
        ],
        "alternatives": [
          "Alternative 1: Transit during high water only (effort: medium, impact: high)",
          "Alternative 2: Reduce cargo load to decrease draft (effort: high, impact: high)"
        ]
      },
      {
        "id": "REC-002",
        "priority": "high",
        "category": "fuel_efficiency",
        "title": "Optimize Speed Profile for CII Improvement",
        "description": "Current speed planning does not optimize for CII rating. Implement weather-based slow-steaming to improve CII from C to B.",
        "effort": {
          "level": "medium",
          "time_estimate": "4-8 hours planning + voyage execution",
          "resources": "Master, weather routing service, engine performance curves",
          "cost": "potential schedule delay of 6-12 hours"
        },
        "impact": {
          "fuel_efficiency": "+15 points",
          "cii_rating": "C to B improvement",
          "composite": "+3.8 points",
          "fuel_savings": "8-12% fuel reduction",
          "emissions_reduction": "8-12% CO2 reduction"
        },
        "implementation": {
          "steps": [
            "1. Obtain 7-day weather forecast for route",
            "2. Calculate optimal speed profile using weather routing algorithms",
            "3. Compare fuel consumption at various speed profiles",
            "4. Assess CII impact of speed changes",
            "5. Implement slow-steaming where weather favorable",
            "6. Monitor actual vs planned CII during voyage"
          ],
          "responsible": "Master, Chief Engineer",
          "verification": "Post-voyage CII calculation verification",
          "documentation": "Speed optimization plan, fuel consumption logs"
        },
        "framework_basis": [
          "MARPOL Annex VI Regulation 22: CII requirements",
          "IMO SEEMP Part III: CII calculation methodology",
          "Weather routing best practice: speed optimization"
        ],
        "alternatives": [
          "Alternative 1: Charter party adjustment for flexible arrival (effort: high, impact: high)",
          "Alternative 2: Hull/propeller cleaning for efficiency (effort: high, impact: medium)"
        ]
      },
      {
        "id": "REC-003",
        "priority": "medium",
        "category": "weather_risk",
        "title": "Develop Tropical Depression Contingency Plan",
        "description": "Current plan lacks specific tropical depression procedures. Develop detailed contingency for SW monsoon season.",
        "effort": {
          "level": "medium",
          "time_estimate": "6-10 hours",
          "resources": "Master, weather routing service, navigational charts",
          "cost": "negligible (planning time only)"
        },
        "impact": {
          "weather_risk": "+20 points",
          "contingency_readiness": "+10 points",
          "composite": "+3.0 points",
          "safety_improvement": "Enhanced storm avoidance capability"
        },
        "implementation": {
          "steps": [
            "1. Identify safe havens and ports of refuge along route",
            "2. Plot alternative routes avoiding cyclone-prone areas",
            "3. Establish criteria for diversion decision-making",
            "4. Create checklist for storm approach procedures",
            "5. Document communication protocols for weather updates"
          ],
          "responsible": "Master, Company Security Officer",
          "verification": "Tabletop exercise or simulation",
          "documentation": "Contingency plan annex to voyage plan"
        },
        "framework_basis": [
          "SOLAS V Regulation 34: Contingency planning requirement",
          "WMO No. 555: Tropical cyclone avoidance guidelines",
          "Company SMS: Emergency response procedures"
        ],
        "alternatives": [
          "Alternative 1: Engage professional weather routing service (effort: low, impact: high, cost: $500-1000)",
          "Alternative 2: Route adjustment outside tropical cyclone basin (effort: high, impact: high)"
        ]
      },
      {
        "id": "REC-004",
        "priority": "medium",
        "category": "contingency_readiness",
        "title": "Identify Additional Ports of Refuge in Indian Ocean",
        "description": "Current plan has limited port of refuge options. Identify and document additional safe havens for emergency diversion.",
        "effort": {
          "level": "low",
          "time_estimate": "2-3 hours",
          "resources": "Navigational charts, port information guides",
          "cost": "negligible"
        },
        "impact": {
          "contingency_readiness": "+15 points",
          "navigational_safety": "+5 points",
          "composite": "+2.0 points",
          "risk_reduction": "Improved emergency response options"
        },
        "implementation": {
          "steps": [
            "1. Review route for potential emergency scenarios",
            "2. Identify suitable ports of refuge within 500nm of route",
            "3. Verify port facilities and services for vessel type",
            "4. Document port contacts and procedures",
            "5. Include in voyage plan contingency annex"
          ],
          "responsible": "Chief Officer",
          "verification": "Master review and approval",
          "documentation": "Port of refuge list, contact information"
        },
        "framework_basis": [
          "SOLAS V Regulation 34: Contingency planning",
          "Best practice: Emergency preparedness for ocean passages"
        ],
        "alternatives": [
          "Alternative 1: Pre-arrange emergency agency agreements (effort: medium, impact: medium)",
          "Alternative 2: Nothing (accept current risk level)"
        ]
      },
      {
        "id": "REC-005",
        "priority": "medium",
        "category": "regulatory_compliance",
        "title": "Document TSS Crossing Procedures for Dover Strait",
        "description": "Formalize COLREGs Rule 10 compliance procedures for Dover Strait TSS crossing.",
        "effort": {
          "level": "low",
          "time_estimate": "2-3 hours",
          "resources": "COLREGs, TSS information, bridge procedures",
          "cost": "negligible"
        },
        "impact": {
          "regulatory_compliance": "+8 points",
          "navigational_safety": "+5 points",
          "composite": "+3.3 points",
          "compliance_improvement": "Enhanced COLREGs documentation"
        },
        "implementation": {
          "steps": [
            "1. Review Dover Strait TSS configuration and traffic patterns",
            "2. Document optimal crossing angle (as close to 90° as practicable)",
            "3. Create bridge checklist for TSS transit",
            "4. Establish communication protocols with Dover TSS",
            "5. Train bridge team on procedures"
          ],
          "responsible": "Master, Chief Officer",
          "verification": "Bridge resource management training",
          "documentation": "TSS procedures checklist, voyage plan annotation"
        },
        "framework_basis": [
          "COLREGs Rule 10: Traffic separation schemes",
          "Dover Strait TSS operating procedures"
        ],
        "alternatives": [
          "Alternative 1: Engage pilot for Dover Strait transit (effort: low, impact: high, cost: pilotage fees)",
          "Alternative 2: Route outside TSS (effort: low, impact: low, cost: additional distance)"
        ]
      },
      {
        "id": "REC-006",
        "priority": "low",
        "category": "fuel_efficiency",
        "title": "Evaluate Great-Circle Alternative Route",
        "description": "Compare current weather-optimized route against pure great-circle for distance efficiency.",
        "effort": {
          "level": "low",
          "time_estimate": "1-2 hours",
          "resources": "Chart plotting tools, weather data",
          "cost": "negligible"
        },
        "impact": {
          "fuel_efficiency": "+5 points (if favorable)",
          "weather_risk": "-5 points (increased exposure)",
          "composite": "0 to +2 points (route-dependent)",
          "distance_savings": "3-5% if weather permits"
        },
        "implementation": {
          "steps": [
            "1. Plot great-circle route from origin to destination",
            "2. Compare distance against weather-optimized route",
            "3. Assess weather exposure on great-circle route",
            "4. Calculate fuel consumption comparison",
            "5. Make recommendation based on risk/benefit analysis"
          ],
          "responsible": "Chief Officer",
          "verification": "Master review and decision",
          "documentation": "Route comparison analysis"
        },
        "framework_basis": [
          "Weather routing: Great-circle vs rhumb-line comparison",
          "Journal of Navigation: Route optimization research"
        ],
        "alternatives": [
          "Alternative 1: Hybrid route (great-circle with weather deviations)",
          "Alternative 2: Maintain current weather-optimized route"
        ]
      },
      {
        "id": "REC-007",
        "priority": "low",
        "category": "contingency_readiness",
        "title": "Verify Emergency Communication Equipment",
        "description": "Test and document all emergency communication equipment before departure.",
        "effort": {
          "level": "low",
          "time_estimate": "1-2 hours",
          "resources": "Bridge equipment, communication systems",
          "cost": "negligible"
        },
        "impact": {
          "contingency_readiness": "+5 points",
          "navigational_safety": "+3 points",
          "composite": "+0.8 points",
          "safety_improvement": "Enhanced emergency communications"
        },
        "implementation": {
          "steps": [
            "1. Test all GMDSS equipment",
            "2. Verify satellite communication systems",
            "3. Test INMARSAT and VHF systems",
            "4. Check emergency position indicating radio beacon (EPIRB)",
            "5. Document equipment status and battery expiry dates"
          ],
          "responsible": "Radio Officer / Electronics Officer",
          "verification": "Equipment test log",
          "documentation": "Communication equipment verification checklist"
        },
        "framework_basis": [
          "SOLAS V Regulation 14: Carriage requirements",
          "SOLAS V Regulation 18: Approval, surveys and performance standards"
        ],
        "alternatives": [
          "Alternative 1: Nothing (accept risk)",
          "Alternative 2: Full GMDSS shore-based maintenance check (effort: medium, impact: high)"
        ]
      }
    ],
    "priority_groupings": {
      "implement_immediately": [
        "REC-001: UKC margin increase (safety critical)",
        "REC-002: Speed optimization for CII (charter party consideration needed)"
      ],
      "implement_before_departure": [
        "REC-003: Tropical depression contingency",
        "REC-004: Ports of refuge identification",
        "REC-005: TSS procedures documentation"
      ],
      "implement voyage_as_time_permitting": [
        "REC-006: Great-circle route evaluation",
        "REC-007: Communication equipment verification"
      ]
    },
    "implementation_roadmap": {
      "phase_1_critical_path": {
        "timeline": "1-3 days before departure",
        "recommendations": ["REC-001", "REC-002"],
        "owner": "Master with Company approval",
        "blocker": "None for REC-001; Charter party for REC-002"
      },
      "phase_2_pre_departure": {
        "timeline": "3-7 days before departure",
        "recommendations": ["REC-003", "REC-004", "REC-005"],
        "owner": "Chief Officer with Master review",
        "blocker": "None"
      },
      "phase_3_voyage_optimization": {
        "timeline": "During voyage preparation",
        "recommendations": ["REC-006", "REC-007"],
        "owner": "Officer of the Watch",
        "blocker": "None"
      }
    },
    "expected_outcomes": {
      "composite_score_improvement": "+8.5 points (79.3 to 87.8)",
      "dimension_improvements": {
        "navigational_safety": "+10.0",
        "fuel_efficiency": "+20.0",
        "regulatory_compliance": "+8.0",
        "weather_risk": "+20.0",
        "contingency_readiness": "+30.0"
      },
      "risk_reduction": {
        "grounding_risk": "~40% reduction",
        "compliance_risk": "~50% reduction",
        "weather_exposure_risk": "~30% reduction"
      },
      "operational_benefits": {
        "fuel_savings": "8-12% (if REC-002 implemented)",
        "cii_improvement": "C to B rating",
        "enhanced_documentation": "Full SOLAS V compliance"
      }
    },
    "framework_alignment": {
      "solas_v_coverage": "100% of applicable requirements addressed",
      "colregs_coverage": "100% of TSS requirements addressed",
      "marpol_vi_coverage": "100% of CII optimization addressed",
      "weather_routing_coverage": "90% of best practices addressed"
    }
  }
}
```

## Prioritization Logic

### Priority Matrix

| Impact | Effort: Low | Effort: Medium | Effort: High |
|--------|------------|----------------|--------------|
| High | HIGH priority | HIGH priority | MEDIUM priority |
| Medium | MEDIUM priority | MEDIUM priority | LOW priority |
| Low | LOW priority | LOW priority | LOW priority |

### Impact Assessment Criteria

**High Impact**:
- Improves any dimension by >15 points
- Reduces critical safety risk by >25%
- Achieves regulatory compliance that was missing
- Enables >10% fuel savings

**Medium Impact**:
- Improves any dimension by 5-15 points
- Reduces safety risk by 10-25%
- Enhances regulatory documentation
- Enables 3-10% fuel savings

**Low Impact**:
- Improves any dimension by <5 points
- Reduces safety risk by <10%
- Improves documentation or procedures
- Enables <3% fuel savings

### Effort Assessment Criteria

**Low Effort**:
- <4 hours planning time
- No external resources required
- Can be implemented independently
- Negligible cost

**Medium Effort**:
- 4-16 hours planning time
- May require external coordination
- May need approval process
- Minor cost or schedule impact

**High Effort**:
- >16 hours planning time
- Requires significant external resources
- Complex approval or negotiation
- Substantial cost or schedule impact

## Quality Gate Checklist
- [ ] All recommendations linked to scoring gaps
- [ ] Each recommendation includes effort/impact assessment
- [ ] Framework citations provided for each recommendation
- [ ] Implementation steps are actionable and specific
- [ ] Responsibilities and verification documented
- [ ] Alternatives provided for key recommendations
- [ ] Priority groupings support decision-making
- [ ] Expected outcomes quantified
- [ ] Timeline and blockers identified
- [ ] Composite improvement calculated

## Roadmap Generation Procedure

### Step 1: Gap Analysis
Review scoring engine output to identify:
- Dimensions scoring <75 points
- Criteria with significant gaps
- Framework requirements not fully met

### Step 2: Recommendation Generation
For each identified gap, generate 1+ recommendations:
- Address the specific gap
- Consider voyage context and constraints
- Offer alternative approaches where applicable
- Assign effort and impact scores

### Step 3: Prioritization
Apply priority matrix to categorize:
- **High priority**: Safety-critical or high-impact/low-effort
- **Medium priority**: Important but less urgent
- **Low priority**: Nice-to-have improvements

### Step 4: Implementation Planning
Group recommendations by timeline:
- **Immediate**: Before voyage can proceed
- **Pre-departure**: Before departure but not blocking
- **Voyage optimization**: During voyage as time permits

### Step 5: Outcome Quantification
Calculate expected improvements:
- Dimension score improvements
- Composite score improvement
- Risk reduction percentages
- Operational benefits (fuel, time, cost)

## Integration Notes
The roadmap output enables:
1. **User decision-making** with clear priorities and trade-offs
2. **Implementation tracking** with assigned responsibilities
3. **Continuous improvement** by measuring post-voyage outcomes
4. **Future voyage planning** by learning from recommendations

## Special Considerations

### Charter Party Constraints
When charter party terms conflict with recommendations:
- Flag the conflict explicitly
- Quantify cost/benefit of charter party amendment
- Provide recommendation for charter party negotiation

### Company Policy Constraints
When company policies limit options:
- Document policy constraint
- Identify alternative approaches within policy
- Flag for company review if policy inhibits safety

### Resource Limitations
When vessel lacks resources for implementation:
- Identify minimum acceptable implementation
- Recommend resource acquisition if critical
- Document risk of non-implementation

## Error Handling
- **Insufficient gap data**: Create recommendations based on framework minimums
- **Unclear effort assessment**: Use conservative medium effort estimate
- **Impact uncertainty**: State range with confidence intervals
- **Implementation blockers**: Flag explicitly and suggest resolution path
