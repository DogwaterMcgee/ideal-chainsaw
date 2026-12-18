# Concept plan summary — Edition 2.0 (October 2026)

The dryer-sized microfactory appliance in one page of numbers. Source:
the full 19-page concept plan. Everything here is a preliminary design
assumption until hardware is measured.

## Envelope and zones

Outer size **27 × 27 × 39 in**. The solar panel and external charging dock
live outside the envelope; exhaust duct, panel cable, and wall lead exit
through defined service ports.

| Zone | Height | Contents |
|---|---|---|
| Top service / plenum | 3 in | HEPA + carbon filter, fan |
| Print chamber | 19 in | 180 mm CoreXY, sealed |
| Dry / tool section | 8 in | 2–4 spools on rollers, controls, tool drawer |
| Battery base | 9 in | Two keyed 1 kWh pack slots, protection |

Dense packs sit low for stability. The hotend and bed stay above the
material and battery zones (thermal separation).

## Energy model

- Printer + filtration average load: **120 W** (bed ≈50, hotend ≈30,
  motors/electronics ≈20, fan/controls ≈20)
- Reference print day: 12 h × 120 W = **1.44 kWh/day**
- 400 W panel × 4.5 sun-hours × 0.80 derate = **1.44 kWh/day** — solar
  matches the reference day on average (annualized planning point, not a
  daily promise; replace sun-hours/derate with local data)
- Pack: 1.0 kWh nominal LiFePO4, **0.8 kWh usable** at 80% depth of
  discharge → **≈6.7 print-hours per pack**, about **2 swaps/day**
- Charge time per pack: ≈3.5 h good sun, ≈5.3 h on the 200 W wall charger
- Fleets: 2 installed = 1.1 days autonomy; 4 starter = 2.2 days;
  6 extended ≈ 3 sunless days; 9 storm set = 5 days
- Direct solar during good sun reduces battery cycling; if all solar is
  routed through storage, expect wall backup or fewer print-hours
- Keep a community reserve — don't allocate every pack to printing

Pack protections required: BMS with cell temperature and over/under-voltage
and overcurrent protection, keyed slots with latch/fuse/precharge/contactor,
interlocks, E-stop, logging, qualified electrical review. No field-built
battery internals; no exposed raw pack terminals.

## Throughput (estimates)

- Whole shoes print as a kit of panels (outsole, midsole, upper, tongue,
  collar) on the 180 mm bed — roughly **one pair per week** per appliance
  alongside repair work
- Repair/replacement parts are the high-value, low-volume work: the printer
  wins on customized, scarce, locally needed parts, not mass identical goods
- Humanitarian unit economics from the garage-scale model: on the order of
  **$6–9 per person per year** to keep a community shod and repaired —
  estimate, to be recomputed from measured pilot data

## Cost (estimate)

First-unit build estimated at **$2,600–$4,650** depending on printer and
pack choices — above the original $2–4k target, stated honestly. Parts
decisions in `../parts/` will narrow this with real prices.

## Safety boundaries

- No shredding, washing, filament extrusion, metal powder, laser, or
  hydrogen inside the envelope
- Known, traceable feedstock only; no unknown/mixed/chlorinated/
  fluorinated/wet/contaminated material
- Filtration is not permission to recirculate every material — source
  capture, verified airflow, HEPA + carbon selected for the material,
  ducted exhaust option; unknown fumes go outdoors or the job doesn't run
- No medical-device, pressure, structural, fire-safety, brake, steering,
  lifting, or life-support claims without qualified control

## Success tests

Fit, Energy, Usefulness, Safety — defined in the repo README. The pilot
must solve real household problems with accepted parts, and safety systems
must be verified before unsupervised operation.
