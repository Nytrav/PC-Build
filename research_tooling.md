# Tooling Research — 3D-Printed PC Case Build

Date: 2026-04-26
Author: Claude (research subagent)
Scope: Free / open-source tooling stack for a custom 3D-printed PC case, macOS host, FDM printer (265 mm cube), beginner solderer, GitHub + Obsidian as the system of record.

---

## 1. CAD — primary recommendation: FreeCAD 1.0+

| Tool | macOS | Learning curve | Parametric panels w/ cutouts | STEP import | Sharing | Notes |
|---|---|---|---|---|---|---|
| **FreeCAD 1.0+** | Native, occasional crashes | Steep but improving | Excellent (Sketcher + Pad/Pocket, PartDesign) | Strong (STEP via OpenCASCADE) | STEP, STL, native FCStd | Topological-naming problem largely fixed in 1.0 |
| Fusion 360 Personal | Native | Gentle | Excellent | Excellent | STEP/STL OK; **10 active docs**, 3-yr renewable, <$1k revenue, no shareable downloads | Vendor lock-in risk |
| Onshape Free | Browser only | Gentle | Excellent | Excellent | STEP/STL OK | **All docs public**, no private docs on free tier — fine for OSHW |
| Plasticity (Indie) | Native | Moderate | Direct/sub-D, weak parametric | Good | STEP/STL | **Paid: $175 perpetual** — not free |
| OpenSCAD | Native | Code-only | Code-driven, great for cutouts | None (no STEP) | STL, no STEP | Brilliant for grilles/lattices, painful for fits |
| Bambu Studio modeller | Native | Trivial | Boolean only | None | STL only | 3D-text + paint tools added in 2.5.x — not a real CAD |

**Verdict for a longevity mindset:** FreeCAD 1.0. It is the only fully open option that owns its file format, runs natively on macOS, handles real STEP imports of motherboard/PSU/GPU references, and does parametric sketches for panel cutouts (I/O, fan grilles, GPU slot). Fusion 360 is faster to learn but the 10-active-document cap and the "viewer only" sharing make it a bad fit for a public GitHub repo. Onshape is a strong second if cloud-only is acceptable, but every doc being public is a feature here, not a bug — embrace it. Use OpenSCAD as a *secondary* tool for parametric grilles/honeycombs you can `include<>` from FreeCAD via STL.

---

## 2. Slicer — primary recommendation: OrcaSlicer, fallback PrusaSlicer 2.8+

The user has not specified a printer model. All four slicers below ship generic FDM profiles you must tune; do not blindly use a profile labelled for another machine.

- **OrcaSlicer** — actively maintained, best calibration tooling (flow, pressure-advance, temp towers), tree supports auto-generated. macOS UI is reportedly cramped on small displays — usable on a 14"+ MBP. Best for structural prints because of the calibration workflow: dialled flow + pressure-advance directly improves layer adhesion on thick case panels.
- **PrusaSlicer 2.8+** — most polished macOS UI, organic supports, paint-on supports excellent for case parts with overhangs. Slightly behind Orca on calibration UX but more conservative defaults.
- **Bambu Studio** — fine if you ever buy a Bambu, otherwise skip. Generic-printer profiles are an afterthought.
- **SuperSlicer** — effectively in maintenance mode; Homebrew cask flagged for disable 2026-09-01. Avoid for new projects.

**Structural settings for case panels (starting points, tune per filament):**
- Walls: 4–5 perimeters (not infill — perimeters carry load in flat panels)
- Top/bottom: 5 layers
- Infill: 25–35 % gyroid
- Layer height: 0.2 mm (0.16 if you need cleaner I/O cutouts)
- Cooling: PETG 40–60 %, ABS-GF 0–20 %, PC-blends 0–10 %
- Multi-colour: only relevant if you want logo inlays — single-extruder M600/pause-at-layer is enough; do not buy an MMU for this project.

---

## 3. Reference STEP/STL libraries

- **GrabCAD Library** — free login, has generic ATX / mATX / mITX motherboard templates, GPU shrouds, ATX/SFX PSU envelopes. Quality is variable — verify mounting-hole spacing against the official ATX/microATX/Mini-ITX spec sheets before trusting any model.
- **TraceParts / 3DContentCentral** — industrial CAD portals, useful for chassis-style ATX references in STEP.
- **McMaster-Carr** — every product page has a "Product Detail" panel with downloadable STEP files for screws, M3/M4 heat-set inserts, standoffs. This is the gold standard for fastener CAD — drop them straight into FreeCAD assemblies.
- **Vendor models** — MSI, ASUS, Gigabyte and ASRock occasionally publish STEPs for specific boards (check the product downloads page); AMD and Intel publish reference cooler/socket keep-out STEPs. For GPUs, manufacturer STEPs are rare — measure your specific card or use a community model and verify with calipers.
- **Known-good motherboard fitment workflow:** start from the official mATX form-factor spec (244 × 244 mm, 8 mounting holes) as a sketched datum in FreeCAD, then drop a vendor STEP on top purely for visual collision-checking. Trust the spec, not the model.

---

## 4. GitHub repo structure

```
/cad/        FreeCAD .FCStd source + exported .STEP
/stl/        Sliced-ready STL exports (one folder per panel/version)
/gcode/      Optional: machine-specific gcode (.gitignore for size if huge)
/bom/        bom.md (human) + bom.csv (machine-readable, validated in CI)
/docs/       build-log/, photos/, decisions/ (ADRs), assembly.md
/firmware/   any ARGB/fan-controller code (likely empty initially)
/.github/
  ISSUE_TEMPLATE/
    bom-change.yml
    design-defect.yml
  workflows/
    bom-validate.yml
    step-preview.yml
README.md
LICENSE              CERN-OHL-S-2.0  (hardware)
LICENSE-DOCS         CC-BY-SA-4.0    (build docs, photos)
LICENSE-SOFTWARE     MIT             (any firmware/scripts)
CHANGELOG.md         Keep-a-Changelog format
```

**License recommendation:** dual-license like System76 Virgo and the wider OSHW community do. CERN-OHL-S-2.0 for hardware (strongly reciprocal — derivatives must stay open), MIT for any code, CC-BY-SA-4.0 for documentation/photos. Do **not** use MIT alone for the hardware files; MIT was written for software and leaves hardware-specific issues (patents, manufacturing) ambiguous.

**Issue templates** (YAML form schema): "BOM change" with fields for part, old SKU, new SKU, reason, price delta; "Design defect" with panel, version, photo, expected vs actual.

---

## 5. Claude / LLM skills for hardware work

The hardware-skill ecosystem is sparse compared to web/devops. Useful starting points:

- **awesome-claude-code** (`hesreallyhim/awesome-claude-code`) — curated index, scan the engineering section.
- **alirezarezvani/claude-skills** — 232+ multi-domain skills; nothing PC-case specific but the BOM-validation, changelog, and ADR skills transfer.
- **Embedded-systems skills** (ARM Cortex Expert, Jeffallan Embedded Systems, Zephyr secure-boot) — only relevant if firmware grows.

**Reference repos to learn from (read their structure, don't fork):**
- `system76/launch` — keyboard, full KiCad + mech CAD, CERN-OHL-S licensed
- `system76/virgo` — laptop, KiCad electrical, CERN-OHL-S
- `system76/firmware-open` — Coreboot/EDK2 build
- Framework expansion-card schematics on Framework's GitHub
- MNT Reform repos on source.mnt.re

**Practical move:** write a small project-local skill in `.claude/skills/pc-case/` that codifies (a) the hard rules from CLAUDE.md, (b) panel-numbering convention, (c) BOM CSV schema, (d) ADR template. Don't bother hunting for a pre-built "PC case" skill — none exists at quality.

---

## 6. GitHub Actions / CI

- **STEP previews** — there is no first-class GitHub-native viewer. Practical option: a workflow that runs FreeCAD headless (`freecadcmd`) to render a PNG of each STEP on PR and comments the image. Alternative: commit a `.glb` next to each `.STEP` and let GitHub's built-in 3D viewer handle it (works on `.stl`, `.glb`).
- **KiCad ERC/DRC** — `sparkengineering/kicad-action`, `INTI-CMNB/KiBot`, or the `kicad-exports` Marketplace action. KiBot is the most flexible: ERC + DRC + BOM + gerbers + 3D render in one config. Only wire this in if a PCB ever appears.
- **BOM CSV validation** — a 30-line Python script in CI: assert columns (`ref, qty, part, sku, vendor, unit_eur, link`), assert no empty SKUs, assert numeric qty/price, fail PR if total exceeds €800 budget ceiling. This is the highest-ROI CI job for this project.

---

## 7. Obsidian plugins

- **Dataview** — query the build log, BOM frontmatter, and decision notes. Build a project dashboard that lists open ADRs, in-progress tasks, current BOM total.
- **Excalidraw** — sketch panel layouts, cable routes, fan airflow before going to CAD. Files live in the vault, sync with Git.
- **Obsidian Git** — auto-commit/push the vault on a timer; pair with the GitHub repo so docs and CAD evolve together.
- **Templater** — for session logs, ADRs, BOM rows.
- **Kanban** — visual task board if `PC Build Tasks.md` outgrows a flat list.
- **Image Toolkit / Image Converter** — paste build photos and auto-resize before commit (Git repos hate 12 MP iPhone HEIC).

---

## Sources

- [FreeCAD 1.0 release notes (9to5Linux)](https://9to5linux.com/freecad-1-0-open-source-3d-parametric-modeler-released-heres-whats-new)
- [FreeCAD on macOS review (machow2)](https://machow2.com/freecad-review/)
- [Fusion 360 personal-use limits (Autodesk)](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/sfdcarticles/Fusion-360-Free-License-Changes.html)
- [Onshape free-tier restrictions (BigGo News)](https://biggo.com/news/202508021942_Onshape_Free_License_Restrictions)
- [Plasticity 2026.1 release (CG Channel)](https://www.cgchannel.com/2026/04/plasticity-2026-1-is-out/)
- [Plasticity pricing](https://www.plasticity.xyz/buy)
- [Orca vs Prusa vs Cura 2026 comparison](https://3dprintingtips.com/slicer/3d-printer-slicer-software-2026/)
- [Orca vs PrusaSlicer (All3DP)](https://all3dp.com/2/orca-slicer-vs-prusaslicer-differences/)
- [SuperSlicer status (GitHub discussion)](https://github.com/supermerill/SuperSlicer/discussions/3902)
- [SuperSlicer Homebrew cask](https://formulae.brew.sh/cask/superslicer)
- [BambuStudio releases](https://github.com/bambulab/BambuStudio/releases)
- [GrabCAD Library — ATX search](https://grabcad.com/library?query=atx+motherboard)
- [McMaster-Carr](https://www.mcmaster.com/)
- [Heat-set inserts for 3D printing (MatterHackers)](https://www.matterhackers.com/articles/fasteners-for-3d-printing)
- [CERN Open Hardware Licence (Wikipedia)](https://en.wikipedia.org/wiki/CERN_Open_Hardware_Licence)
- [CERN-OHL-S-2.0 (SPDX)](https://spdx.org/licenses/CERN-OHL-S-2.0.html)
- [Which CERN OHL Should I Use? (Michael Weinberg)](https://michaelweinberg.org/blog/2025/08/08/which-open-hardare-license/)
- [System76 GitHub org](https://github.com/system76)
- [System76 Virgo (CERN-OHL-S hardware)](https://github.com/system76/virgo)
- [System76 firmware-open](https://github.com/system76/firmware-open)
- [Awkward Engineer — hardware repo organisation](https://www.awkwardengineer.com/blogs/awkward-engineer-blog/the-how-and-why-of-organizing-your-hardware-design-project)
- [Actions for KiCad](https://github.com/actions-for-kicad)
- [KiBot](https://github.com/INTI-CMNB/KiBot)
- [kicad-exports Marketplace action](https://github.com/marketplace/actions/kicad-exports)
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)
- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)
- [Top 7 Claude skills for embedded engineers (Snyk)](https://snyk.io/articles/claude-skills-embedded-systems-engineers/)
- [Best Obsidian plugins 2026 (dsebastien)](https://www.dsebastien.net/the-must-have-obsidian-plugins-for-2026/)
- [obsidian-excalidraw-plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin)
