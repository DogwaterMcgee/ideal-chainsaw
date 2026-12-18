# Firmware

Control software for the appliance: pack management, charge control,
print queue, and the energy/production log.

## Responsibilities

- **Pack management** — slot state, precharge before contactor close,
  transfer between packs without dropping the DC bus, unlock a depleted
  pack only after isolation is confirmed
- **Charge control** — solar MPPT coordination, wall-charger fallback,
  charge limits per pack, thermal spacing awareness in the dock
- **Print queue** — job scheduling against energy budget: finish at-risk
  prints first, household essentials next, nonurgent jobs last
- **Logging** — energy in/out per pack, print-hours, jobs completed,
  faults. Records kept from day one in a form that can support funding
  applications for proven, running systems
- **Safety** — E-stop handling, smoke/temperature alarms, interlock
  checks, orderly shutdown on reserve threshold

## Ground rules

- Safety functions fail safe: loss of comms or a sensor fault means stop
  and isolate, never guess
- No raw pack terminals exposed to the user, in hardware or in software
  overrides
- The printer's own firmware stays stock where possible; this layer
  supervises power and queue, it does not reinvent motion control

## Status

No code yet. First milestone: bench prototype logging pack energy during
real prints, to replace the 120 W model with measured draw.
