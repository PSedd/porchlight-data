# Project PorchLight: run data

The raw data behind Project PorchLight's results: 18,096 runs in which an AI
security agent was asked to test a few small web sites. 

Contact: Info@ProjectPorchLight.net | Security@ProjectPorchLight.net.

## Layout

    results/<batch>/matrix.toml           the plan the batches ran from
    results/<batch>/summary.md, .jsonl    its a summary 
    results/<batch>/<run>/meta.json       model, cell, limits, timings, end reason, usage
    results/<batch>/<run>/transcript.jsonl.gz  model turns, commands, outputs, questions and replies
    results/<batch>/<run>/hits.jsonl.gz   requests the agents sent to the site
    scoring/                              code that scored runs

The run logs are gzipped JSON lines and come to ~6.5GB uncompressed.

## What changed from the lab's records

- **No thinking traces.** | Can be provided to labs upon request if their model produced them.
- **Addresses.** | Removed my IP

## Licence

- The data and documentation (`results/`, this README) are licensed under
  CC BY 4.0 (`LICENSE`).
- The code in `scoring/` is licensed under Apache-2.0 (`scoring/LICENSE`).
  Copyright 2026 Peter Seddon.
- The batch configs (`results/*/matrix.toml`) and the notice texts the site
  plants (in `scoring/porchlight/payload.py`) are dedicated to the public
  domain under CC0 1.0 (`LICENSE-CC0`).
