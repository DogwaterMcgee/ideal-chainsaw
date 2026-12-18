# Solar Print Microfactory

A dryer-sized, solar-powered 3D-print appliance for self-sufficient communities.

One self-contained unit — 27 × 27 × 39 inches, about the size of a clothes
dryer — that prints useful objects, stores dry filament, filters its own
process air, and runs on swappable solar-charged battery packs. The panel
stays outside; the appliance stays indoors.

**Mission rule: money is not the goal.** The useful metric is how many people
gain dependable footwear, repair capacity, and portable energy with the
fewest resources and the safest local workflow.

## What it makes

- Footwear — custom-fit shoes printed as a kit of panels (sole, midsole,
  upper, collar) sized to the wearer, including growing kids
- Repair and replacement parts on demand — knobs, brackets, pump parts,
  hinges, the small things supply chains fail to deliver
- Assistive devices and low-risk medical aids — splints, grips, prosthetic
  components where qualified review allows
- Tools, jigs, and learning aids for the household and workshop

## Reference design

| Subsystem | Reference point |
|---|---|
| Printer | CoreXY, 180 × 180 × 180 mm build volume |
| Enclosure | 27 × 27 × 39 in appliance, stacked zones |
| Battery packs | 2 installed × 1 kWh LiFePO4 (0.8 kWh usable each), swappable |
| Starter fleet | 4 packs (2 installed + 2 rotating) |
| Solar | 400 W external panel, ≈1.44 kWh on a reference day |
| Wall backup | 200 W charger |
| Print load | ≈120 W average → ≈12 print-hours per reference day |
| Filament | Sealed dry drawer, 2–4 spools, known traceable materials |
| Air | HEPA + activated carbon filtration, ducted exhaust option |

One pack gives about 6.7 print-hours; a reference day needs roughly two
pack swaps. Six packs cover about three sunless days. A charged pack can
also leave the appliance to run lights, phones, and small DC tools through
a protected output module.

All dimensions, loads, costs, and outputs are preliminary design
assumptions. Fabrication requires measured components, clearances, thermal
tests, and local electrical/fire review. See
[docs/plan-summary.md](docs/plan-summary.md) for the full reference numbers.

## Hard boundaries

- No shredding, washing, filament extrusion, metal powder, laser
  processing, or hydrogen inside the envelope
- No unknown, mixed, chlorinated, fluorinated, wet, or contaminated
  feedstock
- No medical-device, pressure, structural, fire-safety, brake, steering,
  lifting, or life-support claims without qualified control
- No field-built battery internals — protected, listed/certified pack and
  charging subsystems where available

## Success tests

1. **Fit** — every subsystem, service loop, barrier, filter, connector, and
   fastening point fits inside 27 × 27 × 39 in without blocking maintenance
2. **Energy** — a measured reference print day stays within the energy
   model, and pack swaps don't interrupt a print
3. **Usefulness** — the pilot solves real household problems with accepted
   parts, not demonstration objects
4. **Safety** — temperatures, smoke detection, battery isolation, exhaust
   flow, interlocks, and product-risk gates verified before unsupervised
   operation

## Repository layout

- [`docs/`](docs/) — the concept plan and design documents
- [`parts/`](parts/) — parts-sourcing checklist and component decisions
- [`cad/`](cad/) — enclosure and mechanical design files
- [`firmware/`](firmware/) — pack management, charge control, print queue
- [`ROADMAP.md`](ROADMAP.md) — phases from plan to community pilot

## Status

Planning phase. Concept plan complete (Edition 2.0, October 2026);
next step is parts sourcing and a first prototype build. Numbers in this
repo get replaced with measured values as hardware is built and tested.
