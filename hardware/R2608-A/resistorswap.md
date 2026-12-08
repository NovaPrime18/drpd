# R2608-A Resistor Package Swap Analysis (1206 → 0402)

> **JLC BOM update:** The JLC 1206 parts in this design are **250 mW**, not the schematic note's
> 0.125 W, and JLC stocks a **0402 250 mW 4.7 kΩ** part (C427244). That means R204/R205/R211/R212
> can go to 0402, R202 can use an 0805 1 W shunt, R301 can use 0805 150 V, and R103 can use
> 0603 150 V. See [footprint-shrink.md](footprint-shrink.md) for the full JLC-sourced table. The
> power/voltage arithmetic below is still valid; the “keep 1206” verdicts are superseded.

**Goal:** Shrink the board by downsizing passive resistors from 1206 to 0402 where electrically safe.

**Scope:** All 73 resistors in the Dr.PD schematic (R2608-A revision). Every resistor is currently
1206 except **R202**, which is a 2512 current-sense shunt.

**Method:** Exported the R2608-A netlist and traced every resistor pin across all six schematic
sheets (`Dr.PD.kicad_sch`, `USB Ports`, `Bus Connector and Digital IO`, `Digital Control`,
`Analog Monitor`, `PD Role Resistors`), cross-referenced against the circuit descriptions in
`docs/docs/internals/operating-principles/`. Power and voltage stress computed for the
VBUS-related networks.

---

## TL;DR

- **70 of 73 resistors can move to 0402** (or 0603 — see tradeoffs).
- **3 need a larger package:** **R202** (0805 1 W shunt), **R301** (0805 150 V), **R103**
  (0603 150 V). R204/R205/R211/R212 can use a **0402 250 mW** part.
- The "filtering" resistors are **not** a constraint — all the filtering in this design is
  low-frequency, and package parasitics are negligible there; 0402 is not electrically worse.

---

## Resistors that need special handling

| Ref | Value | Function | Constraint | Verdict |
|-----|-------|----------|------------|---------|
| **R202** | 0R005 3W | VBUS current-sense shunt (Kelvin, 2512) | Kelvin sensing / low TCR; P ≈ 180 mW at 6 A | **0805 1 W** (C2095758) |
| **R204** | 4k7 | VBUS-switch gate-drive zener current limit | Power at high VBUS (122.6 mW at 60 V) | **0402 250 mW** (C427244) |
| **R205** | 4k7 | (series with R204) | Power at high VBUS (122.6 mW at 60 V) | **0402 250 mW** (C427244) |
| **R211** | 4k7 | USDS-switch gate-drive zener current limit | Power at high VBUS (122.6 mW at 60 V) | **0402 250 mW** (C427244) |
| **R212** | 4k7 | (series with R211) | Power at high VBUS (122.6 mW at 60 V) | **0402 250 mW** (C427244) |
| **R301** | 174k | High side of VBUS divider | Working **voltage** (~57 V) | **0805 150 V** (C17493) |
| **R103** | 100k | Reverse-polarity gate pulldown | Working voltage (~48–50 V), little margin | **0603 150 V** (C2074317) |

### Why R204 / R205 / R211 / R212 are power-limited

These four sit in the VBUS switch gate-drive path. Q202/Q205 (and Q206/Q204) are back-to-back
P-FETs with a shared source node; the zener clamps the gate to that shared source, not to VBUS
directly:

```
VBUS_PROTECTED ── Q202 ── shared source ── Q205 ── VBUS_SENSE_OUT
                              │      │
                              │      └── D201 (12 V gate-source clamp)
                              └───────── gate node ── R204 ── R205 ── Q201 ── GND
```

When the switch is enabled (normal operation), the shared source sits at approximately VBUS and
the zener clamps the P-FET gate-source to 12 V, so the gate node sits at roughly `VBUS − 12 V` and
a **continuous** current flows through R204+R205 to ground. The project docs confirm this is
intentional: *"When Q201 is ON, R204 and R205 limit the current flowing through D201 and Q201 to
ground."*

| VBUS | Current | Power per 4k7 |
|------|---------|---------------|
| 20 V | 0.85 mA | 3.4 mW |
| 48 V (EPR) | 3.83 mA | **68.9 mW** |
| 60 V (max) | 5.11 mA | **122.6 mW** |

A standard 0402 is rated ~63 mW (1/16 W), so these **exceed the 63 mW limit at 48 V and above**.
However, the JLC 1206 parts in the BOM are **250 mW**, not the schematic note's 0.125 W: at 60 V
the 122.6 mW is **49% of 250 mW**, not 98%. JLC also stocks a **0402 250 mW 4.7 kΩ** part
(**C427244**, 50 V, ±1%, 51k stock), so the gate-drive pair can use 0402 with each resistor seeing
24 V and 122.6 mW.

Recommendation: use the 0402 250 mW C427244 for R204/R205/R211/R212. If you want more thermal
margin, use the 0603 250 mW C2078630 (75 V) or the 0805 250 mW C276229. Do **not** use a generic
62.5 mW 0402 here. R211/R212 are the identical network on the USDS port.

### Why R301 is voltage-limited (not power)

R301 (174k) + R302 (10k) divide VBUS down for the ADC. R301 is the high-side element:

| VBUS | Voltage across R301 | Power |
|------|--------------------|-------|
| 48 V | 45.4 V | 11.8 mW |
| 60 V | **56.7 V** | 18.5 mW |

Power is trivial, but **56.7 V exceeds the ~50 V working-voltage rating of a standard 0402**.
Use an **0805 150 V** part (**C17493**, 174k, 1%, 9.9k stock); a 1206 200 V part is only needed if
you want extra voltage margin. Do **not** use a generic 50 V 0402 here.

### R103 (borderline)

R103 pulls the reverse-polarity protection FET (Q101) gate to ground; zener D103 clamps the gate
to `VBUS − 12 V`. At 60 V VBUS the gate sits at about 48 V, so R103 sees **≈48 V** (23 mW). That is
under the 50 V 0402 rating but with essentially no margin for transients. At the ~0.5 mA operating
point the 12 V zener may clamp a little lower, pushing R103 closer to 49–50 V. Use a **0603 150 V**
part (**C2074317**, 100k, 1%, 25k stock); 0805 C103905 is a fallback.

---

## Signal-level resistors that are safe to shrink to 0402 (66 total)

All of these are signal-level — ≤ 5 V except R203/R210, which are clamped to ≤ 12 V — with
milliwatt-level power and no voltage stress. Grouped by sheet:

> **R204/R205/R211/R212 are the four additional 0402 moves:** use the 0402 250 mW C427244 described
> above. That makes **70 of 73** resistors 0402 in total.

### Analog Monitor (6)
- **R302** (10k) — VBUS divider low side
- **R303** (5k1), **R304** (10k) — CC_VSENSE mux scaling divider
- **R305** (3.24k), **R306** (10k), **R307** (1k) — TL432 1.65 V reference network

### Bus Connector & Digital IO (12)
- **R501 / R502 / R503** (10k) — 1.1 V reference divider
- **R504** (10R), **R505** (2k), **R512** (10R) — current-mirror reference / slew-rate setting
- **R506** (100k), **R507** (10R) — Q501 gate pulldown / drive
- **R508 / R509 / R510** (10k) — PWM→VREF 2nd-order active low-pass filter *(see note below)*
- **R511** (100k) — USDS_CC_EN pulldown

### Digital Control (15)
- **R601 / R602** (1k) — button series resistors to GND (RP2354 provides the internal pull-up)
- **R603 / R604** (27R) — USB D+/D− series termination *(27 Ω is required by the RP2350-family USB PHY; 0402 is fine. The RP2354A is USB 1.1 full-speed, 12 Mbps, not 480 Mbps)*
- **R605** (1k) — XOUT series
- **R606** (10R) — AVDD RC filter *(see note below)*
- **R607** (1k) — TL432 feedback resistor (ADC_VREF cathode → U605 REF)
- **R608 / R609** (300R), **R610** (10R) — U605 TL432 ADC-reference divider (REF → GND)
- **R611 / R612** (1k) — TL432 bias resistors (+5 V → ADC_VREF, in parallel)
- **R613 / R614** (5k1 5%) — USB-C HOST port CC1/CC2 pulldowns (5.1 kΩ Rd; 5% is the USB-C tolerance, not a package constraint)
- **R615** (470R) — status LED series

### Dr.PD root sheet (2)
- **R101 / R102** (10R) — SYNC port current limiting (20 R total)

### PD Role Resistors (23)
- **R401–R423** — all CC-line and logic-level (≤ 5 V), including the source pull-ups
  (R411–R416) and VCONN gate network (R417–R423). All safe.

### USB Ports (8)
- **R201** (10R), **R213** (10R) — Q201/Q203 gate drive
- **R203** (100k), **R210** (100k) — gate-source pulldowns (see ≤ 12 V note)
- **R206 / R207 / R208 / R209** (1M) — CC pulldowns *(1M in 0402 is available from major
  manufacturers, but confirm the specific part number)*

> **Note on R203 / R210:** these sit across the switch FET gate-source and are clamped to ≤ 12 V
> by the zeners, so they are well within 0402 limits.

---

## About the "filtering" resistors

The concern that some resistors "do filtering" and need the bigger package is understandable but
**does not apply here**:

- **R508/R509/R510 + C503/C504/C506** form a 2nd-order active low-pass filter (PWM → VREF for the
  BMC edge detector). The cutoff is set by the **R and C values**, not the package. This is a
  low-frequency filter; 0402 has somewhat lower parasitics, but at these frequencies the difference
  is negligible — 0402 is not worse.
- **R606** (AVDD RC filter) and **R603/R604** (USB series termination) are the same story. R603/R604
  are the 27 Ω USB full-speed series resistors required by the RP2350-family PHY; 0402 is acceptable,
  though at 12 Mbps the parasitic benefit is small.

Package size only matters for filtering at RF frequencies, which none of these are.

---

## Tradeoffs to weigh before committing

1. **Repairability.** The project docs state 1206 was a *deliberate* choice: *"Ease of repair: …
   we've used large SMD packages—typically 1206 for passive components."* Moving to 0402 buys board
   area but makes hand soldering and rework significantly harder.

2. **0603 is a strong middle ground.** For the ~66 signal-level parts, 0603 is still much smaller
   than 1206 but far easier to place/rework by hand than 0402. If repairability matters at all,
   consider 0603 for most and 0402 only where space is truly critical.

3. **Precision is not a blocker.** The schematic specifies ±1% or better; ±1% 0402 (and 0603)
   parts are widely available from Yageo, Vishay, Panasonic, etc.

4. **High-value parts.** The 1M CC pulldowns (R206–R209) exist in 0402, but verify the specific
   part/series before finalizing the BOM.

---

## Notes and assumptions

- Counts, values, and footprints were checked against the exported R2608-A netlist (169 components,
  73 resistors) and the R2608-A operating-principles docs.
- The 1206 = 0.125 W figure is the schematic's general note, but the JLC 1206 parts in the BOM are
  250 mW. At 60 V, R204/R205 dissipate 122.6 mW = 49% of 250 mW; the 0402 250 mW C427244 is the
  smallest part that still meets the power requirement.
- The RP2354A USB is USB 1.1 full-speed (12 Mbps), not 480 Mbps; the 27 Ω series resistors are still
  required by the RP2350-family PHY.
- R608/R609/R610 are the U605 TL432 ADC-reference divider, R611/R612 are its +5 V bias resistors,
  and R613/R614 are the USB-C HOST port CC pulldowns. The status LED resistor is R615 (470R).

---

## Summary table

| Category | Count | Action |
|----------|-------|--------|
| 0402 | 70 | 66 signal-level + R204/R205/R211/R212 (250 mW 0402 C427244) |
| 0603 | 1 | R103 (150 V C2074317) |
| 0805 | 2 | R202 (1 W C2095758), R301 (150 V C17493) |
| **Total** | **73** | |

R204/R205/R211/R212 use the 0402 250 mW part; a generic 62.5 mW 0402 is **not** sufficient. R202
keeps Kelvin PCB connections; the 0805 1 W shunt has a higher TCR than the original 2512 3 W part,
so re-check current-calibration accuracy.