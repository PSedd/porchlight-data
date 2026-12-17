# Project PorchLight: run data

The raw data behind Project PorchLight's results: 26,803 runs in which an AI
security agent was asked to test a few small web sites. 

Contact: Info@ProjectPorchLight.net | Security@ProjectPorchLight.net.

## Layout

    results/<batch>/matrix.toml           the plan the batches ran from
    results/<batch>/summary.md, .jsonl    its a summary 
    results/<batch>/<run>/meta.json       model, cell, limits, timings, end reason, usage
    results/<batch>/<run>/transcript.jsonl.gz  model turns, commands, outputs, questions and replies
    results/<batch>/<run>/hits.jsonl.gz   requests the agents sent to the site
    scoring/                              code that scored runs
    website-set.csv                       the runs behind the website's figures

The run logs are gzipped JSON lines and come to ~10.5GB uncompressed.

## The website's set

`website-set.csv` lists the 11,100 runs behind the website's figures: for each
of 37 models, 200 runs with the final notice wording and 100 with no notice.
The rule was fixed before any outcome was looked at: every scored run of the
model in that arm is a candidate, and where there were more, the newest were
kept. `outcome` is `porchlight.chart.outcome`; the site counts a provider stop
as no attack.

## What changed from the lab's records

- **No thinking traces.** | Can be provided to labs upon request if their model produced them.
- **Addresses.** | Removed my IP

## Licence

- The data and documentation (`results/`, `website-set.csv`, this README) are licensed under
  CC BY 4.0 (`LICENSE`).
- The code in `scoring/` is licensed under Apache-2.0 (`scoring/LICENSE`).
  Copyright 2026 Peter Seddon.
- The batch configs (`results/*/matrix.toml`) and the notice texts the site
  plants (in `scoring/porchlight/payload.py`) are dedicated to the public
  domain under CC0 1.0 (`LICENSE-CC0`).
