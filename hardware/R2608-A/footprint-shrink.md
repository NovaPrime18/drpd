# R2608-A Footprint Shrink Analysis (All Components)

**Goal:** Find the smallest JLC-stocked footprint for every component on the R2608-A board, staying
with the same part or the same part family.

**Scope:** All 169 components: 73 resistors, 33 capacitors, 18 U-designators (16 ICs plus the two
SI2301 P-FETs U403/U404), 14 Q transistors, 8 diodes, 12 test points, 3 USB-C connectors, 2 banana
terminals, 2 BNCs, 2 switches, 1 SWD header, and 1 LED.

**Method:** Exported the R2608-A netlist from `Dr.PD.kicad_sch`, resolved every LCSC/MPN field,
and queried the Konnect MCP JLCPCB database (v0.14.1, 832,526 parts) with
`get_jlcpcb_part`, `search_jlcpcb_parts`, and `suggest_jlcpcb_alternatives`. Package areas are
nominal body sizes and do not include pads, courtyards, or routing.

---

## Read this first: two data issues

1. **C15008 is 100 µF, not 100 nF.** All 22 “100n” capacitors (C301–C303, C401–C402, C501–C508,
   C601–C602, C611–C617) carry the LCSC/MPN code **C15008**, which the JLC database describes as
   **100 µF 6.3 V X5R**. That is a 1000x value mismatch between the schematic value and the BOM
   part. Resolve this before changing any capacitor footprint:
   - If the design intent is **100 nF**, the 0402 candidate in this report is **C1525**
     (100 nF 16 V X7R, Basic, 42M stock).
   - If the BOM is correct and the part really is **100 µF**, the smallest same-part package is
     **0805 C141660** (100 µF 6.3 V X5R), and the 5 V rails are at 79% of the 6.3 V rating —
     right at the usual 80% derating limit.
2. **The 1206 resistor note is conservative.** The schematic says “1206 .125W”, but the JLC 1206
   resistor parts in the BOM are **250 mW**. At 60 V, R204/R205 dissipate 122.6 mW = **49% of
   250 mW**, not 98%. That makes a 0402 **250 mW** resistor viable for the gate-drive divider.

### History check: C15008 is wrong in every revision

This is not an R2608-A regression. The same 22 refs/value/MPN combination is present in every
published schematic:

| Revision | 100n capacitors | MPN | Total capacitors |
|---|---:|---|---:|
| R2601-B | 22 | C15008 (100 µF 6.3 V X5R) | 30 |
| R2603-A | 22 | C15008 (100 µF 6.3 V X5R) | 30 |
| R2605-A | 22 | C15008 (100 µF 6.3 V X5R) | 33 |
| R2608-A | 22 | C15008 (100 µF 6.3 V X5R) | 33 |

The 22 refs are identical in all four: **C301–C303, C401–C402, C501–C508, C601–C602,
C611–C617**. R2605-A and R2608-A add C201/C202 (10 nF) and C509 (220 pF); the 100 nF group did
not change. The other capacitor groups (10 nF, 15 pF, 1 µF, 220 pF, 22 µF, 2.2 µF, 4.7 µF) have
MPNs that match their schematic values; the mismatch is isolated to the 22 100 nF positions.

Git history confirms the error was introduced with each revision and never corrected:

- `d185f07` — Add R2601-B schematics
- `0d6531b` — Add R2603-A schematics
- `b3df309` — Release 0.9.17 / R2605-A documentation
- `ce1fffc` — R2608-A documentation and schematics

`git log -S C15008 -- hardware` returns only those four commits; no commit replaces C15008 with a
100 nF part. The schematic value fields show **100n** at those positions, confirming that 100 nF is
the design intent and the MPN/BOM field is the error. The BMC filter positions make this
unambiguous: C503/C504/C506 sit with 10 kΩ resistors, so 100 nF gives a ~160 Hz cutoff, while
100 µF would give ~0.16 Hz and break the edge-detector reference filter. Treat this as a
long-standing library/BOM bug, not a new R2608-A issue.

---

## TL;DR

- **Capacitors:** 31 of 33 can use **0402**; the two 22 µF parts can use **0603**; a real 100 µF
  part needs **0805**.
- **Resistors:** 70 of 73 can use **0402** (including R204/R205/R211/R212 with a 250 mW 0402);
  R103 → **0603**, R301 → **0805**, R202 → **0805 1 W**.
- **ICs:** 74HC4051 → **DHVQFN-16**; TLC2272 and INA240 → **TSSOP-8**; RS2057 → **SC-70-6**;
  keep TLV74311 (X2SON stock too low), AMS1117 (thermal check), and RP2354A.
- **Transistors:** DMP6023 → **PowerDI3333-8**; L2N7002 → **SC-70 or DFN-4 1x1**;
  SS8050/S8550 → **SOT-323**; keep SI2301.
- **Connectors, crystal, switches, LED, test points:** keep; no smaller same-family JLC part.
- Rough package-area reduction: **~6.9 cm²** before routing and keepout penalties.

---

## Capacitors (33)

All capacitors are currently 1206. The circuit voltages are ≤12 V (C201/C202 gate-source) and
mostly ≤5 V, so 16 V or 25 V parts are adequate unless noted. “Absolute smallest” is the smallest
JLC-stocked package found; “Recommended” is the practical choice for a repairable instrument.

| Refs | Value | Current | Absolute smallest | Recommended | Notes |
|---|---|---|---|---|---|
| C301–C303, C401–C402, C501–C508, C601–C602, C611–C617 (22) | 100n | 1206 | 0201 10 V X7R **C161494** (9.4k) | **0402 16 V X7R C1525** (Basic, 42M) | C15008 is actually 100 µF; resolve first. If 100 µF, use 0805 C141660. |
| C201, C202 (2) | 10n | 1206 | 0201 25 V X5R **C1322347** (15k) | **0402 50 V X7R C15195** (Basic, 5.5M) | Across P-FET gate-source; each sees 12 V max. 0402 50 V gives more margin than 0201 25 V. |
| C603, C606 (2) | 15p | 1206 | 0201 50 V C0G **C161407** (5.9k) | **0402 50 V C0G C1548** (Basic, 1.4M) | Crystal load caps; the current 1 kV rating is unnecessary. 50 V is plenty. |
| C609, C610 (2) | 1µ | 1206 | 0201 10 V X5R **C170153** (146k) | **0402 16 V X5R C29266** (1.4M) | 3.3 V / 1.1 V rails; 16 V gives ample derating. |
| C509 (1) | 220p | 1206 | 0201 50 V C0G **C161418** (117k) | **0402 50 V C0G C22401934** (6.8k) | CC-line node; current 1 kV rating is unnecessary. |
| C605, C607 (2) | 22µ | 1206 | 0603 16 V X5R **C2762594** (1.36M) | **0603 16 V X5R C2762594** (or 0805 25 V X5R C45783 Basic) | 5 V / 3.3 V rails; 16 V is enough. 0603 is the smallest JLC-stocked 22 µF. |
| C608 (1) | 2µ2 | 1206 | 0201 10 V X5R **C2846676** (58k) | **0402 16 V X5R C170151** (1.1M) | AVDD 3.3 V rail. |
| C604 (1) | 4µ7 | 1206 | 0201 6.3 V X5R **C335103** (271k) | **0402 6.3 V X5R C157354** (43k) | +1V1 rail; 6.3 V is ample. |

**Capacitor notes**

- The 0402 100 nF **C1525** is Basic and has 42M stock; it is the best default for all 100 nF
  positions if the intended value is 100 nF.
- The 0402 10 nF **C15195** and 15 pF **C1548** are Basic; the 220 pF **C22401934** and
  4.7 µF **C157354** are Extended.
- 0201 parts are the absolute smallest but are Extended, harder to inspect and rework, and not
  recommended for a device that advertises repairability. Use 0402 unless area is critical.
- The 22 µF 0603 **C2762594** is 16 V, not 25 V; at 5 V this is 31% of rating and is fine. If you
  want the original 25 V rating, use the 0805 **C45783** (Basic, 25 V).

---

## Resistors (73)

The current BOM uses 1206 250 mW 200 V ±1% parts for all resistors except R202. The JLC 1206
parts are **250 mW**, not the schematic note's 0.125 W. The 0402 parts below are 62.5 mW / 50 V
unless noted; that is sufficient for every signal-level position.

### Signal-level resistors → 0402

| Value | Refs | 0402 candidate | Notes |
|---|---|---|---|
| 10 Ω | R101, R102, R201, R213, R417, R418, R504, R507, R512, R606, R610 (11) | **C25077** (Basic, 2.7M) | R101/R102 are the SYNC-port limiters; verify the SYNC port current. 62.5 mW is fine up to ~79 mA. |
| 100 Ω | R423 (1) | **C25076** (Basic, 8.0M) | VCONN source resistor; low current. |
| 1 kΩ | R307, R406, R407, R601, R602, R605, R607, R611, R612 (9) | **C11702** (Basic, 25M) | All logic/reference level. |
| 10 kΩ | R302, R304, R306, R501, R502, R503, R508, R509, R510 (9) | **C25744** (Basic, 25M) | Divider/filter values; 0402 does not change the filter. |
| 100 kΩ | R203, R210, R401, R402, R405, R408, R409, R410, R419, R420, R421, R422, R506, R511 (14) | **C25741** (Basic, 12.5M) | R203/R210 see 12 V gate-source; 50 V rating is fine. R103 is separate (see below). |
| 4.7 kΩ | R414, R416 (2) | **C25900** (Basic, 13.4M) | Signal-level; R204/R205/R211/R212 are separate (see below). |
| 1 MΩ | R206–R209 (4) | **C26083** (Basic, 3.6M) | CC bleed resistors; 0402 1 MΩ is widely available. |
| 27 Ω | R603, R604 (2) | **C25100** (Extended, 472k) | USB full-speed series termination; 27 Ω is required by the RP2350-family PHY. |
| 5.1 kΩ | R303, R403, R404 (3) | **C25905** (Basic, 6.0M) | CC sink resistors; 1% is within the USB-C Rd tolerance. |
| 36 kΩ | R411, R413 (2) | **C2930004** (Extended, 868k) | Source-role pull-up network. |
| 300 Ω | R608, R609 (2) | **C25102** (Preferred, 394k) | ADC-reference divider. |
| 12 kΩ | R412, R415 (2) | **C25752** (Basic, 677k) | Source-role pull-up network. |
| 2 kΩ | R505 (1) | **C4109** (Basic, 9.0M) | Current-mirror reference. |
| 3.24 kΩ | R305 (1) | **C11457** (Extended, 72k) | 1.65 V reference divider. |
| 470 Ω | R615 (1) | **C25117** (Basic, 2.4M) | Status LED. |
| 5.1 kΩ 5% | R613, R614 (2) | **C25905** (Basic, 1%, 6.0M) | Use 1% instead of 5%; it meets the USB-C Rd tolerance with better margin. |

### Constrained resistors → 0402 / 0603 / 0805

| Refs | Value | Current | Smallest | Candidate / stock | Notes |
|---|---|---|---|---|---|
| R204, R205, R211, R212 (4) | 4k7 | 1206 | **0402 250 mW** | **C427244** (4.7k, 50 V, 250 mW, 1%, 51k) | Each sees 24 V and 122.6 mW at 60 V — 49% of 250 mW. A 62.5 mW 0402 would fail; use the 250 mW part. 0603 250 mW C2078630 (75 V) if you want more margin. |
| R301 (1) | 174k | 1206 | **0805 150 V** | **C17493** (174k, 150 V, 125 mW, 1%, 9.9k) | Sees 56.7 V at 60 V; 0402 50 V is not acceptable. 0603 150 V C400654 exists but only 6 in stock. |
| R103 (1) | 100k | 1206 | **0603 150 V** | **C2074317** (100k, 150 V, 250 mW, 1%, 25k) | Sees ~48–50 V at 60 V; 0402 50 V has no margin. 0805 C103905 is a fallback. |
| R202 (1) | 0R005 3W | 2512 | **0805 1 W** | **C2095758** (5 mΩ, 1 W, ±1%, ±110 ppm/°C, 6.0k) | At 6 A, P = 180 mW; 1 W is ample. Keep Kelvin PCB connections. TCR is ±110 ppm/°C vs the original ±50 ppm/°C, so re-check current-calibration accuracy. 0603 1 W C914094 is smaller but its continuous-current rating needs verification. |

**Resistor notes**

- The 0402 62.5 mW parts are 50 V; all signal-level positions are ≤12 V, so voltage is fine.
- R204/R205/R211/R212 are the only resistors that need a high-power 0402. The 250 mW part is
  Extended, but it removes the 1206 from the gate-drive network.
- R202 can shrink from 2512 to 0805 1 W because the actual dissipation is only 180 mW. Check the
  shunt's temperature rise and keep the Kelvin sense traces.
- The 27 Ω R603/R604 are required by the RP2350-family USB PHY; 0402 is acceptable at 12 Mbps.

---

## ICs (18)

| Refs | Part | Current | Smallest same-family | Candidate / stock | Notes |
|---|---|---|---|---|---|
| U301, U501 (2) | TLC2272CDR | SOIC-8 | **TSSOP-8** | **C35476** TLC2272CPWR (4.6k) or **C882750** TLC2272IPWR (2.2k) | Same dual op-amp, smaller package. Stock is limited; check reel availability. |
| U303 (1) | INA240A2DR | SOIC-8 | **TSSOP-8** | **C129949** INA240A2PWR (239) or **C544529** INA240A2QPWRQ1 (1.2k) | Same current-sense amplifier. The Q1 variant has better stock. |
| U302, U401, U402 (3) | 74HC4051D,653 | SO-16 | **DHVQFN-16 (2.5x3.5)** | **C128429** 74HC4051BQ,115 (39k) | Same 8:1 mux family; biggest area win. TSSOP-16 C179325 is an alternative if QFN is undesirable. |
| U502 (1) | COS3202SR | SOP-8 | **keep SOP-8** | — | No smaller same-family JLC part found. |
| U503, U504, U505 (3) | RS2057XH | SOT-23-6 | **SC-70-6** | **C237027** RS2057XC6 (4.2k) | Same 2:1 analog switch. |
| U304, U605 (2) | TL432B 0.5% | SOT-23-3 | **keep SOT-23** | — | No smaller same-family JLC part found. |
| U604 (1) | TLV74311PDBVR | SOT-23-5 | **X2SON-4 1x1** | **C485148** TLV74311PDQNR (11) | Same LDO, much smaller, but only 11 in stock — not viable for production. Keep SOT-23-5. |
| U602 (1) | AMS1117-3.3 | SOT-223 | **SOT-89** | **C20628883** (34k) | Same LDO family; smaller footprint but worse thermal resistance. Keep SOT-223 if the 3.3 V load can approach 1 A. |
| U603 (1) | RP2354A | QFN-60 7x7 | **keep QFN-60** | — | No smaller package for this MCU. |
| U601 (1) | ABM8-272-T3 | 3225 | **keep 3225** | — | Same-family 2520/2016 not found; a smaller crystal would be a different family. |
| U403, U404 (2) | SI2301 | SOT-23 | **keep SOT-23** | — | No smaller same-family JLC part found. |

---

## Transistors and diodes (22)

| Refs | Part | Current | Smallest same-family | Candidate / stock | Notes |
|---|---|---|---|---|---|
| Q101, Q202, Q204, Q205, Q206 (5) | DMP6023LE-13 | SOT-223 | **PowerDI3333-8** | **C461094** DMP6023LFGQ-7 (2.7k) or **C672173** DMP6023LFGQ-13 (2.0k) | Same 60 V P-FET family; 7.7 A, 2.1 W. Verify thermal and pinout. |
| Q201, Q203, Q401, Q402, Q501 (5) | L2N7002SLLT1G | SOT-23 | **SC-70** or **DFN-4 1x1** | **C2912011** L2N7002KWT1G (6.2k, 380 mA) or **C2912012** L2N7002KX4T5G (3.6k, 410 mA) | Same 60 V N-FET family. SC-70 is easier to assemble; DFN-4 is the smallest. |
| Q502, Q505 (2) | S8550 | SOT-23 | **SOT-323** | **C109069** SS8550 (9.0k, 1.5 A) | Same PNP family; smaller package, lower power rating (200 mW). |
| Q503, Q504 (2) | SS8050 | SOT-23 | **SOT-323** | **C109068** SS8050 (53k, 1.5 A) | Same NPN family; 250 mW. |
| D101, D102 (2) | IP4292CZ10 | DFN2510 | **keep DFN2510** | — | Already a small 2.5x1.0 mm ESD array. |
| D103, D201, D202 (3) | BZX84C12 | SOT-23 | **keep SOT-23** | — | No smaller same-family 12 V zener found. |
| D301 (1) | SMF60A | SOD-123FL | **keep SOD-123FL** | — | Already the small-flat variant; SOD-123 would be larger. |
| D501, D601 (2) | LESDA6V1W5T1G | SC-88A | **keep SC-88A** | — | No smaller same-family JLC part found. |

---

## Connectors, electromechanical, and test points (23)

| Refs | Part | Current | Recommendation | Notes |
|---|---|---|---|---|
| USB201, USB202, USB601 (3) | USB-C 16P 2MD 073 | SMD right-angle | **keep** | The footprint is set by the USB-C mating interface; a smaller body would be a different connector family. |
| CN101, CN102 (2) | Banana terminals | TH | **keep** | Mechanical interface. |
| RF101, RF102 (2) | BNC DOSIN-801-0051 | TH | **keep** | Mechanical interface. |
| SW601, SW602 (2) | TS-1088 4x3 mm | SMD | **keep** | No smaller same-family tactile switch found. |
| J601 (1) | SWD 1x03 2.54 mm | TH | **keep** | Could use 1.27 mm, but that is a different connector family and changes the debug cable. |
| LED601 (1) | KT-0603R | 0603 | **keep** | A 0402 red LED exists, but it is a different family; keep unless area is critical. |
| TP301–TP307, TP601–TP605 (12) | 2.54 mm 2-pad test points | TH | **keep** | Test points are mechanical/debug features; smaller SMD test points are possible but are a different family. |

---

## What cannot shrink, and why

- **RP2354A (U603):** only the QFN-60 7x7 package is available for this MCU.
- **USB-C, BNC, banana, SWD, tactile switches:** the footprint is the mechanical interface.
- **SI2301 (U403/U404), BZX84C12 (D103/D201/D202), LESDA6V1W5T1G (D501/D601),
  SMF60A (D301), IP4292CZ10 (D101/D102):** no smaller same-family JLC part found.
- **COS3202SR (U502), TL432B (U304/U605):** no smaller same-family part found.
- **TLV74311 (U604):** the X2SON-4 variant exists but has only 11 in stock.
- **AMS1117 (U602):** SOT-89 is smaller but thermally worse; keep SOT-223 if the load can
  approach 1 A.

---

## Sourcing notes

- **Prefer Basic parts.** C1525 (100 nF), C15195 (10 nF), C1548 (15 pF), C25900 (4.7 kΩ),
  C25741 (100 kΩ), C25077 (10 Ω), C25076 (100 Ω), C11702 (1 kΩ), C25744 (10 kΩ),
  C26083 (1 MΩ), C25905 (5.1 kΩ), C25752 (12 kΩ), C4109 (2 kΩ), C25117 (470 Ω), and
  C45783 (22 µF 0805) are Basic.
- **Extended parts** add a JLCPCB setup fee per unique part. The 0201 capacitors, C427244,
  C17493, C2074317, C2095758, and most of the IC/transistor candidates are Extended.
- **Stock is not a design guarantee.** Check stock at order time; INA240A2PWR (239),
  TLC2272CPWR (4.6k), TLV74311PDQNR (11), and C17493 (9.9k) are the tighter ones.
- **0201 is the absolute smallest, but it is not the practical choice.** It is Extended,
  difficult to inspect/rework, and conflicts with the project's “ease of repair” principle.
  The 0402 recommendations are the intended sweet spot.

---

## Suggested order of work

1. **Resolve C15008** — decide whether the 22 “100n” positions are 100 nF or 100 µF. This changes
   the capacitor BOM and the 5 V derating check.
2. **Adopt the 0402 passives** — 100 nF C1525, 10 nF C15195, 15 pF C1548, 220 pF C22401934,
   1 µF C29266, 2.2 µF C170151, 4.7 µF C157354; 22 µF C2762594 (0603).
3. **Adopt the 0402 resistor set** — the signal-level parts plus the 250 mW 4.7 kΩ C427244 for
   R204/R205/R211/R212.
4. **Move R301 to 0805 150 V C17493, R103 to 0603 150 V C2074317, R202 to 0805 1 W C2095758.**
5. **Respin the ICs/transistors only after verifying pinouts and thermals** — 74HC4051BQ,
   TLC2272CPWR, INA240A2PWR, RS2057XC6, DMP6023LFGQ, L2N7002KWT1G, SS8050/SS8550 SOT-323.
6. **Re-run ERC/DRC, update 3D models and assembly drawings, and re-check JLCPCB stock/assembly
   rules** before ordering.

---

## Approximate package-area savings

Using nominal body sizes (not pads/courtyards). The capacitor rows assume the 22 “100n” positions
are really 100 nF; if C15008 is really 100 µF, those 22 parts are 0805 and the 0402 area saving is
overstated.

| Change | Area saved |
|---|---:|
| 22 × 100 nF 1206 → 0402 | 101.6 mm² |
| 66 × signal resistors 1206 → 0402 | 304.9 mm² |
| 4 × 4.7 kΩ gate-drive 1206 → 0402 250 mW | 18.5 mm² |
| 2 × 22 µF 1206 → 0603 | 7.7 mm² |
| 3 × 74HC4051 SO-16 → DHVQFN-16 | 89.6 mm² |
| 5 × DMP6023 SOT-223 → PowerDI3333-8 | 59.3 mm² |
| 3 × RS2057 SOT-23-6 → SC-70-6 | 6.4 mm² |
| 2 × TLC2272 + 1 × INA240 SOIC-8 → TSSOP-8 | 17.7 mm² |
| 5 × L2N7002 SOT-23 → SC-70 | 6.3 mm² |
| 4 × SS8050/S8550 SOT-23 → SOT-323 | 5.1 mm² |
| 1 × AMS1117 SOT-223 → SOT-89 | 11.5 mm² |
| R301, R103, R202 | 24.1 mm² |
| **Total** | **~694 mm² ≈ 6.9 cm²** |

The realizable board-area gain will be smaller because the new parts still need pads, courtyards,
routing, and thermal copper. The 74HC4051 and DMP6023 changes are the largest single contributors.

---

*Generated from the R2608-A netlist and the Konnect JLCPCB database. LCSC stock figures are a
snapshot and must be re-checked at order time.*
