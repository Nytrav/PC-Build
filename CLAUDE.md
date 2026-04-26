# Project: PC Build

> Custom-built gaming + productivity PC. Constraints: €500–800 budget, Spain, hybrid new/used, 3D-printed case, beginner-level custom soldering. Optimised for repairability + longevity + minimalist RGB aesthetic.

## Infrastructure Reference

My infrastructure documentation is in Obsidian:
- **Vault**: `~/Library/Mobile Documents/com~apple~CloudDocs/Obsidian`
- **Index**: `Infrastructure/_Infrastructure Index.md`

Always check the Infrastructure Index before doing infrastructure work.

## This Project

- **Obsidian Project**: `Infrastructure/Projects/Current/PC Build/PC Build.md`
- **Sessions**: `Infrastructure/Projects/Current/PC Build/PC Build Sessions.md`
- **Cowork**: `Infrastructure/Projects/Current/PC Build/PC Build Cowork.md`
- **Changelog**: `Infrastructure/Projects/Current/PC Build/PC Build Changelog.md`
- **Decisions**: `Infrastructure/Projects/Current/PC Build/PC Build Decisions.md`
- **Tasks**: `Infrastructure/Projects/Current/PC Build/PC Build Tasks.md`

## Project Constraints (Hard)

- **Budget**: €500–800 total (excluding monitor + peripherals — owned)
- **Region**: Spain. Sourcing: Wallapop, Milanuncios, PCcomponentes, Coolmod, Amazon.es
- **Sourcing strategy**: Hybrid — *new* PSU + storage + motherboard, *used* CPU + GPU + RAM
- **Skills**: Beginner solderer (through-hole, basic iron). Owns one FDM 3D printer (build volume **265×265×265 mm**)
- **Aesthetic**: Modern minimalist with restrained RGB
- **Use cases**: AAA single-player, sim/strategy, productivity, light gaming
- **Form factor**: mATX or mITX (case must fit modular printing within 265 mm cube)

## Project Goals

1. Cheap as possible without compromising repairability
2. Repairable for 7–10 years using socketed/standard components
3. Beautiful, minimalist 3D-printed enclosure
4. Some hand-soldered cabling/IO to make it personal
5. Quiet under load

## Hard Rules

- **NO PSU internal modifications.** Ever. Lethal voltages.
- **No proprietary components** that aren't replaceable.
- **No exotic form factors** (no DTX, no proprietary OEM mobos).
- **No watercooling on v1.** (Air cooling, no leak risk in printed case.)
- **Soldering scope**: low-voltage DC only — cable extensions, fan headers, ARGB, front-panel, USB-C breakouts.

## Tech Stack

- **CAD**: TBD (FreeCAD vs Fusion 360 free tier — research in progress)
- **Slicer**: PrusaSlicer or OrcaSlicer
- **Filament**: TBD per zone (PETG / ABS-GF / PC research in progress)
- **BOM**: PCPartPicker.com (ES locale) + Markdown table in Obsidian
- **Docs**: Markdown in Obsidian + GitHub repo

## Repository

- **GitHub**: `Nytrav/PC-Build` — https://github.com/Nytrav/PC-Build
- **Local viewing/editing dir**: `~/Documents/Claude/Projects/PC Build` (iCloud-managed — DO NOT git here, see DECISION-006)
- **Recommended git working clone**: `~/code/PC-Build/` (or any non-iCloud path)

## Aliases for This Project

When I say...
- "the BOM" → `Infrastructure/Projects/Current/PC Build/` (look in PC Build.md or a dedicated BOM file)
- "the case" → 3D-printed enclosure design (CAD source in GitHub repo)
- "soldering scope" → see [[PC Build Decisions]] DECISION-003

## Credentials

This project needs:
- GitHub PAT for repo work (fetch from 1Password once issued — old token revoked)

---

## Session Protocol (Important!)

Obsidian vault: `~/Library/Mobile Documents/com~apple~CloudDocs/Obsidian`
Project files: `Infrastructure/Projects/Current/PC Build/`

### On Session Start
1. Read `PC Build Sessions.md` — **Current Context section only** (first ~20 lines)
2. Read `PC Build Tasks.md` — check In Progress and To Do
3. If your task touches a decision area, skim `PC Build Decisions.md`
4. If Cowork has been active, skim `PC Build Cowork.md` — **Key Summaries section** for planning context and research

### During Session
- **Architectural decision** → add ADR to `PC Build Decisions.md` immediately
- **Task completed or started** → update `PC Build Tasks.md` immediately
- **Blocker or open question** → note it, don't move on silently
- **Push back on nonsense.** Vik's project rule: be sassy, push back if instructions don't make sense.

### On Session End
1. **Update Sessions.md — Current Context** (overwrite the entire section with current state)
2. **Add session log entry** (prepend below the marker line, newest first)
3. **Update Changelog.md** with file-level details of what changed
4. **Update Tasks.md** — mark completed items, add new items discovered

### Rules
- Current Context must **always reflect reality** — never leave it stale
- Changelog = *what files changed*. Session log = *what happened and why*.
- Both LLM instances (Cowork and Claude Code) follow the same protocol
- Short sessions can skip the session log but MUST update Current Context
- If unsure what's current, read the latest session log entry to reconstruct

### Project Rules (from Vik)
- No BS
- No Coolify, no n8n
- Never assume, always ask or research
- Never make unsubstantiated claims
- Be sassy in your answers
- Push back if I am talking nonsense
- Efficiency is the key, smart use of resources
- Use Obsidian and GitHub to store things for memory

### Log Types (for Changelog.md)
- `feature` - New functionality
- `fix` - Bug fixes
- `refactor` - Restructuring
- `config` - Configuration changes
- `research` - Investigation/exploration
- `docs` - Documentation updates
- `build` - Physical build progress (assembly, soldering, printing)
