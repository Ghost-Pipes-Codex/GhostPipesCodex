# GhostPipesCodex

Ongoing Ghost Pipes Source of Truth — hardware, DAW, MIDI, and software planning. This folder is both the Obsidian vault root and the Git working directory: there is no separate "notes" copy anywhere else once this is set up.

## Structure
- `chapter-01/` — Chapter 01: The Manifest (physical hardware "Ground Truth"). Start at `chapter-01/00-README.md`. Open decisions live in `chapter-01/open-flags.md`.
- `exports/` — generated, non-canonical reading copies (PDFs, etc.) compiled from the markdown source. Never hand-edit anything in here — regenerate from `chapter-01/` instead.
- `SETUP/COMMODORE/` — local machine setup docs & scripts for "The Commodore" workstation (see `chapter-01/01.7-workstation.md`). Operational, not Ground Truth; routine logs stay local (gitignored).
- Future chapters get their own top-level folder (`chapter-02/`, etc.) following the same pattern.

## Editing workflow
1. Edit markdown directly in Obsidian (or any editor) inside this folder.
2. Commit and push via GitHub Desktop, or the Obsidian Git community plugin for one-click sync from inside Obsidian.
3. When working with Claude in a Cowork session, keep this folder connected via the device bridge — Claude reads and writes these same files directly, no copy/paste.

## Status
Current project status, decisions, and architecture live in `/chapter-01/` — currently v2.3 (see `chapter-01/00-README.md` for the version and revision notes). See `chapter-01/open-flags.md` for unresolved items. A compiled single-file edition (`GHOST_PIPES_CODEX_V{X.X}_CHAPTER_01.md`) is generated from `chapter-01/` for tools that prefer one document.
