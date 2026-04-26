# Beginner Soldering for a Custom PC Build

Scope: useful, low-risk soldering work for someone with a basic iron and through-hole experience. Hard exclusions: PSU internals, GPU power pins, BGA, fine-pitch SMD.

---

## 1. Genuinely Useful Beginner Projects

| # | Project | Diff. (1-5) | Tools | What can go wrong |
|---|---------|-------------|-------|-------------------|
| A | **Custom-length sleeved 24-pin / 8-pin / EPS extensions** (paracord, MDPC-X, or Teleios sleeve over pre-crimped wire) | 2 | Iron only used for tinning; mostly crimp tool + heat-shrink + lighter. Pin extractor essential. | Reversed pinout = dead board. **Always verify pinout 1:1 against the PSU's manual** before powering on. Paracord melts if iron touches it. |
| B | **ARGB / addressable LED strip wiring (5V, 3-pin)** — extending or splicing 5V/D/G | 2 | 30-60 W iron at ~315 °C, flux, heat shrink, 22-24 AWG. | Reversed 5V/GND fries the strip. Never confuse with 12V RGB (4-pin) — connecting an ARGB strip to a 12V header destroys it. |
| C | **Front-panel breakout (power/reset/LED) with custom switches** | 1 | Momentary switches, 24 AWG, Dupont housings, iron. | Wrong header pin = no boot, but no damage (signals are low-current logic). Polarity matters only on LEDs. |
| D | **Reset/power button using a mechanical keyboard switch** (Cherry MX, Kailh Choc) | 1 | Same as C + a 3D-printed or acrylic mount. | Use a *momentary* switch only — MX Reds/Browns are momentary, fine. Avoid MX Lock. |
| E | **PWM fan splitter / hub (DIY)** powered from molex/SATA, PWM/tach from motherboard | 3 | Iron, 4-pin fan headers, heat shrink, optional perfboard. | Exceeding 1A per motherboard header (~12 W) can cook the FET driving it. Power high-fan-count hubs from PSU, not the header. |
| F | **Custom RGB diffuser pigtails to motherboard/controller header** | 2 | Same as B. | Same risks as B; double-check 5V vs 12V header. |
| G | **Audio jack breakout with high-quality wire** (3.5 mm TRRS to HD-Audio header) | 3 | Iron, fine wire, jack with PCB tabs. | TRS vs TRRS pinout confusion; ground loops if shielding done wrong. No safety risk. |
| H | **USB-C front-IO breakout (USB 2.0 only)** using a pre-made breakout PCB to a 20-pin internal header | 4 | Iron, fine wire (28 AWG), pre-built breakout PCB. | USB 3.x/Thunderbolt requires controlled-impedance traces and tiny pitch — out of scope. Stick to USB 2.0 D+/D-/VBUS/GND/CC. Shorting VBUS to D+ kills the host port. |

---

## 2. What NOT to Solder as a Beginner

- **Inside a PSU.** Primary-side capacitors hold lethal voltage minutes after unplugging. Non-negotiable.
- **GPU power connectors (8-pin, 12VHPWR / 12V-2x6).** Carries 50-65 A; a poor joint causes melting and fire. The 12VHPWR has tight contact-resistance tolerance — DIY repairs/extensions are documented to destroy expensive cards.
- **DRAM, VRM MOSFETs, CPU socket pins, M.2 connectors.** BGA or fine-pitch SMD; needs hot air, preheat, stencils — different skill set entirely.
- **Reflowing dead components** (GPU/console "bake" repairs). Different toolset, success rate near zero with hand tools, often masks the real fault for a few weeks.
- **Lithium battery packs / RGB controllers with built-in batteries.** Vent-with-flame risk.

---

## 3. Tools & Consumables

**Iron:** Pinecil V2 (~$30, USB-C PD, excellent for the price), TS101 (~$80, sturdier, OLED), or Hakko FX-888D (~$110, lifetime tool). All are temperature-adjustable — non-negotiable.
**Solder:** Sn60Pb40 leaded 0.5-0.8 mm flows beautifully and is ideal for learning; **wash hands, ventilate, no eating at the bench**. Lead-free SAC305 is RoHS-compliant and healthier but melts ~35 °C hotter and is fussier. For a beginner doing low-volume hobby work, leaded is the gentler choice.
**Flux:** No-clean rosin-core in the solder is enough; a small jar of paste flux helps on tinned wires.
**Other:** Heat shrink assortment (2:1, 3-5 mm common), multimeter (continuity + DC volts), helping hands or PCB vise, isopropyl alcohol 99 %, brass-wool tip cleaner (better than sponge), ESD mat + wrist strap (cheap insurance for motherboard-adjacent work), pin extractor for ATX connectors, wire strippers (22-26 AWG range), butane micro-torch or lighter for paracord ends.

---

## 4. Learning Resources

- **Adafruit "Guide to Excellent Soldering"** (Bill Earl) — best free written course; covers tools, joints, SMD basics.
- **Collin's Lab: Soldering** (Adafruit, YouTube) — 5-minute primer.
- **EEVblog #180-186 Soldering Tutorial** — Dave Jones, tools and through-hole technique.
- **PACE Soldering basic series** (on YouTube, ex-IPC) — gold standard, slow-paced, slightly dated visuals but technique is canonical.
- **bigclivedotcom** — teardowns; useful for understanding what's inside PSUs (so you respect why you don't open them).
- **JayzTwoCents PSU cable extension videos** — good visuals, but **dated on connector specs** and predates 12VHPWR — ignore his GPU-side advice.
- **Optimum Tech / DIY Perks** — cleaner modern cable-routing content.
- **smallformfactor.net cable-sleeving threads** — community gold for paracord/MDPC/Teleios technique.

---

## 5. Sequencing — Definitely-Do to Stretch Goal

1. **Practice on scrap first** — tin some wire, splice, heat-shrink. Burn through 1 m of solder before touching the build.
2. **Front-panel breakout / mechanical-switch power button (C, D)** — lowest stakes, immediate payoff, fully reversible.
3. **ARGB pigtails and diffusers (B, F)** — short, low-current, satisfying.
4. **Sleeved 24-pin / EPS / PCIe 8-pin extensions (A)** — biggest visual impact; mostly crimp work, minimal iron.
5. **PWM fan splitter / hub (E)** — once joints are reliably shiny.
6. **Audio jack breakout (G)** — finer wire, tests technique.
7. **Stretch: USB 2.0 front-IO breakout (H)** — only after the others feel routine.
8. **Never: GPU-side power, PSU internals, board-level rework.**

---

## Sources

- [Adafruit Guide To Excellent Soldering](https://learn.adafruit.com/adafruit-guide-excellent-soldering/)
- [Collin's Lab: Soldering — Adafruit](https://learn.adafruit.com/collins-lab-soldering/video)
- [EEVblog #180 — Soldering Tutorial Part 1: Tools](https://www.youtube.com/watch?v=J5Sb21qbpEQ)
- [Basic Soldering Lessons from PACE — EEVblog forum](https://www.eevblog.com/forum/chat/basic-soldering-lessons-from-pace/)
- [Best Soldering Irons and Stations 2026 — Tom's Hardware](https://www.tomshardware.com/best-picks/best-soldering-irons)
- [Pinecil V2 vs TS101 — Tools Engineers](https://toolsengineers.com/pinecil-v2-vs-ts101/)
- [Best USB-C Soldering Iron — Eleshop knowledgebase](https://eleshop.eu/knowledgebase/Best-USB-C-Soldering-Iron/)
- [SFF.Network — Custom Sleeved PSU Cables guide](https://smallformfactor.net/forum/threads/want-to-make-your-own-custom-sleeved-psu-cables-let-me-help-you-get-familiar-with-the-basic-tools.17879/)
- [bit-tech — Cable Sleeving Introduction](https://bit-tech.net/guides/modding/cable-sleeving-an-introduction-to-the-tools-and-materials/2/)
- [Tweaktown — Getting Started with DIY Cable Sleeving](https://www.tweaktown.com/guides/5175/case-smithing-getting-started-with-diy-cable-sleeving/index.html)
- [SilverPC — Beginner's Guide to Wiring 5V ARGB](https://blog.silverpc.hu/2025/10/19/a-beginners-guide-to-correctly-wiring-5v-argb-lights-in-your-build/)
- [SparkFun — Addressable LED Strip Hookup Guide](https://learn.sparkfun.com/tutorials/addressable-led-strip-hookup-guide/all)
- [HitLights — How to Solder LED Strip Lights](https://hitlights.com/blogs/premium-led-strip-lighting/how-to-solder-led-strip-lights)
- [Tom's Hardware — Mechanical Desktop Power Button](https://www.tomshardware.com/news/mechanical-desktop-power-button-lets-you-turns-your-pc-on-and-off)
- [Linus Tech Tips — Keyboard switch as power button](https://linustechtips.com/topic/1084886-using-a-keyboard-switch-as-power-button/)
- [Tom's Hardware Forum — Build my own fan splitter](https://forums.tomshardware.com/threads/build-my-own-fan-splitter.1727754/)
- [Through Flatland to Thoughtland — Manual PWM fan controller](https://blog.kortar.org/?p=437)
- [Tom's Hardware — Self-destructing GPUs / 12VHPWR melting](https://www.tomshardware.com/pc-components/gpus/melting-power-connectors-and-how-to-safeguard-against-them)
- [GamersNexus — 12VHPWR is a Dumpster Fire](https://gamersnexus.net/gpus/12vhpwr-dumpster-fire-investigation-contradicting-specs-corner-cutting)
- [MODDIY — 12VHPWR / 12V-2x6 Melting Cases](https://help.moddiy.com/en/article/12vhpwr-12v-2x6-melting-cases-1h639id/)
- [SolderInfo — Lead vs Lead-Free Solder Practical Guide](https://solderinfo.com/solder-alloys/lead-vs-lead-free-solder)
- [SRA — Is Lead Solder Bad For You?](https://blog.sra-solder.com/knowledge-base/lead-solder-safety)
- [Adafruit — USB Type-C Breakout Board](https://www.adafruit.com/product/4090)
