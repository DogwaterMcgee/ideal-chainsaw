# Roadmap

From concept plan to a community pilot. Each phase ends with evidence,
not just activity — measured numbers replace estimates as we go.

## Phase 0 — Concept plan ✅

- [x] Garage-scale system plan (Edition 1.0)
- [x] Dryer-sized appliance plan, 27 × 27 × 39 in (Edition 2.0, Oct 2026)
- [x] Energy model: 400 W panel, 1 kWh swappable packs, ≈12 print-hours/day
- [x] Safety boundaries and product-risk gates defined

## Phase 1 — Parts sourcing

- [ ] Choose the compact CoreXY printer (180 mm class) — see `parts/`
- [ ] Choose listed/certified 1 kWh LiFePO4 packs with BMS
- [ ] Solar input: 400 W panel + MPPT charge controller
- [ ] Filtration: HEPA + activated carbon, fan, ducting
- [ ] Enclosure materials and dry-filament drawer hardware
- [ ] Record every part's measured size, weight, and power draw in `parts/`

## Phase 2 — Bench prototype

- [ ] Printer running on pack power on the bench (no enclosure yet)
- [ ] Measure real average print power vs. the 120 W model
- [ ] Pack swap test: transfer without dropping the DC bus or the print
- [ ] Charge-time test: solar (≈3.5 h target) and wall (≈5.3 h target)
- [ ] First useful parts printed: repair pieces, shoe panel kit

## Phase 3 — Appliance build

- [ ] Enclosure built to 27 × 27 × 39 in with stacked zones
      (filter plenum / print chamber / dry drawer / pack bay)
- [ ] Thermal separation verified between chamber, filament, and packs
- [ ] Filtration airflow measured; exhaust route decided per material
- [ ] Interlocks, E-stop, smoke detection, battery isolation tested
- [ ] Qualified electrical/fire review before unsupervised operation

## Phase 4 — Evidence and records

- [ ] Log energy in/out, print-hours, parts accepted, failures — from day one
- [ ] 12 months of performance data kept in grant-ready form
      (government programs increasingly fund proven, running systems)
- [ ] Shoe throughput measured: pairs/week, filament per pair, fit success
- [ ] Cost per person per year recomputed from real numbers

## Phase 5 — Community pilot

- [ ] One appliance placed with a household or community node
- [ ] Local operator trained: printing, pack rotation, basic maintenance
- [ ] Shared support: design files, spare parts, material qualification
- [ ] Decide what replicates: one appliance per household vs. shared nodes

## Standing rules

- Money is not the goal; people shod, repairs done, and energy delivered are
- Known, traceable feedstock only — no mystery plastic in the appliance
- No safety-critical claims (medical, structural, pressure, fire) without
  qualified control
- Estimates are labeled as estimates until hardware proves them
