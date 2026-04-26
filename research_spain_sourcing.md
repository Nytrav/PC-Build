# Spain PC Sourcing Report — Hybrid Used/New Build (April 2026)

**Budget:** €500–800 | **Form factor:** mATX/mITX | **Use case:** AAA single-player, sim/strategy, productivity at 1080p high / 1440p medium @ 60+ fps
**Strategy:** PSU + storage + motherboard NEW (warranty); CPU + GPU + RAM USED (savings)
**Markets:** Wallapop, Milanuncios, eBay.es, PCcomponentes (refurb), Coolmod, Amazon.es

> Macro context: a global DRAM/NAND shortage driven by AI HBM allocation has roughly doubled DDR4/DDR5 prices since Q4 2025; a 32 GB DDR4 kit that was €60–80 in mid-2025 is €150–210 in April 2026 and DDR5 6000 CL30 kits start at ~€309 in EU ([Tom's Hardware RAM index](https://www.tomshardware.com/pc-components/ram/ram-price-index-2026-lowest-price-on-ddr5-and-ddr4-memory-of-all-capacities), [DropReference](https://dropreference.com/en/blog/news/price-ddr5-ram-april-2026-rumors-decline-reality), [WCCFTech](https://wccftech.com/memory-ddr5-ddr4-shortages-last-till-q4-2027-higher-prices-throughout-2026/)). This re-prices the whole build and makes used-RAM sourcing especially valuable.

---

## 1) CPU candidates (used)

| CPU | Platform | Wallapop/Mil. typical | ST | MT | Socket longevity |
|---|---|---|---|---|---|
| Ryzen 5 5600 | AM4 | €70–85 | mid | mid | dead-end (last AM4 gen launched 2024) |
| Ryzen 5 5600X | AM4 | €90–115 | mid+ | mid | dead-end |
| Ryzen 7 5700X | AM4 | €110–135 | mid+ | high | dead-end |
| **Ryzen 7 5700X3D** | AM4 | €170–210 | mid+ | high | dead-end, but king of AM4 gaming |
| Ryzen 5 7500F | AM5 | €100–125 | high | high | AM5 supported through 2027+ |
| Ryzen 5 7600 | AM5 | €100–135 | high | high | AM5 long support |
| i5-12400F | LGA1700 | €75–95 | mid+ | mid | dead-end (LGA1700 retired) |
| i5-13400F | LGA1700 | €110–135 | high | high+ | dead-end |

Sources: [Wallapop 5600X €100–119](https://es.wallapop.com/item/procesador-amd-ryzen-5-5600x---enfriador-1214267151), [Wallapop 7600 €100–130](https://es.wallapop.com/item/amd-ryzen-5-7600-1163367540), [Wallapop 7500F €109](https://es.wallapop.com/item/ryzen-5-7500f-1211174395), [Coolmod 12400F refurb €135.96](https://www.coolmod.com/intel-core-i5-12400f-4-4ghz-socket-1700-boxed-reacondicionado-1683197110/).

**Pick: Ryzen 5 7600 (AM5, ~€110 used) for the €700–800 tiers; Ryzen 5 5600 (AM4, ~€75) for €500–600.** Rationale: 7600 buys you a future upgrade path (AM5 lives through Zen 6); 5700X3D is the gaming-only champ but the €60–90 premium over a 5600/5600X is hard to justify against a same-budget GPU upgrade unless you're sim-heavy (MSFS, Anno, Stellaris late-game) — those benefit from the X3D cache. ([Cpu-monkey 7500F vs 5700X3D](https://www.cpu-monkey.com/en/compare_cpu-amd_ryzen_5_7500f-vs-amd_ryzen_7_5700x3d), [HowManyFPS](https://howmanyfps.com/processors/comparisons/ryzen-7-5700x3d-vs-ryzen-5-7500f))

---

## 2) GPU candidates (used)

| GPU | VRAM | Used Spain | TDP | 1440p verdict |
|---|---|---|---|---|
| RX 6600 | 8 GB | €130–160 | 132 W | 1080p high comfortably |
| RX 6650 XT | 8 GB | €160–190 | 180 W | borderline 1440p medium |
| **RX 6700 XT** | 12 GB | €195–240 | 220 W | 1440p sweet spot, ~74 fps avg |
| RX 7600 | 8 GB | €170–200 | 165 W | 1080p high; 8 GB ages poorly |
| RTX 3060 12 GB | 12 GB | €170–210 | 170 W | DLSS + 12 GB; 1440p medium ok |
| RTX 3060 Ti | 8 GB | €200–240 | 200 W | 1440p ok but VRAM-limited |
| RTX 4060 | 8 GB | €230–270 | 115 W | efficient, DLSS3, 1080p |

Sources: [Best Value GPU 4060 vs 6700 XT](https://bestvaluegpu.com/comparison/geforce-rtx-4060-vs-radeon-rx-6700-xt/), [NoobFeed RX 6700 XT 2026](https://www.noobfeed.com/articles/rx6700-xt-2026-1440p-powerhouse), [Milanuncios RX 6700 XT €195+](https://www.milanuncios.com/tarjetas-graficas/radeon-rx-6650-xt.htm), [elhacker.NET used GPU price guide](https://blog.elhacker.net/2025/03/precios-recomendados-tarjetas-graficas-gpu-segunda-mano.html).

**Mining-card risk** is real for RX 5700/6600/6700 series. Tests before paying: visual inspection (sticker residue on backplate, repasted screws, replaced thermal pads), GPU-Z to check BIOS flash date and PCIe link health, then 30-min FurMark loop watching for VRM/hotspot >100 °C and artifacting, OCCT VRAM test (3D + memory error mode) and 3DMark Time Spy compared to reference scores ([appuals guide](https://appuals.com/how-to-determine-if-a-gpu-has-been-used-in-mining-or-not/), [Tom's HW thread](https://forums.tomshardware.com/threads/how-do-i-interpret-furmark-tests-to-check-if-gpu-has-been-mined-on.3766753/)).

**Pick: RX 6700 XT 12 GB (~€210)** — best raster + VRAM/€ for 1440p medium. RTX 3060 12 GB (~€185) is the runner-up if you want DLSS and lower TDP for a smaller PSU.

---

## 3) RAM (used)

DDR4 32 GB (2×16) 3600 CL16 — target Hynix M-die or Samsung B-die kits (G.Skill Ripjaws V/Trident Z, Corsair LPX/Vengeance Pro). **Used Wallapop:** €70–110 for 3600 CL16/CL18, occasional B-die at €120–140. Verify XMP at full speed on a Ryzen DDR4 board (5000-series likes 3600 CL16 1:1 FCLK). Hynix listings around €170 new on Wallapop confirm the AI-shortage premium ([Wallapop DDR4](https://es.wallapop.com/electronica/memoria-ram-ddr4)).

**DDR5 (AM5 / LGA1700 DDR5):** target 32 GB 6000 CL30 EXPO/XMP. New is brutal: Kingston Fury Beast 32 GB DDR5-6000 CL30 starts ~€447 at Coolmod/idealo, Corsair Vengeance ~€487 ([idealo Kingston Fury Beast](https://www.idealo.es/precios/204104040/kingston-fury-beast-32gb-kit-ddr5-6000-cl30.html)). Used DDR5 6000 CL30 typically €120–180 on Wallapop — buying used is borderline mandatory at this build budget.

---

## 4) PSU (new) — never compromise

| Model | Capacity | Cert | Spain price | Tier |
|---|---|---|---|---|
| Corsair RM650x (2024) | 650 W | 80+ Gold | ~€110–125 | Tier A (CWT) |
| Seasonic Focus GX-650 | 650 W | 80+ Gold | ~€105–120 | Tier A (Seasonic) |
| be quiet! Pure Power 12 M 650/750 | 650/750 W | 80+ Gold | ~€95–115 | Tier B+ (FSP, ATX 3.0) |
| MSI MAG A650GL | 650 W | 80+ Gold | ~€70–85 | Tier C (CWT budget) — acceptable, not great |

Tier references: [Cultists Network PSU Tier List 17.0g](https://cultists.network/140/psu-tier-list/), [Hardware Busters best ATX 3.0 picks](https://hwbusters.com/best_picks/best-atxv3-pcie5-ready-psus-picks-hardware-busters/), [Cybenetics database](https://www.cybenetics.com/index.php?option=psu-performance-database). The MAG A650GL is the same OEM family as Corsair RMe but uses cheaper caps ([LTT thread](https://linustechtips.com/topic/1582681-is-msi-mag-a650bn-a-good-psu/)).

**Pick: be quiet! Pure Power 12 M 650 W (~€100)** — best price/quality; ATX 3.0/PCIe 5 ready, fully modular. Step up to Seasonic Focus GX-650 if you find it under €115. Avoid: Aerocool, Tacens, Mars Gaming, Nox no-name, Coolbox — anything not on the tier list.

---

## 5) Storage (new) — 1 TB Gen4 NVMe

| SSD | DRAM | NAND | Spain (Apr 2026) | Notes |
|---|---|---|---|---|
| **Lexar NM790 1 TB** | HMB | TLC | ~€85–95 | Best perf/€, no QLC trap |
| WD Blue SN580 1 TB | HMB | TLC | ~€80–90 | Reliable, slightly slower |
| Crucial P3 Plus 1 TB | none | QLC | ~€77–88 | Cheapest, but QLC slow once cache fills |
| Kingston NV2 1 TB | none | mixed (lottery) | ~€70–80 | **Avoid** — controller/NAND bait-and-switch, paltry 320 TBW, drops to ~140 MB/s after cache ([Tom's HW](https://www.tomshardware.com/reviews/kingston-nv2-ssd)) |

Sources: [idealo Crucial P3 Plus from €77.20](https://www.idealo.es/precios/202052930/crucial-p3-plus.html). **Pick: Lexar NM790 1 TB (~€90)** — TLC + DRAM-less but strong HMB, easily the best €/GB with no asterisks.

---

## 6) Motherboard (new) — under €150

**AM5 (recommended for Ryzen 7600/7500F):**
- **Gigabyte B650M Gaming X AX** — DDR5, 2.5 GbE, WiFi 6E, BIOS Flashback, decent 12+2+1 VRM. ~€135 PCcomponentes ([listing](https://www.pccomponentes.com/gigabyte-b650m-gaming-x-ax)).
- ASRock B650M PG Lightning WiFi — solid VRM, BIOS Flashback, 2.5 GbE. ~€140.
- ASRock B650M-HDV/M.2 — cheapest entry (~€105 idealo) but weak VRM/no Flashback; only pair with a 65 W chip like 7500F/7600.

**AM4 (for 5600/5700X3D path):**
- MSI MPG B550 Gaming Plus / Gigabyte B550M DS3H AC ~€110–130. Make sure the board ships with a recent BIOS for Zen 3 (no BIOS Flashback on cheaper SKUs — risky if not pre-flashed).

**LGA1700 (for 12400F/13400F path):**
- **Gigabyte B760M DS3H DDR4** ~€118 ([idealo](https://www.idealo.es/precios/202915733/gigabyte-b760m-ds3h.html)) — 2.5 GbE, Q-Flash Plus, lets you reuse cheap DDR4. Best total-cost option if you want LGA1700.

**Pick: Gigabyte B650M Gaming X AX (~€135)** — pairs with 7600 or future Zen 5/6 upgrade.

---

## 7) Sample BOMs

### €600 — "AM4 Survivor"
| Part | Model | Source | € |
|---|---|---|---|
| CPU (used) | Ryzen 5 5600 | Wallapop | 75 |
| Mobo (new) | MSI B550M Pro-VDH WiFi | PCcomponentes | 105 |
| RAM (used) | 2×16 GB DDR4-3600 CL16 Hynix | Wallapop | 90 |
| GPU (used) | RX 6600 8 GB | Wallapop | 145 |
| SSD (new) | Lexar NM790 1 TB | Amazon.es | 90 |
| PSU (new) | be quiet! Pure Power 12 M 650 W | PCcomponentes | 100 |
| Case + fans (used) | mATX, refurb | Wallapop | 35 |
| **Total** | | | **640** |

Verdict: Hits 1080p high @ 60 fps in most AAA. Sim/strategy late-game will feel the 5600. Slightly over budget — drop to 16 GB DDR4 for €40 less if you must.

### €700 — "Balanced Hybrid" (recommended)
| Part | Model | Source | € |
|---|---|---|---|
| CPU (used) | Ryzen 5 7600 | Wallapop | 115 |
| Mobo (new) | Gigabyte B650M Gaming X AX | PCcomponentes | 135 |
| RAM (used) | 2×16 GB DDR5-6000 CL30 EXPO | Wallapop | 140 |
| GPU (used) | RX 6700 XT 12 GB | Milanuncios | 210 |
| SSD (new) | Lexar NM790 1 TB | Amazon.es | 90 |
| PSU (new) | be quiet! Pure Power 12 M 650 W | PCcomponentes | 100 |
| Case (used) | mATX | Wallapop | 30 |
| **Total** | | | **820** |

Verdict: 1440p medium @ 60+ fps comfortably; 1080p high in everything. Sim/strategy strong thanks to AM5 single-thread. Slightly over €800 — substitute RX 6650 XT (€175) to land at €785 if needed.

### €800 — "1440p Polished"
| Part | Model | Source | € |
|---|---|---|---|
| CPU (used) | Ryzen 7 5700X3D | Wallapop | 190 |
| Mobo (new) | MSI B550M Pro-VDH WiFi (BIOS pre-flashed) | PCcomponentes | 110 |
| RAM (used) | 2×16 GB DDR4-3600 CL16 B-die | Wallapop | 110 |
| GPU (used) | RX 6700 XT 12 GB | Milanuncios | 215 |
| SSD (new) | Lexar NM790 1 TB | Amazon.es | 90 |
| PSU (new) | Seasonic Focus GX-650 | PCcomponentes | 115 |
| Case + fans (used) | mATX | Wallapop | 35 |
| **Total** | | | **865** |

Verdict: Best gaming-per-€ build in this list — 5700X3D crushes sim/strategy frame pacing. AM4 dead-end is the trade-off; you keep the GPU/PSU/SSD on the next build. If you must hit €800 hard, drop to RX 6650 XT (€180) → ~€830, or RX 6600 (€150) → ~€800 flat.

---

## 8) Used-parts safety checklist

**Before paying — bring a laptop with these on a USB stick:**

**GPU**
- Visual: backplate dust pattern, intact warranty stickers, no repaste residue, original screws, no replaced pads
- GPU-Z: check BIOS date, ROP/shader count matches reference, PCIe link width
- FurMark 1080p stress 20–30 min: hotspot < 95 °C, no artifacts, fan ramp normal
- OCCT 13+ "3D Standard" + "VRAM" test 15 min — zero errors
- 3DMark Time Spy: score within 5 % of [reference benchmarks](https://www.3dmark.com)
- HWiNFO64: GPU memory junction temp < 100 °C under load (mining cards usually >105 °C)

**CPU**
- HWiNFO64 / CPU-Z to verify SKU, batch, microcode
- Cinebench R23/2024 — score within 3 % of typical (e.g. 5600 ≈ 11 000 multi-core R23)
- Prime95 Small FFTs 30 min — no WHEA errors, temps under cooler limit
- OCCT CPU+RAM combined 30 min for stability

**RAM**
- MemTest86 (boot from USB) — minimum 1 full pass at advertised XMP/EXPO speed; ideally 4 passes overnight
- Thaiphoon Burner to confirm die (Hynix M-die / Samsung B-die / Micron Rev.E) — sellers lie, the SPD doesn't
- TestMem5 with anta777 1usmus_v3 config — 1+ cycle pass

Reference: [Rig Flip used component testing checklist](https://rig-flip.com/blog/how-to-test-used-pc-components-before-selling-complete-checklist), [Software Testing Help 2026 stress tools](https://www.softwaretestinghelp.com/computer-stress-test-software/).

---

## Sources

- [Tom's Hardware RAM Price Index 2026](https://www.tomshardware.com/pc-components/ram/ram-price-index-2026-lowest-price-on-ddr5-and-ddr4-memory-of-all-capacities)
- [DropReference — DDR5 prices April 2026](https://dropreference.com/en/blog/news/price-ddr5-ram-april-2026-rumors-decline-reality)
- [WCCFTech — Memory shortage through 2027](https://wccftech.com/memory-ddr5-ddr4-shortages-last-till-q4-2027-higher-prices-throughout-2026/)
- [Cultists Network PSU Tier List 17.0g](https://cultists.network/140/psu-tier-list/)
- [Cybenetics PSU Performance DB](https://www.cybenetics.com/index.php?option=psu-performance-database)
- [Hardware Busters ATX 3.0 picks 2026](https://hwbusters.com/best_picks/best-atxv3-pcie5-ready-psus-picks-hardware-busters/)
- [Tom's Hardware — Kingston NV2 review](https://www.tomshardware.com/reviews/kingston-nv2-ssd)
- [Best Value GPU — RTX 4060 vs RX 6700 XT](https://bestvaluegpu.com/comparison/geforce-rtx-4060-vs-radeon-rx-6700-xt/)
- [NoobFeed — RX 6700 XT in 2026](https://www.noobfeed.com/articles/rx6700-xt-2026-1440p-powerhouse)
- [HowManyFPS — 5700X3D vs 7500F](https://howmanyfps.com/processors/comparisons/ryzen-7-5700x3d-vs-ryzen-5-7500f)
- [Cpu-monkey — 7500F vs 5700X3D](https://www.cpu-monkey.com/en/compare_cpu-amd_ryzen_5_7500f-vs-amd_ryzen_7_5700x3d)
- [Appuals — detect mining GPU](https://appuals.com/how-to-determine-if-a-gpu-has-been-used-in-mining-or-not/)
- [Rig Flip — used component test checklist](https://rig-flip.com/blog/how-to-test-used-pc-components-before-selling-complete-checklist)
- [elhacker.NET — used GPU recommended prices](https://blog.elhacker.net/2025/03/precios-recomendados-tarjetas-graficas-gpu-segunda-mano.html)
- [idealo.es — Crucial P3 Plus](https://www.idealo.es/precios/202052930/crucial-p3-plus.html)
- [idealo.es — Gigabyte B760M DS3H](https://www.idealo.es/precios/202915733/gigabyte-b760m-ds3h.html)
- [idealo.es — Kingston Fury Beast DDR5-6000](https://www.idealo.es/precios/204104040/kingston-fury-beast-32gb-kit-ddr5-6000-cl30.html)
- [PCcomponentes — Gigabyte B650M Gaming X AX](https://www.pccomponentes.com/gigabyte-b650m-gaming-x-ax)
- [Coolmod — i5-12400F refurb](https://www.coolmod.com/intel-core-i5-12400f-4-4ghz-socket-1700-boxed-reacondicionado-1683197110/)
- [Wallapop — 7600 listings](https://es.wallapop.com/item/amd-ryzen-5-7600-1163367540)
- [Wallapop — 5600X listings](https://es.wallapop.com/item/procesador-amd-ryzen-5-5600x---enfriador-1214267151)
- [Wallapop — 7500F Valencia](https://es.wallapop.com/item/ryzen-5-7500f-1211174395)
- [Milanuncios — RX 6650 XT/6700 XT](https://www.milanuncios.com/tarjetas-graficas/radeon-rx-6650-xt.htm)
