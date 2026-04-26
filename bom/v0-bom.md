# PC Build — v0 BOM

> **Status**: v0 (April 2026). Source-of-truth lives in this repo; sample only — verify live prices before buying.
> **Budget**: €500–800 (target ceiling €800).
> **Region**: Spain (Wallapop, Milanuncios, PCcomponentes, Coolmod, Amazon.es).
> **Strategy**: hybrid — *new* PSU, storage, motherboard; *used* CPU, GPU, RAM.
> **Form factor**: mATX, 3D-printed case (DECISION-002, DECISION-004).
> **Cooling**: tower air cooler — no AIO, no custom loop (DECISION-005).

---

## Budget reality (April 2026)

The DRAM/NAND shortage has roughly **doubled** memory prices since Q4 2025 (32 GB DDR5-6000 used: €120–180; new: €309+). At the same time, the cooler and case-bits the original sample BOMs in the research files left out add another €60–110. The honest numbers:

| Path | Real total | Verdict |
|---|---|---|
| AM5 (longevity, future upgrade) | **€800–850** | Slight stretch above budget; future-proof |
| AM4 (value, dead-end socket) | **€720–770** | Fits budget with margin; no CPU upgrade ever |
| AM4 X3D (sim-king stretch) | **€830–880** | Best gaming/€ but over budget and dead-end |

So this is the trade you're actually making: **€60–80 of overshoot for a future CPU upgrade path, OR a fully in-budget build with a fixed CPU forever**.

---

## RECOMMENDED — "AM5 Longevity" (€840 ± €30)

The repairability research is unambiguous: at this budget, the long-tail value is the *socket*, not the launch CPU. AMD has committed to AM5 through 2027+ covering Zen 5/6/7. Path A buys a documented multi-generation upgrade runway. Slight overshoot of budget is the price.

| # | Part | Model | Source | New/Used | € |
|--:|---|---|---|---|--:|
| 1 | CPU | **AMD Ryzen 5 7600** (6c/12t, 65 W) | Wallapop | used | 115 |
| 2 | Motherboard | **Gigabyte B650M Gaming X AX** (mATX, DDR5, BIOS Flashback, 2.5 GbE, WiFi 6E) | PCcomponentes | new | 135 |
| 3 | RAM | **2×16 GB DDR5-6000 CL30 EXPO** (verify Hynix M-die via Thaiphoon Burner before buying) | Wallapop | used | 130 |
| 4 | GPU | **AMD Radeon RX 6650 XT 8 GB** | Milanuncios / Wallapop | used | 175 |
| 5 | NVMe SSD | **Lexar NM790 1 TB** (TLC, HMB, no QLC trap, no Kingston NV2) | Amazon.es | new | 90 |
| 6 | PSU | **be quiet! Pure Power 12 M 650 W** (80+ Gold, ATX 3.0, fully modular) | PCcomponentes | new | 100 |
| 7 | CPU cooler | **Thermalright Peerless Assassin 120 SE** (dual-tower, AM5 bracket included) | Amazon.es | new | 40 |
| 8 | Case fans | 3× **Arctic P12 PWM PST** (2× intake, 1× exhaust) | Amazon.es | new | 18 |
| 9 | Case (printed) | Corvus mATX or BeamCase mATX — 2020 aluminium extrusion + heat-set inserts + filament | Wallapop / Amazon.es | new + printed | 40 |
|   | **Total** | | | | **843** |

**What it does**:
- 1080p high, 60+ fps in every modern AAA (Cyberpunk, Elden Ring, Wukong with FSR Quality).
- 1440p medium with FSR Performance/Quality, comfortable in everything except the most punishing titles.
- Sim/strategy: 7600's strong single-thread + 32 GB RAM = late-game Stellaris / Anno / MSFS hold up well.
- Productivity: 6c/12t handles dev, multitasking, light video edit.

**What you give up vs. buying new at retail**:
- ~€280 saved on CPU + RAM + GPU vs. fully new.
- Used GPU has no warranty — testing protocol mandatory (FurMark 30 min, OCCT VRAM, 3DMark Time Spy reference compare).

**Where to trim if budget is hard**:
- Drop mobo to **ASRock B650M-HDV/M.2** (€105) → save €30 → **€813**. Caveat: weaker VRM (still fine for 65 W 7600), no BIOS Flashback (must verify shipping BIOS is ≥ AGESA 1.0.0.7c for 7000-series support).
- Drop RAM to **2×16 GB DDR5-5600 CL36** used (€110) → save €20 → **€823**. 5600 vs 6000 = ~3-5% real-world fps loss, livable.
- Drop GPU to **RX 6600 8 GB** used (€140) → save €35 → **€808**. Drops to firm 1080p territory only.
- Combination of all three → **€753** ✓ in budget but with the noted caveats.

---

## ALTERNATIVE — "AM4 Value" (€760)

Honestly, if you don't care about future CPU upgrades, this is the better gaming/€ pick. RX 6700 XT @ 1440p medium > RX 6650 XT @ 1080p high. The price you pay is: the CPU is the last CPU this socket will ever see.

| # | Part | Model | Source | New/Used | € |
|--:|---|---|---|---|--:|
| 1 | CPU | **AMD Ryzen 5 5600** (6c/12t, 65 W) | Wallapop | used | 75 |
| 2 | Motherboard | **MSI B550M Pro-VDH WiFi** (mATX, DDR4, BIOS pre-flashed for Zen 3 — confirm with seller) | PCcomponentes | new | 110 |
| 3 | RAM | **2×16 GB DDR4-3600 CL16** Hynix M-die / Samsung B-die (verify SPD) | Wallapop | used | 95 |
| 4 | GPU | **AMD Radeon RX 6700 XT 12 GB** | Milanuncios | used | 200 |
| 5 | NVMe SSD | **Lexar NM790 1 TB** | Amazon.es | new | 90 |
| 6 | PSU | **be quiet! Pure Power 12 M 650 W** | PCcomponentes | new | 100 |
| 7 | CPU cooler | **Thermalright Peerless Assassin 120 SE** | Amazon.es | new | 40 |
| 8 | Case fans | 3× Arctic P12 PWM PST | Amazon.es | new | 18 |
| 9 | Case (printed) | Corvus mATX / BeamCase mATX | various | new + printed | 40 |
|   | **Total** | | | | **768** |

**What it does**: 1080p high with margin in everything; 1440p medium @ 60+ fps in most AAA thanks to 12 GB VRAM and a stronger raster GPU.

**Why it's the AM4 honest take**: 5600 is the "good enough forever" Zen 3 floor. If you genuinely never plan to upgrade the CPU, you save €80 over Path A and get a better GPU. The 5700X3D upgrade path remains theoretically open (~€185 used) but at that point you've spent more total than just buying AM5 day-one.

---

## STRETCH — "Sim/Strategy King" (€840, AM4)

For Stellaris/Anno/MSFS late-game obsessives. The 5700X3D's 96 MB L3 cache crushes simulation frame-pacing. Same dead-end caveat as Path B but you wring every drop out of AM4.

Same as Path B with these swaps:
- CPU → **Ryzen 7 5700X3D** (used, €185, +€110)
- Mobo → **must** ship with BIOS supporting Zen 3 + X3D out of box (e.g., Gigabyte B550M Aorus Elite AX) — confirm
- GPU → drop to **RX 6650 XT** (€175, −€25) to make room

→ **€853** total. Over budget by ~€53. Justified only if sims are your primary use case.

---

## SURVIVOR — "Hard €600 floor"

If the budget is a hard wall and you can live with 1080p medium / esports-only:

| Part | Pick | € |
|---|---|--:|
| CPU | Ryzen 5 5600 used | 75 |
| Mobo | MSI B450M Mortar Max / Gigabyte B450M DS3H V2 used | 50 |
| RAM | 2×8 GB DDR4-3200 used (16 GB total) | 35 |
| GPU | RX 6600 8 GB used | 140 |
| SSD | Crucial P3 Plus 500 GB | 50 |
| PSU | be quiet! System Power 10 550 W (or used Tier A unit) | 70 |
| Cooler | Stock Wraith Stealth (5600 includes one) or used Hyper 212 | 0–15 |
| Fans | 2× Arctic F12 used | 8 |
| Case | Printed open-frame (LxW Open Air mATX) | 30 |
| **Total** | | **~470** |

Verdict: Plays modern AAA at 1080p low/medium 50–60 fps. Works. Not pretty. Upgrade target rather than endgame.

---

## What you're NOT buying (and why)

| Skipped | Reason |
|---|---|
| Kingston NV2 SSD | DRAM-less QLC lottery; 320 TBW warranty; sustained writes drop to ~140 MB/s |
| ASRock A620-series board | No PCIe Gen 4 to GPU; weak VRM; usually no BIOS Flashback — strands you on shipping BIOS |
| 240/280 mm AIO | Leak risk inside printed case; budget eaten by GPU class loss; air handles 7600 trivially |
| 12VHPWR / 12V-2x6 GPU (RTX 40-class with new connector) | Melting saga; not user-serviceable cables |
| AIO/hybrid GPU | Proprietary pump/loop ties you to the card forever |
| Tacens / Mars Gaming / Aerocool / Coolbox PSU | Tier D-F; can take the rest of the build with them |
| Soldered-NAND mini-PC / OEM prebuilt | Defeats every repairability goal in this project |

---

## Pricing volatility note

These prices are April 2026 snapshots. The DRAM situation is expected to remain elevated through 2027 ([WCCFTech](https://wccftech.com/memory-ddr5-ddr4-shortages-last-till-q4-2027-higher-prices-throughout-2026/)). GPU pricing is roughly stable but used market is seasonal — late summer (back-to-school upgraders dumping old cards) typically beats December (gift season demand). **Set Wallapop alerts now**; the 12 % savings between a "buy now" and a "wait 4 weeks" used GPU is not nothing on a €700 build.

---

## Next steps

1. Run the **sanity check** ([`bom/v0-sanity-check.md`](./v0-sanity-check.md)) — compatibility, thermals, power, fitment.
2. **Pick a path** (Recommended / Alternative / Stretch / Survivor) — open as a GitHub Issue tagged `decision`.
3. **Set Wallapop + Milanuncios alerts** for the 3 used parts (CPU, GPU, RAM).
4. Begin **case design v0** in FreeCAD using Corvus or BeamCase mATX as starting reference.

---

## Sources

- Pricing detail and reasoning in [`research_spain_sourcing.md`](../research_spain_sourcing.md).
- Platform longevity reasoning in [`research_repairability.md`](../research_repairability.md).
- Case starting points in [`research_3d_printed_cases.md`](../research_3d_printed_cases.md).
- Cooler choice rationale: see DECISION-005 in Obsidian (`PC Build Decisions.md`).
