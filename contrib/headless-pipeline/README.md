# Headless NMR Pipeline

A non-GUI automation layer that chains the existing analysis scripts into an unattended pipeline. Intended for lab members who want to process Spinsolve experiments without opening a terminal or a GUI.

## Status

**Early development. Nothing here works end-to-end yet.** This README describes intent; the implementation is in progress.

## Purpose

The scripts in `working_data_pipeline/` are powerful but each is an interactive PyQt5 application. Processing a day's experiments routinely means opening four to five GUIs in sequence and clicking through each. This works well for the researcher who wrote them, but creates a barrier for:

- Lab members without coding experience who want to process their own data
- Overnight batch processing on a shared lab server
- Reproducibility — manual GUI clicks aren't logged

This contribution is **not a replacement** for the existing GUIs; they remain the right tool for interactive analysis and spot-checking. It's a **parallel path**: drop a day's experiment folder onto a network share, walk away, come back to a `processed/` folder with summary plots and CSVs ready for human review.

## How it works

```
Day folder dropped on network share
    │
    ▼
Watch-folder daemon picks it up
    │
    ▼
For each acquisition subfolder under Spinsolve/:
    - Skip QuickShim / calibration folders
    - Detect experiment type from folder name
        (PYR_RUN / KL_RUN / COPOL_RUN / Cells / Yeast)
    - Compute timestep from acqu.par
    - Run SVD denoise + peak integration   (wraps script 1)
    - Run per-metabolite peak finding      (wraps script 2)
    - Run kinetic model fit                (wraps script 3-cancer or 3-yeast)
    │
    ▼
Results land in processed/YYYY-MM-DD_<experiment>/
    - Per-acquisition plots (PDF)
    - Per-acquisition time-series CSVs
    - Day-level summary spreadsheet
    │
    ▼
Human review → master experiment log
```

The processing logic is **unchanged** — this pipeline imports the existing analysis functions as a library and calls them headlessly. Numerical results should match the GUIs exactly. Any deviation is a bug in this folder, not in the upstream scripts.

## Inputs

- A day's experiment folder following the existing convention (e.g., `2026-04-14_BrainCells/`), containing a `Spinsolve/` subdirectory with one folder per acquisition and the usual `acqu.par`-driven structure.

## Outputs

- `processed/YYYY-MM-DD_<experiment>/` — per-acquisition plots (PDF), per-acquisition integrated CSVs, day-level summary spreadsheet.
- Original Countess and notebook data passed through unchanged.

## Open questions

These are currently handled conservatively, pending input from the maintainer:

- **KL_RUN and COPOL_RUN** acquisitions stop after peak integration (script 2). The downstream kinetic fit is unclear.
- **Yeast** acquisitions fall back to the PYR_RUN preset for denoising, but the yeast kinetic fit expects slightly different peak targets and may need a dedicated preset.
- **Bruker / high-field workflow** is out of scope.

## Roadmap

- **v0.1** — Headless adapters around scripts 0 / 1 / 2 / 3. CLI that processes one acquisition folder end-to-end.
- **v0.2** — Day-level orchestrator. Walks a day folder, auto-detects experiment types per acquisition, aggregates outputs.
- **v0.3** — Watch-folder daemon for automatic ingestion. Completion notifications.
- **v0.4** — HTML summary report per day, with plots embedded.
- **v0.5** — Resolution of the open questions above.
- **v1.0** — Stable, in routine lab use.

## Environment

Developed and intended to run on the lab's Ubuntu server (Intel i7-870, 16 GB RAM, accessed via Tailscale). The pipeline is CPU-bound — no GPU is needed or used. Dependencies: `numpy`, `scipy`, `pandas`, `matplotlib`. `PyQt5` is required because the upstream scripts import it at module level, even though this pipeline does not display any GUI.

## Author

Isaac Charbeneau — HL4484@wayne.edu - WSU-HPSABRE