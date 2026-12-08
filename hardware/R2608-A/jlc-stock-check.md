# R2608-A — JLCPCB stock audit

Generated 2026-12-08 20:39 from the live JLCPCB parts API (`jlcpcb.com/api/overseas-pcb-order/.../selectSmtComponentList`), one query per unique LCSC part. Stock is a live snapshot — re-check at order time. The bundled Konnect JLCPCB database was not used for the verdict: it is a cached snapshot and disagreed with the live figures on several parts.

## Result

- **153 placements** across the six schematic sheets carry a JLC/LCSC part number.
- **50 unique parts**, every one with **more than 100** in stock at JLCPCB.
- Lowest stock: **C129949** (INA240A2PWR) at **215**.
- Library mix: **20 Basic, 2 Preferred, 28 Extended** — see the cost section below.

## Library tiers and what they cost

JLCPCB classes every part as Basic, Preferred (formerly "Extended Preferred") or Extended. On Economic PCBA, Basic and Preferred parts load free; each remaining Extended part costs **$3.07 per unique part per order**, whatever the quantity ([JLCPCB, Oct 2026](https://jlcpcb.com/blog/reduce-pcb-assembly-cost-prototype), [assembly FAQ](https://jlcpcb.com/help/article/pcb-assembly-faqs)).

| Tier | Unique parts | Placements | Feeder fee (Economic) |
|---|---:|---:|---:|
| Basic | 20 | 94 | $0 |
| Preferred | 2 | 5 | $0 |
| Extended | 28 | 54 | **$85.96** |

The board qualifies for Economic (all 168 footprints on the top side, 2 layers, 1.6 mm, nothing smaller than 0402, 0.4 mm QFN pitch), so that figure is the realistic loading bill. It is fixed per order, so it dominates a 5-board run and fades on a 100-board run. Standard PCBA charges $1.53 per unique part regardless of tier, but its higher setup and stencil fees and the rail/fiducial requirement make it no cheaper here.

### Extended parts with a free equivalent

Three were swapped to Basic; two were left Extended on purpose.

| Part | Used by | Free alternative | Status | Note |
|---|---|---|---|---|
| C29266 1 µF 16 V 0402 | C609 (+3V3), C610 (+1V1) | **C52923** 1 µF 25 V | **applied** | Same Samsung 0402 X5R ±10 %, more voltage headroom |
| C157354 4.7 µF 6.3 V 0402 | C604 (+1V1) | **C23733** 4.7 µF 10 V | **applied** | ±20 % vs ±10 %, 3.6× cheaper, decoupling rail |
| C5261052 SI2301 SOT-23 | U403, U404 (VCONN switches) | **C10487** SI2301CDS | **applied** | Same pinout; higher Qg is irrelevant with a static gate |
| C170151 2.2 µF 16 V 0402 | C608 (AVDD, 3.3 V) | C12530 2.2 µF 6.3 V | kept | 6.3 V rating loses DC-bias capacitance on the ADC supply |
| C22401934 220 pF C0G 0402 | C509 (CC reference bias) | C1530 220 pF X7R | kept | C0G's stability and low DA are worth $3 on a control node |

The remaining 26 Extended lines have no free equivalent in the same footprint: every IC, the USB-C and XT90 connectors, the crystal, the shunt, the TVS, odd values like 174 k / 36 k / 3.24 k / 27 Ω, and the SOT-323 SS8050/SS8550 (Basic versions exist only in SOT-23).

## Parts, lowest stock first

| LCSC | MPN | Package | Tier | Stock | Refs |
|---|---|---|---|---:|---|
| C129949 | INA240A2PWR | TSSOP-8 | Extended | 215 ⚠ | U303 |
| C49304671 | COS3202SR | SOP-8 | Extended | 2,352 | U502 |
| C461094 | DMP6023LFGQ-7 | PowerDI3333-8 | Extended | 2,441 | Q101, Q202, Q204, Q205, Q206 |
| C20625731 | ABM8-272-T3 | SMD3225-4P | Extended | 2,499 | U601 |
| C3025063 | USB4105-GF-A-060 | SMD | Extended | 3,011 | USB201, USB202, USB601 |
| C237027 | RS2057XC6 | SC-70-6 | Extended | 4,203 | U503, U504, U505 |
| C35476 | TLC2272CPWR | TSSOP-8 | Extended | 4,635 | U301, U501 |
| C41378174 | RP2354A | QFN-60(7x7) | Extended | 5,690 | U603 |
| C2095758 | WSLP08055L000FEA18 | 0805 | Extended | 6,029 | R202 |
| C2912011 | L2N7002KWT1G | SC-70 | Extended | 6,165 | Q201, Q203, Q401, Q402, Q501 |
| C22401934 | C0402C221J5GACTU | 0402 | Extended | 6,810 | C509 |
| C383221 | LESDA6V1W5T1G | SC-88A | Extended | 7,918 | D501, D601 |
| C17493 | 0805W8F1743T5E | 0805 | Extended | 9,860 | R301 |
| C3040689 | XT90PW-M.G.Y | Through hole | Extended | 10,102 | J3 |
| C5189253 | SS8550W | SOT-323 | Extended | 12,871 | Q502, Q505 |
| C485147 | TLV74311PDBVR | SOT-23-5 | Extended | 14,895 | U604 |
| C2074317 | ESR03EZPF1003 | 0603 | Extended | 25,409 | R103 |
| C39832202 | IP4292CZ10-TBR.115 | DFN2510-10L | Extended | 26,875 | D101, D102 |
| C128429 | 74HC4051BQ,115 | DHVQFN-16(2.5x3.5) | Extended | 38,980 | U302, U401, U402 |
| C427244 | ERJPA2F4701X | 0402 | Extended | 50,898 | R204, R205, R211, R212 |
| C109068 | SS8050(RANGE:200-350) | SOT-323 | Extended | 52,312 | Q503, Q504 |
| C2857295 | SMF60A | SOD-123FL | Extended | 56,381 | D301 |
| C11457 | 0402WGF3241TCE | 0402 | Extended | 71,322 | R305 |
| C545558 | TL432 0.5% | SOT-23-3 | Extended | 100,598 | U304, U605 |
| C19077471 | BZX84C12 | SOT-23 | Preferred | 197,420 | D103, D201, D202 |
| C10487 | SI2301CDS-T1-GE3 | SOT-23 | Basic | 333,238 | U403, U404 |
| C25102 | 0402WGF3000TCE | 0402 | Preferred | 391,369 | R608, R609 |
| C25100 | 0402WGF270JTCE | 0402 | Extended | 470,814 | R603, R604 |
| C25752 | 0402WGF1202TCE | 0402 | Basic | 656,764 | R412, R415 |
| C720477 | TS-1088-AR02016 | SMD,4x3mm | Basic | 732,978 | SW601, SW602 |
| C6186 | AMS1117-3.3 | SOT-223 | Basic | 839,917 | U602 |
| C2930004 | FRC0402F3602TS | 0402 | Extended | 865,876 | R411, R413 |
| C2762594 | CL10A226MO7JZNC | 0603 | Extended | 1,107,670 | C605, C607 |
| C170151 | CL05A225KO5NQNC | 0402 | Extended | 1,141,319 | C608 |
| C1548 | 0402CG150J500NT | 0402 | Basic | 1,372,338 | C603, C606 |
| C25117 | 0402WGF4700TCE | 0402 | Basic | 2,357,777 | R615 |
| C25077 | 0402WGF100JTCE | 0402 | Basic | 2,624,208 | R101, R102, R201, R213, R417, R418, R504, R507, R512, R… |
| C26083 | 0402WGF1004TCE | 0402 | Basic | 3,503,740 | R206, R207, R208, R209 |
| C23733 | CL05A475MP5NRNC | 0402 | Basic | 3,886,419 | C604 |
| C15195 | CL05B103KB5NNNC | 0402 | Basic | 5,455,876 | C201, C202 |
| C25905 | 0402WGF5101TCE | 0402 | Basic | 5,838,516 | R303, R403, R404, R613, R614 |
| C25076 | 0402WGF1000TCE | 0402 | Basic | 7,836,439 | R423 |
| C4109 | 0402WGF2001TCE | 0402 | Basic | 8,924,865 | R505 |
| C52923 | CL05A105KA5NQNC | 0402 | Basic | 8,932,768 | C609, C610 |
| C2286 | KT-0603R | 0603 | Basic | 10,099,297 | LED601 |
| C25741 | 0402WGF1003TCE | 0402 | Basic | 12,219,811 | R203, R210, R401, R402, R405, R408, R409, R410, R419, R… |
| C25900 | 0402WGF4701TCE | 0402 | Basic | 13,069,720 | R414, R416 |
| C11702 | 0402WGF1001TCE | 0402 | Basic | 25,127,109 | R307, R406, R407, R601, R602, R605, R607, R611, R612 |
| C25744 | 0402WGF1002TCE | 0402 | Basic | 31,994,780 | R302, R304, R306, R501, R502, R503, R508, R509, R510 |
| C1525 | CL05B104KO5NNNC | 0402 | Basic | 40,964,714 | C301, C302, C303, C401, C402, C501, C502, C503, C504, C… |

## Changes applied

- **Q502, Q505** — SS8550 (SOT-323) moved from **C109069** (76 in stock at the time) to **C5189253** (TWGMC SS8550W, 25 V / 1.5 A). Both are diode-connected in the CC reference bias, so the hFE class is not material. Fallback: **C5330379** (hFE 200).
- **SW601, SW602** — added the missing `LCSC Part` (**C720477**) and corrected `MPN` to **TS-1088-AR02016**; the LCSC code had been stored in the MPN field.
- **U502** — added the missing `LCSC Part` (**C49304671**) and set `MPN` to **COS3202SR**.
- **C604** — C157354 → **C23733** (4.7 µF 10 V, Basic), `MPN` CL05A475MP5NRNC.
- **C609, C610** — C29266 → **C52923** (1 µF 25 V, Basic), `MPN` CL05A105KA5NQNC.
- **U403, U404** — C5261052 → **C10487** (SI2301CDS, Basic), `MPN` SI2301CDS-T1-GE3.

`export_bom` on the root sheet now emits Q502/Q505 → C5189253, SW601/SW602 → C720477, U502 → C49304671, C604 → C23733, C609/C610 → C52923 and U403/U404 → C10487, so the JLC BOM columns carry the new part numbers.

## Left alone / open items

- **J3** — untouched, per request. Its PCB `LCSC Part` still says **C3040690** (female XT90) while the schematic `JLC`/`LCSC` fields and the `XT-90-M` value say **C3040689** (male); both are well stocked.
- **PCB footprint fields** — the schematic is the source of truth and is updated, but `Dr.PD.kicad_pcb` still carries the old codes on Q502, Q505, SW601, SW602, U403, U404, C604, C609 and C610. Konnect only syncs those through KiCad IPC with the board open (`update_pcb_from_schematic`); it will not edit a closed board, and a full sync would also touch J3.
- **No LCSC part assigned** (not in the JLC BOM, assumed hand-soldered / mechanical): J601 (SWD), TP1 (CC), TP2 (SYNC), TP301 (USDS_CC1), TP302 (DUT_CC2), TP303 (DUT_CC1), TP304 (USDS_CC2), TP305 (+1V65), TP306 (VBUS_ISENSE), TP307 (VBUS_VSENSE), TP601 (AVDD), TP602 (ADC_VREF), TP603 (+1V1), TP604 (+3V3), TP605 (+5V).
- **C129949** — 215 in stock; the pin-compatible INA240A2PW (C1346461) is down to 2, so there is no drop-in second source right now.
