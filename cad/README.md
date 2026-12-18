# CAD

Mechanical design files for the appliance: enclosure, internal zones,
pack bay, dry drawer, filter plenum, mounts, and service ports.

## Ground rules

- Outer envelope is fixed: **27 × 27 × 39 in**. Everything — connectors,
  cable bend radius, cooling gaps, rails, latches, barriers, fasteners,
  service access — must fit inside it.
- Zone heights (reference): plenum 3 in / print chamber 19 in /
  dry-tool 8 in / battery base 9 in.
- Thermal separation between print chamber, filament storage, and packs
  is a design requirement, not a preference.
- Dense packs low; tip resistance and leveling feet verified.

## Conventions

- Source files in an open format where possible (STEP + native), with
  STL/3MF exports for printable brackets and jigs
- One folder per subsystem: `enclosure/`, `pack-bay/`, `dry-drawer/`,
  `plenum/`, `mounts/`
- Dimensions in mm in CAD; inches only for the outer envelope callouts
- Concept sketches are labeled as sketches — nothing here is a fabrication
  drawing until a part is measured and fit-checked

## Status

No CAD yet. First files land when the printer and pack dimensions are
measured from real hardware (see `../parts/`).
