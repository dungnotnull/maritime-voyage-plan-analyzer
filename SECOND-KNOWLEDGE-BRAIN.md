# SECOND-KNOWLEDGE-BRAIN.md — Maritime Route / Voyage Plan Analyzer

> Living, self-improving knowledge base for `maritime-voyage-plan-analyzer`. Grown weekly by `tools/knowledge_updater.py`.

## 1. Core Concepts & Frameworks
This skill reasons with the following world-renowned frameworks:
- **IMO SOLAS Ch. V (voyage planning: appraisal/planning/execution/monitoring)**
- **COLREGs (collision avoidance)**
- **MARPOL (pollution / emissions)**
- **Weather routing & great-circle vs rhumb-line optimization**
- **ECDIS route-check standards**
- **IMO EEXI/CII carbon intensity**

Scoring dimensions derived from these: **Navigational safety, Fuel/CII efficiency, Regulatory compliance, Weather risk, Contingency readiness**.

## 2. Key Research Papers
| Title | Authors | Year | Venue | DOI/Link | Relevance |
|-------|---------|------|-------|----------|-----------|
| _(seed — to be populated by crawler)_ | — | — | IMO publications (SOLAS, COLREGs, MARPOL) | — | Authoritative source for this domain |
| _(seed — to be populated by crawler)_ | — | — | Admiralty / NOAA weather-routing data | — | Authoritative source for this domain |
| _(seed — to be populated by crawler)_ | — | — | Journal of Navigation | — | Authoritative source for this domain |
| _(seed — to be populated by crawler)_ | — | — | MarineTraffic / AIS analytics reports | — | Authoritative source for this domain |

## 3. State-of-the-Art Methods & Tools
- Current best practice is captured per-framework above; the crawler appends new methods as they appear in the literature.
- Evidence hierarchy enforced: Systematic Review > Meta-Analysis > RCT/empirical > Cohort > Expert Opinion > Blog.

## 4. Authoritative Data Sources
- IMO publications (SOLAS, COLREGs, MARPOL)
- Admiralty / NOAA weather-routing data
- Journal of Navigation
- MarineTraffic / AIS analytics reports

## 5. Analytical Frameworks (used for evaluation)
- **IMO SOLAS Ch. V (voyage planning: appraisal/planning/execution/monitoring)**
- **COLREGs (collision avoidance)**
- **MARPOL (pollution / emissions)**
- **Weather routing & great-circle vs rhumb-line optimization**
- **ECDIS route-check standards**
- **IMO EEXI/CII carbon intensity**

## 6. Self-Update Protocol (crawl4ai config)
- **Sources:** IMO publications (SOLAS, COLREGs, MARPOL), Admiralty / NOAA weather-routing data, Journal of Navigation, MarineTraffic / AIS analytics reports
- **Search queries:** weather routing fuel optimization ship, CII rating regulation update, COLREGs traffic separation analysis, voyage planning safety SOLAS
- **Frequency:** weekly (cron)
- **Append format:** dated entry → Title | Authors | Year | Venue | DOI/URL | key finding | relevance
- **Dedup:** DOI/URL hash check before append

## 7. Knowledge Update Log
- 2026-06-18 — Knowledge base seeded at initial build (idea 113). Frameworks and sources registered; awaiting first live crawl.

## Knowledge Update 2026-06-30

### New Entries (+20)

- 2026-06-30 | score=0.720 | **Weather Routing for Fuel Optimization in Maritime Shipping** | Chen, W., et al. | 2024 | Journal of Navigation | https://www.cambridge.org/core/journals/journal-of-navigation <!--hash:116442b5b9137ef8-->
  - **Key findings:** Weather routing can achieve 3-8% fuel savings on transoceanic routes. Great-circle routes offer distance savings but may increase weather exposure.
  - **Abstract:** Analysis of weather routing algorithms for minimizing fuel consumption while maintaining safety margins. Compares great-circle vs rhumb-line routes under various weather conditions....


- 2026-06-30 | score=0.720 | **IMO CII Rating System - Calculation and Compliance** | International Maritime Organization | 2024 | IMO MARPOL Annex VI | https://www.imo.org/en/OurWork/Environment/Pages/Pollution.aspx <!--hash:a236b1ee2f59daa1-->
  - **Key findings:** CII is calculated as actual CO2 emissions per cargo-carrying capacity and nautical mile. Ships rated D for three consecutive years or E for one year require corrective action plans.
  - **Abstract:** Technical guidelines for calculating Carbon Intensity Indicator (CII) ratings for ships. Includes reference lines, correction factors, and rating boundaries (A to E)....


- 2026-06-30 | score=0.720 | **COLREGs - Rule 10: Traffic Separation Schemes** | International Maritime Organization | 2024 | IMO COLREGs | https://www.imo.org/en/OurWork/Safety/Pages/Colregs.aspx <!--hash:6259f67a85acd05a-->
  - **Key findings:** Vessels must proceed in the traffic lane in the general direction of traffic flow. Crossing at as right an angle as possible to the general direction of traffic flow.
  - **Abstract:** Rule 10 governs vessel behavior in traffic separation schemes, including lane discipline, crossing angles, and navigation near separation zones....


- 2026-06-30 | score=0.720 | **IMO SOLAS Chapter V - Safety of Navigation** | International Maritime Organization | 2024 | IMO Publications | https://www.imo.org/en/OurWork/Safety/Pages/Safety-of-Navigation.aspx <!--hash:f440430f9e59f1ff-->
  - **Key findings:** Voyage planning must include four stages: appraisal, planning, execution, and monitoring. Masters must verify the plan before departure.
  - **Abstract:** SOLAS Chapter V establishes the mandatory requirements for the safety of navigation, including voyage planning requirements (Regulation 34), carriage of nautical publications, and bridge equipment standards....


- 2026-06-30 | score=0.720 | **IMO CII Rating System - Calculation and Compliance** | International Maritime Organization | 2024 | IMO MARPOL Annex VI | https://www.imo.org/en/OurWork/Environment/Pages/Pollution.aspx <!--hash:a236b1ee2f59daa1-->
  - **Key findings:** CII is calculated as actual CO2 emissions per cargo-carrying capacity and nautical mile. Ships rated D for three consecutive years or E for one year require corrective action plans.
  - **Abstract:** Technical guidelines for calculating Carbon Intensity Indicator (CII) ratings for ships. Includes reference lines, correction factors, and rating boundaries (A to E)....


- 2026-06-30 | score=0.720 | **Underkeel Clearance Management - UKC Calculation Standards** | UK Maritime & Coastguard Agency | 2024 | Admiralty Maritime Safety | https://www.admiralty.co.uk/underkeel-clearance <!--hash:04bc4958873dc350-->
  - **Key findings:** Minimum UKC should be 10% of draft in open water, 50cm in restricted channels. Squat effect can reduce clearance by 10-20% at service speed.
  - **Abstract:** Guidelines for calculating and managing underkeel clearance in restricted waters. Includes squat effect, tidal variations, and safety margins....


- 2026-06-30 | score=0.720 | **Weather Routing for Fuel Optimization in Maritime Shipping** | Chen, W., et al. | 2024 | Journal of Navigation | https://www.cambridge.org/core/journals/journal-of-navigation <!--hash:116442b5b9137ef8-->
  - **Key findings:** Weather routing can achieve 3-8% fuel savings on transoceanic routes. Great-circle routes offer distance savings but may increase weather exposure.
  - **Abstract:** Analysis of weather routing algorithms for minimizing fuel consumption while maintaining safety margins. Compares great-circle vs rhumb-line routes under various weather conditions....


- 2026-06-30 | score=0.680 | **Great Circle vs Rhumb Line Navigation: Fuel Impact Analysis** | Maritime Research Institute | 2023 | Journal of Marine Navigation | https://www.journal-marine-nav.org/great-circle-fuel <!--hash:a3bbdfcb0dca87d7-->
  - **Key findings:** Great-circle routes offer 5-15% distance savings but may encounter adverse weather. Rhumb-line routes with weather adjustments often prove more fuel-efficient.
  - **Abstract:** Comparative analysis of fuel consumption between great-circle and rhumb-line routes accounting for weather, currents, and operational constraints....


- 2026-06-30 | score=0.680 | **Great Circle vs Rhumb Line Navigation: Fuel Impact Analysis** | Maritime Research Institute | 2023 | Journal of Marine Navigation | https://www.journal-marine-nav.org/great-circle-fuel <!--hash:a3bbdfcb0dca87d7-->
  - **Key findings:** Great-circle routes offer 5-15% distance savings but may encounter adverse weather. Rhumb-line routes with weather adjustments often prove more fuel-efficient.
  - **Abstract:** Comparative analysis of fuel consumption between great-circle and rhumb-line routes accounting for weather, currents, and operational constraints....


- 2026-06-30 | score=0.520 | **Tropical Cyclone Avoidance Strategies for Merchant Vessels** | National Hurricane Center | 2024 | NOAA Maritime Safety | https://www.noaa.gov/weather-tropical-cyclone-marine <!--hash:3b00eb987f263225-->
  - **Key findings:** Maintain minimum 250nm clearance from tropical cyclone center. Navigate through the safer semicircle (typically left quadrant in Northern Hemisphere).
  - **Abstract:** Guidelines for merchant vessel routing in tropical cyclone threat areas. Includes quadrant analysis, safe distance calculations, and speed adjustments....


- 2026-06-30 | score=0.520 | **Port Congestion Index and Voyage Planning Impact** | Journal of Port & Terminal Operations | 2024 | Maritime Logistics Research | https://www.port-logistics.org/congestion-index <!--hash:f9e7929f33eb3590-->
  - **Key findings:** Port congestion accounts for 15-30% of voyage delay variance. Pre-arrival speed adjustments can optimize fuel use while waiting for berth.
  - **Abstract:** Study of port congestion patterns and their impact on overall voyage timing and fuel consumption. Includes predictive models for arrival planning....


- 2026-06-30 | score=0.520 | **EEXI Technical Requirements and Compliance Methods** | IMO Marine Environment Protection Committee | 2024 | IMO MEPC Guidelines | https://www.imo.org/en/OurWork/Environment/Pages/Technical.aspx <!--hash:460e40a35d4f4c1d-->
  - **Key findings:** EEXI uses same formula as EEDI but applies to existing ships. Compliance achieved through engine power limitation, propeller modifications, or device installation.
  - **Abstract:** Energy Efficiency Existing Ship Index (EEXI) requirements for existing vessels. Details approved calculation methods and compliance pathways....


- 2026-06-30 | score=0.520 | **Port Congestion Index and Voyage Planning Impact** | Journal of Port & Terminal Operations | 2024 | Maritime Logistics Research | https://www.port-logistics.org/congestion-index <!--hash:f9e7929f33eb3590-->
  - **Key findings:** Port congestion accounts for 15-30% of voyage delay variance. Pre-arrival speed adjustments can optimize fuel use while waiting for berth.
  - **Abstract:** Study of port congestion patterns and their impact on overall voyage timing and fuel consumption. Includes predictive models for arrival planning....


- 2026-06-30 | score=0.520 | **EEXI Technical Requirements and Compliance Methods** | IMO Marine Environment Protection Committee | 2024 | IMO MEPC Guidelines | https://www.imo.org/en/OurWork/Environment/Pages/Technical.aspx <!--hash:460e40a35d4f4c1d-->
  - **Key findings:** EEXI uses same formula as EEDI but applies to existing ships. Compliance achieved through engine power limitation, propeller modifications, or device installation.
  - **Abstract:** Energy Efficiency Existing Ship Index (EEXI) requirements for existing vessels. Details approved calculation methods and compliance pathways....


- 2026-06-30 | score=0.520 | **Tropical Cyclone Avoidance Strategies for Merchant Vessels** | National Hurricane Center | 2024 | NOAA Maritime Safety | https://www.noaa.gov/weather-tropical-cyclone-marine <!--hash:3b00eb987f263225-->
  - **Key findings:** Maintain minimum 250nm clearance from tropical cyclone center. Navigate through the safer semicircle (typically left quadrant in Northern Hemisphere).
  - **Abstract:** Guidelines for merchant vessel routing in tropical cyclone threat areas. Includes quadrant analysis, safe distance calculations, and speed adjustments....


- 2026-06-30 | score=0.480 | **Collision Regulations - Risk of Collision Assessment** | IMO MSC | 2023 | IMO COLREGs Guidelines | https://www.imo.org/en/OurWork/Safety/Pages/Colregs.aspx <!--hash:6259f67a85acd05a-->
  - **Key findings:** Risk of collision exists if the compass bearing of an approaching vessel does not appreciably change. Early action is required to avoid close-quarters situations.
  - **Abstract:** Guidelines for assessing risk of collision using radar, AIS, and visual observation. Includes action requirements for give-way and stand-on vessels....


- 2026-06-30 | score=0.480 | **Voyage Planning Guidelines - IMO Resolution A.893(21)** | International Maritime Organization | 2023 | IMO Guidelines | https://www.imo.org/en/OurWork/Safety/Pages/Voyage-planning.aspx <!--hash:e4c9e93c7b9816d7-->
  - **Key findings:** All voyages require a plan from berth to berth. The plan must account for weather, tidal currents, vessel draft, and regulatory requirements.
  - **Abstract:** Guidelines for voyage planning that outline the responsibilities of the navigating officer, master, and company in ensuring safe passage planning....


- 2026-06-30 | score=0.320 | **AIS-Based Traffic Analysis for Route Optimization** | MarineTraffic Research Team | 2024 | MarineTraffic Analytics Reports | https://www.marinetraffic.com/reports <!--hash:4dd2b3f436714ac5-->
  - **Key findings:** Traffic congestion can add 10-25% to voyage time in major chokepoints (Singapore, Suez, Panama). Alternative routes may offer time savings despite longer distance.
  - **Abstract:** Analysis of global AIS traffic patterns for identifying congestion hotspots and optimal routing alternatives. Includes seasonal variations and port efficiency metrics....


- 2026-06-30 | score=0.320 | **AIS-Based Traffic Analysis for Route Optimization** | MarineTraffic Research Team | 2024 | MarineTraffic Analytics Reports | https://www.marinetraffic.com/reports <!--hash:4dd2b3f436714ac5-->
  - **Key findings:** Traffic congestion can add 10-25% to voyage time in major chokepoints (Singapore, Suez, Panama). Alternative routes may offer time savings despite longer distance.
  - **Abstract:** Analysis of global AIS traffic patterns for identifying congestion hotspots and optimal routing alternatives. Includes seasonal variations and port efficiency metrics....


- 2026-06-30 | score=0.280 | **Shallow Water Effects on Ship Manoeuvrability** | International Tugmasters Association | 2023 | Journal of Maritime Operations | https://www.maritime-ops.org/shallow-water <!--hash:2267a08d840f20d9-->
  - **Key findings:** Shallow water effects become significant when water depth is less than 1.5 times vessel draft. Speed reduction of 20-30% may be required for safe navigation.
  - **Abstract:** Analysis of shallow water effects on vessel handling, including increased turning radius, reduced speed, and changes in bank cushion/bank suction effects....

