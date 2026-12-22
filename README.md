# Cast Aluminum DFM, Datum Alignment & Pressure-Boundary Checklist

A practical manufacturing engineering checklist for mechanical designers, supplier quality engineers (SQEs), and technical buyers specifying custom aluminum housings, fluid-control bodies, and structural brackets (`~50g – 20kg`) across **Billet CNC**, **Squeeze Casting (Liquid Die Forging)**, **High-Pressure Die Casting (HPDC)**, and **Closed-Die Forging**.

---

## 1. Four-Route Process Selection Matrix

Compare manufacturing routes on a **finished, verified component basis** (amortized tooling + secondary CNC setups + thermal treatment + masking + inspection), rather than comparing a raw as-cast blank against a completed billet-machined part.

| Engineering Factor | Solid Billet CNC (`6061-T6 / 7075-T6`) | Squeeze Casting (`300–1100T`, `A356 / A356.2`) | Cold-Chamber HPDC (`160–1100T`, `ADC12 / A380`) | Closed-Die Forging (`6061-T6 / 6082-T6`) |
| :--- | :--- | :--- | :--- | :--- |
| **Subsurface Integrity After CNC Machining** | Homogeneous wrought bar/plate; deep seal grooves expose no casting gas pores. | Slow laminar fill + sustained solidification pressure feeds shrinkage and limits gas entrapment at machined O-ring lands. | Dense chilled skin (~0.5–1.0 mm); deep pockets or threads cut into thick junctions can expose entrapped gas pores. | Directional wrought grain flow; high impact and cyclic fatigue resistance along flow lines. |
| **T6 Solution Heat Treatment** | Pre-tempered wrought stock; asymmetric hog-out may require stress-relief sequencing. | Compatible with **T6 solution + aging** where qualified; CNC stock allowance must account for quench distortion. | Rarely T6 solution-treated; compressed internal gas expands at solution temperatures, causing surface blistering. | Standard T6 solution and aging temper. |
| **3D Geometry, Ribs & Internal Passages** | High flexibility where cutter reach allows, at high spindle cycle time and chip waste. | Near-net 3D housings, fluid jackets, flanges, and retractable hydraulic slide-core cavities. | Highest thin-wall, deep cooling-fin, and multi-slide enclosure integration at fast shot cycles. | Constrained by solid plastic deformation and generous draft; deep cavities still require heavy CNC milling. |
| **Decorative Clear Anodizing** | Clean transparent oxide layer suitable for bright cosmetic dyeing. | ~6.5–7.5% Si produces a light-to-medium gray industrial oxide; approve physical samples first. | ~8–12% Si yields dark gray/charcoal mottling and flow streaks; prefer TCP passivation, e-coat, or powder coat. | Clean cosmetic or hard-coat anodizing comparable to wrought billet. |
| **Typical Crossover Scenario** | Prototypes, un-frozen CAD geometry, or low annual quantities without die payback. | **500–5,000+ pcs/yr** frozen 3D housings needing T6 strength or pressure-tight machined walls without billet waste. | **1,000–50,000+ pcs/yr** recurring enclosures, motor frames, reducer cases, and brackets without T6 requirement. | Solid load-path links, suspension arms, yokes, and safety hardware under uniaxial impact. |

**Further process reading:**
- [Cast the Part or Machine It from Solid? (Route & Cost Worksheet)](https://velnocast.com/resources/casting-or-machining)
- [Squeeze Casting vs. Closed-Die Aluminum Forging](https://velnocast.com/resources/squeeze-casting-vs-aluminum-forging)
- [Aluminum Squeeze Casting Envelope & 3-Process Matrix](https://velnocast.com/capabilities/squeeze-casting)

---

## 2. GD&T Datum Scheme & Secondary CNC Workholding Rules

A housing can pass isolated caliper checks on every individual diameter and still bind a rotor shaft or rock on its mounting flange.

- [ ] **Unify Assembly, CNC Fixture & CMM Datums (`A | B | C`):** Reference critical bores and sealing faces to the actual functional mounting/locating interfaces—never to a drafted, unmachined outer wall chosen merely for clamping convenience.
- [ ] **Sequence Co-Axial & Multi-Axis Bores in One Setup:** On motor frames ([motor-housing](https://velnocast.com/products/motor-housing)) and speed reducers ([gearbox-housing](https://velnocast.com/products/gearbox-housing)), bore front/rear registers or parallel shaft seats within a shared setup or common machined datum to prevent gear-mesh edge loading.
- [ ] **Account for Thin-Wall Clamping Spring-Back:** Specify whether flatness and bore roundness are evaluated free-state or restrained under simulated bolt torque.
- [ ] **Separate Cast Tolerances from Machined Fits:** Apply general casting tolerances (e.g., ISO 8062) to non-contact as-cast ribs and reserve tight geometric controls (ISO 2768 / explicit GD&T) strictly for machined interfaces.
- [ ] **Control Stock Removal Over HPDC Skins:** Keep finish CNC allowance on HPDC sealing faces uniform (typically `0.4 – 0.8 mm` per side where geometry permits) and route gates/overflows away from O-ring tracks.

Reference: [Dimensional Inspection, Datum Alignment & CMM Strategy](https://velnocast.com/quality/dimensional-inspection)

---

## 3. Cast Aluminum Surface Finishing & Functional Masking Spec

Silicon particles (`6.5% – 12% Si`) required for molten casting fluidity do not oxidize into clear Al₂O₃ during anodizing. Specify coatings and masking zones together on the 2D drawing:

| Finish System | Typical Thickness | Key Engineering Role | Mandatory Drawing Callout / Masking Rule |
| :--- | :--- | :--- | :--- |
| **Trivalent Chromate Passivation (TCP)** | `< 1 – 2 µm` | Corrosion barrier + **electrical/EMC grounding continuity** + primer base; preserves H7/g6 bore fits. | Specify applicable standard (e.g., MIL-DTL-5541 Type II / RoHS TCP) on bare internal or masked contact pads. |
| **Technical Anodizing** | `8 – 25 µm` | Integral wear/corrosion film on `A356` (medium gray); functional barrier only on high-Si alloys. | Do not reference 6061 clear-anodized appearance plaques; sign off on cast-alloy physical samples and mask tight fits. |
| **E-Coat (Electrophoretic)** | `15 – 30 µm` | Uniform thin coverage inside deep cooling fins and recessed pockets without heavy edge buildup. | Electrically insulating—mask chassis ground bosses, precision dowel/bearing bores, and fine threads. |
| **Powder Coating** | `50 – 100+ µm` | Durable exterior UV, chemical, and cosmetic finish concealing substrate flow marks after blasting. | `50–100 µm` per wall shrinks bore ID by `0.10–0.20 mm`; draw explicit dashed masking boundaries and state pre- vs. post-coat gauging. |

Reference: [Anodizing and Coating Cast Aluminum: Silicon Physics & Masking](https://velnocast.com/resources/anodizing-and-coating-cast-aluminum)

---

## 4. Subsurface Porosity vs. Functional Leak-Test Callout Template

Radiography/sectioning ([porosity-inspection](https://velnocast.com/quality/porosity-inspection)) and leak testing ([leak-testing](https://velnocast.com/quality/leak-testing)) answer different physical questions: an internal X-ray indication does not automatically leak, and a passing 2D X-ray projection can still miss a tortuous micro-channel across an O-ring land.

Instead of unmeasurable blanket drawing notes, copy and adapt this structured leak-test specification block onto pressure-retaining drawings ([valve-body](https://velnocast.com/products/valve-body), [pump-housing](https://velnocast.com/products/pump-housing), [liquid-cold-plate-housing](https://velnocast.com/products/liquid-cold-plate-housing)):

```text
LEAK TEST SPECIFICATION (FINISHED MACHINED CONDITION):
1. Tested Cavity / Boundary: [e.g., Main fluid chamber & ports P1–P4 sealed via dedicated clamping fixture]
2. Test Stage: [100% post-CNC machining, prior to impregnation or exterior powder coating]
3. Test Medium & Pressure: [Clean dry air or N2 at X.X bar gauge (XXX kPa)]
4. Cycle Timings: [Fill XX s | Stabilization XX s | Measurement XX s at ambient 20 ± 5 °C]
5. Acceptance Limit: [Max allowable leak rate <= X.X sccm (or pressure decay <= XX Pa over measurement window)]
6. Non-Conforming Disposition: [Quarantine lot; recovery/impregnation permitted only with written buyer engineering approval]
```

---

## 5. Five-Point Existing Die Transfer-Tooling Intake Check

Relocating an existing cold-chamber HPDC die (`160T – 1100T`) is feasible when machine interfaces match; converting an existing high-velocity HPDC die directly to squeeze casting (`300T – 1100T`) rarely works without runner/gate rework because atomized thin gates freeze before solidification pressure can feed thick sections ([existing-die-squeeze-casting](https://velnocast.com/resources/existing-die-squeeze-casting)).

| Check # | Engineering Interface Verified | Minimum Intake Evidence Needed (No Full 3D Die CAD Required Up Front) |
| :--- | :--- | :--- |
| **01** | **Press Tonnage & Platen Envelope** | Overall die dimensions (`L × W × Shut Height`), die weight, and prior press clamping tonnage. |
| **02** | **Shot-End & Locating Ring** | Platen-face photos showing stationary locating ring diameter and shot-sleeve center/offset. |
| **03** | **Ejection & Hydraulic Core Pulls** | Photos of moving half, hydraulic core-cylinder ports, limit-switch connectors, and cooling manifolds. |
| **04** | **Cavity, Parting-Line & Insert Health** | Close-up cavity/shut-off photos, approximate shot-count history, and spare wear-pin/insert inventory. |
| **05** | **Trial Shot, CNC Fixture & CMM FAI** | 1–2 last-off approved castings, controlled 2D/3D finished-part drawings, and prior CMM report ([tooling](https://velnocast.com/capabilities/tooling)). |

---

## 6. Pre-RFQ Package Release Checklist (Copy into PLM / PR Review)

- [ ] **Revision Match:** 3D `STEP` model and 2D `PDF` drawing carry the exact same revision code; governing document is stated if tolerances/notes take precedence.
- [ ] **Supply Scope Isolation:** Assembly STEP files clearly list which sub-components are quoted vs. reference-only mating parts.
- [ ] **Alloy & Thermal State:** Specified grade (`ADC12`, `A380`, `A356-T6`, etc.) matches the intended casting route—or service loads/temperatures are stated for DFM recommendation.
- [ ] **Volume Transparency:** Both **initial pilot/release batch quantity** and **estimated annual demand** are provided so tooling cavity count and fixture automation are sized realistically.
- [ ] **Masking & Cosmetic Map:** Zone A/B/C cosmetic faces, masked fits/threads/grounding pads, and pre- vs. post-coating tolerance rules are marked.
- [ ] **Ballooned FAI Scope:** Critical-to-quality (CTQ) dimensions (`5–12` key features), X-ray zones, OES chemistry, and leak-test criteria are explicitly identified for First Article Inspection.

Full interactive buyer checklist: [RFQ Drawing Checklist](https://velnocast.com/resources/rfq-drawing-checklist)

---

## Maintainer & Technical Reference

Curated by the manufacturing engineering team at **[VelnoCast](https://velnocast.com)** (*Custom Aluminum Castings & Precision Machined Parts Supplier*, Qingdao, China — `160T–1100T` Cold-Chamber HPDC · `300T–1100T` Squeeze Casting · Precision Secondary CNC Machining · ISO 9001 & IATF 16949 [excl. Clause 8.3] certified partner manufacturing facilities).

- Engineering Knowledge Base: [https://velnocast.com/resources](https://velnocast.com/resources)
- Shop-Floor Machining & CMM Metrology Clips: [YouTube @VelnoCast](https://www.youtube.com/@VelnoCast)
- Drawing DFM Review / Mutual NDA Request: [https://velnocast.com/rfq](https://velnocast.com/rfq) (`velnocast@gmail.com`)
