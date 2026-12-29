# Running and interpreting audits

## Install

```bash
uv tool install eval-audit   # or: pipx install eval-audit
eval-audit --version
```

## Inputs

Two files describe an audit:

- `study.yaml`: benchmark/task family, harness, agents, outcome, claims,
  inference settings, and cost view.
- `runs.parquet`: one row per agent-task observation, with `agent_id`,
  `harness`, `task_id`, `success`, `outcome_status`, token/cost fields, and
  `cost_provenance`.

## Run the synthetic example

From a source checkout with uv, run the demo without API keys:

```bash
uv run --locked eval-audit audit examples/byo-minimal/study.yaml \
  --runs examples/byo-minimal/runs.parquet \
  --out-dir /tmp/eval-audit-reports \
  --html
```

See the [worked example](../examples/byo-minimal/README.md) for the output and how to adapt the fixture.

## Bring your own data

With your study and run data in `my-study/`, run the complete audit.
To create those inputs from scratch, start with the scaffold below.

```bash
eval-audit audit my-study/study.yaml --runs my-study/runs.parquet
```

It writes deterministic artifacts under `reports/<study_id>/`: `check.json`,
`analysis.json`, `report.md`, and `summary.json`.

Add `--html` for a static view alongside the Markdown.

To gate a CI pipeline on the evidence:

```bash
eval-audit gate my-study/study.yaml --runs my-study/runs.parquet \
  --min-readiness ready_with_warnings \
  --allow-verdict switch \
  --allow-verdict hold
```

Review multiple completed audits as an evidence index. The portfolio reads
existing `summary.json` artifacts. It does not recompute analyses, and its rows
are declared audits rather than a universal model ordering:

```bash
eval-audit portfolio reports --out portfolio.md   # or --json
```

### Step-by-step flow

`audit` bundles the pipeline. The individual steps are also exposed for
inspection and reproducibility. From a source checkout with uv and the CLI installed, run:

```bash
eval-audit init my-study
# edit my-study/make_runs.py and my-study/study.yaml
uv run --locked python my-study/make_runs.py
eval-audit validate my-study/runs.parquet my-study/study.yaml
eval-audit check my-study/study.yaml --runs my-study/runs.parquet
eval-audit analyze my-study/study.yaml --runs my-study/runs.parquet
eval-audit report my-study/study.yaml --runs my-study/runs.parquet
```

`validate` checks the input schemas. `check` evaluates whether the declared comparison is audit-ready. Analysis,
reporting, and gates share the same evidence boundary. `report` and `audit`
publish complete artifact sets.

`summary.json` records artifact hashes. Portfolio readers reject interrupted,
stale, or invalid audits. Re-run the audit to replace an incomplete generation.

Inspect machine-readable contracts without maintaining a separate schema copy:

```bash
eval-audit spec schema --model study
eval-audit spec schema --model run
eval-audit spec schema --model summary
```

### Input references

- [docs/INPUT_CONTRACT.md](INPUT_CONTRACT.md): `runs.parquet` field reference
- [docs/STUDY_SCHEMA.md](STUDY_SCHEMA.md): `study.yaml` field reference

## Work from source

Developer commands, test lanes, and enforced rules live in [AGENTS.md](../AGENTS.md).

See [architecture and change recipes](architecture.md) for ownership and focused verification.

## Reading the verdicts

The [statistical analysis](design-stats.md) resamples paired task IDs with
replacement to form a seeded percentile interval for the difference in
success rates. Individual rates have Wilson intervals. Compare the bootstrap
interval's **half-width** with the target minimum detectable effect to judge
precision. A wide interval leaves uncertainty about the effect.

Within each declared family of claims, Holm–Bonferroni controls the
family-wise error rate or Benjamini–Hochberg controls the false discovery
rate. The [decision rules](../eval_audit/report/decisions.py) use adjusted
p-values. The cost–quality frontier checks for dominance first, subject to
the study's [cost provenance](design-ingest.md#cost-provenance-modes).

| Verdict | Meaning |
| --- | --- |
| `switch` | The adjusted test supports choosing the treatment, subject to cost acceptance. |
| `hold` | The adjusted test favors the control. |
| `drop_from_shortlist` | Treatment is dominated on cost-quality. |
| `rerun_more_n` | Collect more paired tasks to improve precision. |
| `hedge_on_cost` | Quality is unclear, so cost should drive the choice. |
| `inconclusive_no_action` | The audit does not support a change. |

## Example reports

| Report | Shows |
| --- | --- |
| [GAIA HAL Generalist](../reports/gaia-hal-generalist/report.md) | `hedge_on_cost` under one HAL harness. |
| [TAU-bench Airline Tool Calling](../reports/tau-bench-airline-tool-calling/report.md) | Multiple claims, including `hedge_on_cost` and `drop_from_shortlist`, with `as_reported_only` cost provenance. |
| [HumanEval Direct Completion](../reports/humaneval-direct-completion/report.md) | Controlled original-evidence audit. |
| [SWE-bench Verified OpenHands](../reports/swe-bench-verified-openhands/report.md) | `switch` with `cost_not_available` suppression. |
| [Terminal-Bench 2.0 Mux](../reports/terminal-bench-2-mux/report.md) | Public Mux submissions with `cost_not_available` suppression. |
| [BYO minimal](../reports/byo-minimal/report.md) | Small synthetic BYO example with a `switch` verdict. |

### Synthetic verdicts

The synthetic gallery illustrates how the verdicts (`hold`, `rerun_more_n`, and
`inconclusive_no_action`) render in a full report.

- [reports/decision-gallery/report.md](../reports/decision-gallery/report.md)
- [examples/decision-gallery/README.md](../examples/decision-gallery/README.md)
