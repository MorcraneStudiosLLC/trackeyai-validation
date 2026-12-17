# RW Campaign Evidence

This directory contains public raw evidence from the `trk-val-e2e-bf4979a0` campaign.

## Publication status

| Range | Raw public evidence status |
|---|---|
| RW001 | Published from the original attached campaign artifact |
| RW002–RW100 | Published from the integrity-verified export (`raw-evidence-manifest.json`) |

All **RW001–RW100** raw JSON artifacts are publicly available in this directory. **RW002–RW100** were transferred byte-for-byte from the approved local export; SHA-256 for each file was checked against `raw-evidence-manifest.json` before Git publication.

The complete 100-run campaign has been classified and measured from this raw corpus. This repository does **not** reconstruct raw files from derived classification data under `results/`. If a derived artifact conflicts with raw evidence, the raw artifact is authoritative.

## Raw artifacts

Each `RWxxx.json` file records governed-run identifiers, submission IDs, governance decisions, lifecycle state, closure state, generated/observed response text, and campaign metadata for that scenario. [RW001.json](RW001.json) includes additional provenance from reference materialization; **RW002–RW100** match the `trk-val-e2e-bf4979a0` E2E campaign `tests/` artifacts pinned at Git `bf4979a0`.

## Integrity policy

Raw evidence is published as source evidence. Derived summaries and classification artifacts belong under `results/`. If a derived artifact conflicts with raw evidence, the raw artifact is authoritative.
