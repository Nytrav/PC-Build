# PC Build

> Custom-built gaming + productivity PC. €500–800 budget, Spain, hybrid new/used parts, 3D-printed enclosure, beginner-level custom soldering for cabling/IO/RGB. Modern minimalist aesthetic with restrained RGB. 7–10 year repairability target.

## Status

Phase: **research complete → BOM synthesis next**.

See [`CLAUDE.md`](./CLAUDE.md) for the full project brief, hard rules, and session protocol.

## Hard rules

- No PSU internal modifications. Ever. Lethal voltages.
- No proprietary components — everything must be replaceable.
- No exotic form factors (no DTX, no proprietary OEM mobos).
- No watercooling on v1 (leak risk inside a printed case).
- Soldering scope: low-voltage DC only — cable extensions, fan headers, ARGB, front-panel, USB-C.

## Layout

```
.
├── CLAUDE.md                          # Project brief + session protocol
├── README.md                          # You are here
├── research_3d_printed_cases.md       # FDM case projects, filaments, structural
├── research_spain_sourcing.md         # CPU/GPU/RAM/PSU picks + 3 sample BOMs
├── research_beginner_soldering.md     # 8 ranked projects + hard exclusions
├── research_repairability.md          # Platform longevity + anti-patterns
├── research_tooling.md                # CAD/slicer/repo/CI recommendations
└── research_communities.md            # 63 niche sources for decision-grade input
```

Future additions:
- `cad/` — FreeCAD source files (STEP)
- `stl/` — Sliced output for the printer
- `bom/` — Versioned BOM (markdown + CSV)
- `docs/` — Build photos, assembly notes

## Tooling (planned)

- **CAD**: FreeCAD 1.0+ (parametric, native STEP I/O, macOS native, owns its file format)
- **Slicer**: OrcaSlicer primary, PrusaSlicer 2.8+ as fallback
- **BOM**: Markdown table + CSV in `bom/`, anchored against PCPartPicker (ES locale)
- **Project memory**: This repo + Obsidian (`Infrastructure/Projects/Current/PC Build/`)

## License

TBD. Likely dual-license: CERN-OHL-S 2.0 (hardware/CAD), MIT (any code), CC-BY-SA 4.0 (docs).
