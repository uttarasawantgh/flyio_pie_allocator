# Leftover & Pie Allocator

A personal holiday agent built for Fly.io Hacksgiving that tracks remaining meal portions and pie slices inside a persistent Fly.io Sprite (`pie-allocator`) and syncs `Leftover_and_Pie_Plan.md` to Box via the Fly.io Sprites Box Connector.

## Features
- **Persistent State on Sprite Disk:** Tracks `headcount`, remaining items, `box_file_id`, and run `history` in `~/data/state.json`.
- **Deterministic Rationing & Forecasts:** Calculates per-sitting consumption and generates next-sitting meal and pie-protection advice in `~/data/leftover_plan.md`.
- **Box Connector Sync:** Creates or updates `Leftover_and_Pie_Plan.md` through the Sprites gateway without embedding Box credentials in the Sprite.

## Video Recording
- **🎬 Video Demonstration:** [Watch the Technical Walkthrough](https://youtu.be/KsPfr2Wq9bk)

## Usage
```bash
python3 ~/data/allocator.py
cat ~/data/state.json
