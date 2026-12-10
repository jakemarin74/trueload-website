---
title: How Many Amps Does a Heat Pump Use?
seoTitle: How Many Amps Does a Heat Pump Use?
description: Typical heat pump amp draw by type, how to read MCA and MOCP on the nameplate, and which number goes into a load calculation for an existing panel.
category: panel-capacity
updated: 2026-12-10
order: 4
---

**Short answer:** a single-zone mini-split typically sits on a 15–20 amp, 240-volt circuit; a central ducted 2–4 ton heat pump on a 25–50 amp circuit. Electric resistance backup strips, if the system has them, can draw more than the heat pump itself. For a real answer, read the nameplate of the unit being installed.

## Typical circuits by type

| Equipment | Typical circuit | Approximate load |
|---|---|---|
| Single-zone mini-split | 15–20 A, 240 V | 1–3 kW |
| Multi-zone mini-split | 25–40 A, 240 V | 3–6 kW |
| Central ducted heat pump, 2–4 ton | 25–50 A, 240 V | 4–8 kW |
| Electric resistance backup strips | 30–100 A, 240 V | 5–20 kW |
| Heat pump water heater, 240 V | 30 A | up to 4.5 kW with elements on |

These are ranges for illustration. Two heat pumps of the same tonnage can differ a lot, especially between standard and inverter-driven cold-climate units.

## Reading the nameplate

The outdoor unit's nameplate gives the numbers that matter:

- **MCA, minimum circuit ampacity.** The smallest wire the circuit may use. It is built from the largest motor's rated current at 125 percent plus the other loads, so it sits above what the unit draws in normal running.
- **MOCP, maximum overcurrent protection.** The largest breaker allowed. It sets an upper bound, not a draw.
- **RLA or RLC, rated load current, for the compressor**, and **FLA, full load amps, for the fan motors.** These are the running currents of the individual parts.

A ducted system has a second nameplate on the indoor air handler, which carries its blower and any backup strips. Read both. The strips are often the largest single number on the job.

## Which number goes in the load calculation

The traditional and measured-demand methods both start from the new equipment's rating. (The 2026 edition then applies a percentage to some new loads.) In practice that means the nameplate rating, or the MCA when that is all you have, used as written. Using MCA is on the conservative side, because of the 125 percent built into it. Do not divide MCA by 1.25 to get back to a running current: that assumes the whole unit is one motor, which it never is, and it errs low.

TrueLoad uses the number exactly as you enter it, never converted, and you mark whether it is the nameplate rating or the MCA.

## Will it fit the panel?

A 100-amp service at 240 volts is 24 kW. Whether a heat pump fits depends less on the heat pump than on two other things: how much of that the home already uses at its peak, and whether backup strips come with it. [Can a 100-amp panel handle a heat pump?](/resources/guides/can-a-100-amp-panel-handle-a-heat-pump/) works through both with real numbers, and the [panel capacity calculator](/resources/calculator/) gives a quick first check.

---

Figures here are typical values for illustration. Use the nameplate data for the actual equipment, and the code edition adopted in your jurisdiction. The AHJ has the final say.
