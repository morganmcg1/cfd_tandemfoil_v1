# cfd_tandemfoil (v1) — senpai archival

This repo is an archival snapshot of the original v1 TandemFoil problem package from `wandb/senpai`'s `target/cfd_tandemfoil/` directory (extracted 2026-04-23). It pre-dates the multi-dataset ICML 2026 sprint harness.

**Active status**: archival only. For the live TandemFoil work see [`morganmcg1/tandemfoil2`](https://github.com/morganmcg1/tandemfoil2). For the full multi-dataset archive see [`morganmcg1/icml2026`](https://github.com/morganmcg1/icml2026).

## Contents

- `train.py` — monolithic single-dataset training script.
- `data/` — v1 data preparation + split manifest (`split_manifest.json`).
- `instructions/` — student / advisor prompt templates.
- `program.md` — problem description.
- `tandemfoil_paper.pdf` — reference paper.

## Relationship to newer repos

- `morganmcg1/icml2026/tandemfoil/` — v2 of the tandemfoil data contract, with a multi-dataset harness around it. Data splits (`split_manifest_tandemfoilset_v2.json`) were regenerated to match the `tcapelle/kagent` organizer; this v1 uses the older split.
- `morganmcg1/tandemfoil2` — clean kagent-seeded implementation that's the current sprint target.

## Provenance

Snapshot of `wandb/senpai` `target/cfd_tandemfoil/` at main commit `59ca605`.
