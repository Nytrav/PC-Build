# v0 BOM — Sanity Check

> Compatibility, power, thermals, fitment. Run against [`bom/v0-bom.md`](./v0-bom.md).

Two configs verified: **Path A (AM5 / 7600 / RX 6650 XT)** and **Path B (AM4 / 5600 / RX 6700 XT)**.

Pass = ✓ ; Watch = ⚠ ; Fail = ✗.

---

## 1. Socket / chipset compatibility

| Check | Path A (AM5) | Path B (AM4) |
|---|---|---|
| CPU socket vs. mobo socket | 7600 = AM5; B650M Gaming X AX = AM5 ✓ | 5600 = AM4; B550M Pro-VDH WiFi = AM4 ✓ |
| Chipset supports CPU at launch BIOS? | B650 supports Ryzen 7000 from day one ✓ | B550 supports Zen 3 with **AGESA ≥ 1.2.0.0** — *must confirm seller flashed before shipping*, no BIOS Flashback on Pro-VDH ⚠ |
| PCIe Gen 4 from CPU to first M.2 + GPU slot | B650 = Gen 4 to GPU + Gen 5 NVMe slot ✓ | B550 = Gen 4 GPU + Gen 4 NVMe ✓ |

**Action for Path B**: Before pulling the trigger, ask the PCcomponentes seller (or any mobo vendor) to confirm the unit ships with a Zen 3-compatible BIOS. If unsure, get a board *with* BIOS Flashback (e.g. Gigabyte B550M Aorus Elite AX, ~€125, +€15) and bring a USB drive.

---

## 2. Memory compatibility

| Check | Path A | Path B |
|---|---|---|
| RAM type matches mobo | DDR5 ✓ | DDR4 ✓ |
| Speed within QVL / sweet spot | DDR5-6000 CL30 = AMD-recommended sweet spot for AM5; 7600's IMC handles 1:1 UCLK in ~99 % of dies ✓ | DDR4-3600 CL16 = Zen 3 sweet spot @ 1:1 FCLK 1800 MHz ✓ |
| 2-DIMM config (better stability than 4-DIMM at high speeds) | 2×16 GB ✓ | 2×16 GB ✓ |
| Used kit verification | **Mandatory: Thaiphoon Burner to confirm Hynix M-die or A-die before paying** ⚠ | **Mandatory: Thaiphoon Burner to confirm Hynix M-die or Samsung B-die** ⚠ |
| Stress test pre-buy | MemTest86 1+ pass at advertised EXPO; ideally TestMem5 anta777 1usmus_v3 1 cycle | MemTest86 1+ pass at advertised XMP; TestMem5 1 cycle |

---

## 3. Power budget

System power estimates under sustained gaming load (CPU 100 %, GPU 100 %):

### Path A (7600 + RX 6650 XT)

| Component | TDP / draw |
|---|--:|
| Ryzen 5 7600 | 65 W |
| RX 6650 XT (board power) | 180 W |
| Motherboard + chipset | ~25 W |
| 2×16 GB DDR5 | ~10 W |
| 1× NVMe Lexar NM790 (active) | ~6 W |
| 3× Arctic P12 PWM @ ~100 % | ~6 W |
| CPU cooler PA 120 SE fans | ~3 W |
| RGB strips (estimated) | ~5 W |
| **Sustained** | **~300 W** |
| Transient peak (GPU spike ×1.4 + CPU PPT spike) | **~430–450 W** |

PSU: be quiet! Pure Power 12 M **650 W**, 80+ Gold, ATX 3.0/PCIe 5 ready.
- Sustained load = ~46 % of capacity → in the optimal-efficiency sweet spot ✓
- Transient peak = ~70 % → comfortably handled by ATX 3.0 transient spec ✓
- Headroom for future GPU upgrade up to ~RX 7800 XT class (~263 W board power) without PSU swap ✓

### Path B (5600 + RX 6700 XT)

| Component | TDP / draw |
|---|--:|
| Ryzen 5 5600 | 65 W |
| RX 6700 XT (board power) | 220 W |
| Mobo + RAM + SSD + fans + RGB | ~50 W |
| **Sustained** | **~335 W** |
| Transient peak | **~480–500 W** |

PSU 650 W — sustained 51 %, peak 77 %. ✓ comfortable.

### Power connector matching

| Required | PSU output (PP12M 650W) | Status |
|---|---|---|
| 1× 24-pin ATX | 1× 24-pin | ✓ |
| 1× 8-pin EPS (CPU) | 1× 4+4-pin EPS | ✓ |
| RX 6650 XT: 1× 8-pin PCIe | 2× 8-pin (or 6+2) PCIe | ✓ |
| RX 6700 XT: 1× 8-pin + 1× 6-pin (some AIBs 2× 8-pin) | 2× 6+2-pin PCIe | ✓ |
| SATA / Molex (case fans if not PWM hub) | 4× SATA | ✓ |

---

## 4. Physical fitment (3D-printed case)

Reference: **Corvus mATX** target (BassettDesigns, Voron-inspired, fits 265 mm bed).

| Dimension | Required | Available (Corvus mATX) | Status |
|---|---|---|---|
| Motherboard form factor | mATX 244×244 mm | mATX/ITX ✓ | ✓ |
| GPU length | RX 6650 XT typical 240–260 mm; RX 6700 XT typical 267–302 mm | up to ~310 mm per project docs ✓ | ✓ Path A; ✓ Path B (verify exact AIB before printing) |
| GPU height (slot offset to top) | 2.5-slot typical | adjustable per Corvus build | ✓ |
| CPU cooler height | PA 120 SE = 155 mm | up to ~165 mm per Voron-class designs | ✓ ⚠ verify final case height |
| PSU form factor | ATX 150 mm depth | ATX bay sized for standard | ✓ |
| Storage | 1× M.2 NVMe on mobo + future 2.5" SATA bay | mobo-mounted NVMe + printed 2.5" cage | ✓ |
| Case cube vs printer bed | each panel must fit 265×265×265 | every Corvus printed part ≤ 250 mm by design | ✓ |

**Fitment risks**:
- ⚠ Some RX 6700 XT AIB cards are 302 mm long (e.g. ASUS TUF, Sapphire Nitro+). Check the specific card before committing to a case design.
- ⚠ PA 120 SE is 125 mm wide — verify RAM clearance with EXPO heatsinks (DDR5 kits with tall heat-spreaders may need the front fan raised 5 mm).

---

## 5. Thermal headroom

Internal case temp model under sustained gaming load:
- 2× 120 mm intake @ 1500 RPM (Arctic P12, ~56 CFM each) = ~112 CFM intake
- 1× 120 mm exhaust = ~56 CFM exhaust
- Net positive pressure (intake > exhaust) → keeps dust out, slightly reduces filter need

Estimated steady-state internal air temp: **35–45 °C** above ambient at sustained load (typical for mesh-panel mATX with ≥3 fans).

| Hot zone | Material | Tg | Max sustained internal temp | Margin |
|---|---|---|---|---|
| Outer panels (cool zone) | PETG | ~80 °C | ~30 °C | 50 °C ✓ very safe |
| Motherboard tray | PETG | ~80 °C | ~38 °C | 42 °C ✓ |
| GPU shroud / PSU exhaust tunnel | **ASA** (or ABS w/ chamber) | ~105 °C | ~55 °C peak | 50 °C ✓ |
| GPU support post (if printed) | ASA | ~105 °C | ~50 °C peak | 55 °C ✓ |
| Anti-vibration grommets | TPU 95A | ~70 °C (softening) | ~38 °C | 32 °C ✓ |

**CPU cooling**: PA 120 SE rated to ~240 W TDP. 7600 (65 W) / 5600 (65 W) under full Cinebench R23 load expected at **65–72 °C** with stock case airflow — massive overhead = silent operation possible (set fan curve to ramp from 30 % @ 40 °C to 70 % @ 75 °C).

**GPU cooling**: Both RX 6650 XT and RX 6700 XT are axial-fan cards exhausting *into* the case. The 2-intake/1-exhaust layout pulls hot air out the rear; ensure the GPU shroud/tunnel directs flow toward the rear exhaust fan.

⚠ **Open question for Vik**: ambient temp in build location. Above ~26 °C ambient sustained, the GPU shroud margin shrinks — switch to ASA or PC-CF in that zone.

---

## 6. Aesthetic + soldering compatibility

| Item | Status |
|---|---|
| Modern minimalist + restrained RGB (DECISION-004) | mATX printed case lends itself to single ARGB strip + GPU cutout glow ✓ |
| All visible surfaces FDM-printed | Corvus / BeamCase patterns are ~95 % printed; remaining 5 % is 2020 aluminium extrusion (unavoidable for structure). If strictly all-printed, switch to LxW Open Air mATX (no extrusion). ✓ |
| Soldering scope (DECISION-003): low-voltage DC only | Front-panel breakout, ARGB pigtails, sleeved 24-pin/8-pin extensions all in scope per `research_beginner_soldering.md` ✓ |
| No PSU internal mods | Confirmed never ✓ |

---

## 7. Risk register (v0)

| # | Risk | Severity | Likelihood | Mitigation |
|--:|---|---|---|---|
| R1 | Used GPU is ex-mining (high VRM/VRAM hours) | High | Medium-high | FurMark 30 min + OCCT VRAM + 3DMark Time Spy reference compare BEFORE paying; reject if hotspot > 100 °C or score >5 % below reference |
| R2 | Used DDR5 kit is non-Hynix die (won't hit EXPO 6000 stable) | Medium | Medium | Thaiphoon Burner to verify die before paying; ask seller for screenshot |
| R3 | B550 mobo ships with BIOS too old for Zen 3 (Path B) | Build-blocking | Medium | Buy mobo with BIOS Flashback OR get pre-flashed unit OR keep an older Zen 2 chip on hand for first boot |
| R4 | Printed PSU shroud warps near exhaust | Medium | Low-medium | Print in ASA, not PETG; vent shroud directly to case rear |
| R5 | RX 6700 XT AIB is 302 mm and won't fit | Build-blocking | Low | Confirm AIB length before finalising case CAD; adjust panel split |
| R6 | DRAM prices fall 20 % during the buying window | Opportunity loss | Medium | Track DropReference monthly, set Wallapop alerts |
| R7 | Wallapop seller flake / scam | Medium | Low (Mediavida or HardwarePremium reduce this) | Use community-trusted markets first (Mediavida karma-gated, HardwarePremium); meet in person; pay only after testing |
| R8 | iCloud corrupts working clone (already happened) | Low | High → Mitigated | Git work in `~/code/PC-Build/`; iCloud folder for editing/viewing only (DECISION-006) |

---

## 8. Open questions before purchase

1. **Path A or B?** AM5 longevity (€840) vs AM4 value (€760). Honest call.
2. **GPU brand preference** (AMD vs NVIDIA)? Affects RX 6650 XT vs RTX 3060 12 GB swap.
3. **Ambient temperature** in the build location? Affects filament choice in hot zones.
4. **Case design starting point**: Corvus mATX (extrusion + printed) vs BeamCase mATX (more printed) vs LxW Open Air mATX (no extrusion, fully printed)?
5. **RGB intensity**: minimal accent strip only, or per-fan ARGB + GPU cutout?

---

## Verification status

All compatibility, power, fitment, and thermal checks **PASS for both Path A and Path B** with the noted ⚠ items handled. Build is ready to commit to a path.
