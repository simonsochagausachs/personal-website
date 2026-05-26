---
title: "Sustainable Supply Chain Biodiesel Production from Waste Cooking Oil"
summary: "Senior Capstone Design Project and Research Topic"
#externalUrl: ""
#showSummary: true
date: 2025-04-23
weight: 10
draft: false
---

## Overview

Conventional alternatives to fossil transportation fuels often require sweeping infrastructure changes and new vehicle development. Drop-in renewable fuels like biodiesel sidestep these barriers by working with existing diesel engines and distribution networks.

This project presents a techno-economic analysis of a fully renewable biodiesel production supply chain sourced from waste cooking oil (WCO), targeting an output of 980 kg/h of biodiesel. With roughly 3 billion gallons of WCO generated annually in the US, most of which is disposed, there is a compelling feedstock opportunity.

The central design decision was to integrate enzymatic and supercritical transesterification into a single pipeline, leveraging the strengths of each method while compensating for their individual weaknesses.

---

## Process Design

### Transesterification: Two Methods, One Pipeline

| Property | Acid Catalyzed | Base Catalyzed | Supercritical | Enzymatic |
|---|---|---|---|---|
| Temperature | 1 atm, 25°C | Low | High (290–340°C) | 40–50°C |
| Yield | Low | High | Fast-decent yields | Fast-decent yields |
| Key Advantage | — | Low cost | No catalyst needed | Enzymes are reusable |
| Key Drawback | High alcohol/oil ratio, corrosion | Pre-treatment required, difficult recovery | High pressure, high cost | Slow reaction, enzyme separation required |

#### Why Ethanol Over Methanol?

| Property | 95% Ethanol (C₂H₅OH) | Methanol (CH₃OH) |
|---|---|---|
| Flash Point | −15.5°C (59.9°F) | −11°C (52°F) |
| OSHA PEL | 1,000 ppm | 200 ppm |
| Toxicity | Low | High |
| Environmental Impact | Biodegradable | Toxic to aquatic life |

Ethanol was selected as the transesterification alcohol for its significantly lower toxicity, better environmental profile, and compatibility with the enzymatic process.

### Reaction Chemistry

The transesterification reactions proceed stepwise:

```
Triglyceride   + Ethanol → Ethyl Esters + Diglyceride
Diglyceride    + Ethanol → Ethyl Esters + Monoglyceride
Monoglyceride  + Ethanol → Ethyl Esters + Glycerol
Free Fatty Acids + Ethanol → Ethyl Esters + Water
```

---

## Enzymatic Reactor

The enzymatic stage uses Thermomyces Lanuginosus Lipase immobilized on magnetic beads.

**Enzyme Properties:**
- Compatible with ethanol solvent
- Cost: $30/kg
- Reusable for up to 9 cycles
- Operating temperature: 40–50°C
- Enzyme/WCO mass ratio: 3%

**Reactor Summary:**

| Parameter | Value |
|---|---|
| Vessel volume | 180 gal |
| Max mixture volume | 150 gal |
| Cost per reactor | $6,000 |
| Number of reactors | 70 |
| Total reactor cost | $420,000 |
| Enzyme mass per batch | 12.5 kg |
| Avg enzyme cost per batch | $53 |
| Total enzyme cost per year | $39,000 |

Kinetics were modeled in MATLAB using Michaelis–Menten kinetic modeling. Enzyme recovery between batches is achieved via neodymium magnet separation with multi-cycle draining to prevent bead blockages.

---

## Supercritical (PFR) Reactor

At supercritical conditions, ethanol and oil form a single homogeneous phase, eliminating mass transfer limitations and enabling rapid conversion without a catalyst.

**Inlet Conditions:**
- Mass flow: 1,313 kg/h
- Molar flow: 9.97 kmol/h
- Temperature: 290°C
- Pressure: 200 bar
- Re = 50,000

**Reactor Geometry:**
- Total length: 40 m (13 tubes × 3 m each)
- Tube diameter: 0.1 m
- Material: Stainless Steel 316L

**Kinetic Data (First-Order Model, 48 Reactions):**

| Fatty Acid | Rate Constant k at 290°C (1/s) | Activation Energy (kJ/mol) |
|---|---|---|
| C16:0 Palmitic | 0.00775 | 170.84 |
| C18:0 Stearic | 0.0097 | 120.7 |
| C18:1 Oleic | 0.0107 | 92.6 |
| C18:2 Linoleic | 0.0128 | 143.11 |
| C18:3 Linolenic | 0.0146 | 153.4 |

### Aspen Plus Simulation

The central processing facility was modeled in Aspen Plus using a multi-method thermodynamic approach:

| Property Method | Application |
|---|---|
| Peng-Robinson with Boston-Mathias (PR-BM) | Supercritical phase |
| UNIFAC-LL | Liquid-liquid interactions |
| NRTL | Base method |

The "Aqueous Recovery" flash drum served as the simulation anchor point, with operating temperature varied to maximize profit. Key design spec targets included FAEE > 96.5%, glycerol < 0.025%, and ethanol < 0.020% in the biodiesel product.

---

## Supply Chain

WCO is collected across six geographic zones on a rotating schedule and transported to the central processing facility. The collection schedule staggers enzyme deposits and returns across zones (Mon–Sun), ensuring a continuous feedstock supply.

**Collection Fleet (6 Trucks):**

| Parameter | Value |
|---|---|
| Fuel usage | 6.5 mil/gal |
| Average speed | 35 mph |
| Driver pay | $60,000/yr |
| Hours driven/day | 8 |

**Feedstock Economics:**

| Material | Cost ($/gal) |
|---|---|
| WCO (market) | $0.50 |
| WCO (after adding) | $0.25 |
| WCO (new price) | $0.75 |

---

## Product Specifications

**Biodiesel — EN14214 Standard (Mass Basis):**

| Component | Specification |
|---|---|
| FAME | > 96.5% |
| Water | < 500 ppm |
| Ethanol | < 0.20% |
| Glycerol | < 0.25% |

**Glycerol — SRS International Standard (Mass Basis):**

| Component | Specification |
|---|---|
| Glycerin | 40–88% |
| Water | < 12% |
| Organic Residue | < 2.00% |
| pH | 4.0–9.0 |

---

## Economic Analysis

### Capital & Manufacturing Costs

| Cost Category | Value ($1k/yr) |
|---|---|
| Fixed Capital Investment | 5,600 |
| Working Capital + Startup | 480 |
| Land | 500 |
| **Total Capital** | **6,580** |

| Cost Category | Value ($1k/yr) |
|---|---|
| Raw Materials (WCO, EtOH, Enzymes) | 4,090 |
| Utilities | 720 |
| Fixed Operating Costs | 6,400 |
| **Total Cost of Production** | **10,400** |

**Revenue:**
- Biodiesel: 2,906,400 gal/yr × $4.04/gal = $11,700k/yr
- Glycerol: 201,600 gal/yr × $2.00/gal = $400k/yr
- **Gross Profit: ~$1,700k/yr**

### Project Scenarios (im = 0.15)

| Metric | Base Case | Optimistic | Pessimistic |
|---|---|---|---|
| NPW | $4.0M | $6.4M | $1.9M |
| EAW | $680k | $1.0M | $330k |
| DCFRR | 0.22 | 0.28 | 0.16 |
| ROI | 0.26 | 0.30 | 0.19 |
| BCR | 0.75 | 1.00 | 0.56 |
| Payback Period | 4 years | 3 years | 4 years |

---

## Safety & Environmental Considerations

### Safety

| Hazard | Applicable Codes |
|---|---|
| Fire & Explosion (EtOH vapor) | NFPA 1, 30, 72, 2001, 15 |
| High Temperature (290–340°C) | — |
| High Pressure (200 bar) | — |
| Chemical Handling & Storage | — |
| Personnel Safety & Training | OSHA 1910 H&I, ANSI Z117.1 |

Key design features include pressure relief valves on all flash drums, the PFR, decanter, and storage tanks; feedback-controlled booster pumps; bypass lines around heat exchangers; and system-wide integration with a venting system to prevent flammability hazards.

### Life Cycle Assessment

*Scope: 1 kg of biodiesel from WCO | Method: Recipe 2016 Endpoint (H)*

- Electricity had the largest environmental impact (global warming, toxicity, radiation, ecotoxicity)
- Waste Cooking Oil was the second largest contributor (ozone depletion, eutrophication)
- Ethanol and enzymes had minimal impacts overall
- Switching to cleaner electricity sources would substantially reduce the overall environmental burden

---

## Conclusions & Recommendations

### Conclusions

- A fully renewable biodiesel production system, independent of fossil-derived chemicals, is technically feasible.
- Integrating enzymatic and supercritical processes into one pipeline enables high biodiesel conversion.
- Economic viability depends heavily on government subsidies for renewable fuels.
- Further experimental work is needed to obtain ethanol transesterification kinetic data and a more complete P&ID-based economic model.

### Recommendations

- Investigate methanol as an alternative alcohol for the supercritical process.
- Explore a standalone supercritical ethanol process with no enzymatic stage.
- Engage auto manufacturers on developing engines optimized for pure biodiesel combustion.
