# eval-audit

[![License: MIT](https://img.shields.io/github/license/adamthuvesen/eval-audit)](LICENSE) [![Python 3.14+](https://img.shields.io/badge/python-3.14%2B-blue)](pyproject.toml)

Does a higher benchmark score justify switching models? `eval-audit` takes
results you already have, pairs them by task, and writes a Markdown report
with a verdict for each claim. It shows how much the success rate changed,
how uncertain that estimate is, and what the available costs can tell you.

## A 12-point lead on TAU-bench Airline

On the same 50 tasks under the Tool Calling harness, o4-mini High succeeded
on 56% of tasks and Claude 3.7 Sonnet on 44%. The audit counts three Claude
errors as failures.

| Evidence | o4-mini High vs. Claude 3.7 Sonnet |
| --- | --- |
| Success rate difference | +12 percentage points |
| 95% paired bootstrap interval | −6 to +28 percentage points |
| Holm-adjusted *p* across three claims | 0.5471 |
| Reported run totals | $8.38 vs. $15.45 |

**Verdict: `hedge_on_cost`.** The interval includes zero, so the data leave
open which model performs better. If cost decides the choice, o4-mini High
had the lower reported total. The [full audit](reports/tau-bench-airline-tool-calling/report.md)
uses HAL's totals (`as_reported_only`) because the reconstructed costs failed
to match them.

## How it works

1. **Pair the outcomes.** The audit matches results by task ID within one
   harness. It averages repeated runs of each task so that tasks with more
   runs carry no extra weight in the comparison.
2. **Estimate uncertainty.** It resamples whole task pairs to estimate a
   confidence interval for the success rate difference. It adjusts p-values
   across the claims you grouped together in the study.
3. **Choose a verdict.** The audit first checks whether another option is
   at least as good and costs less, or performs better at the same cost.
   Otherwise, it weighs the adjusted test, the interval, and any documented
   cost gap. Missing costs rule out cost-based verdicts.

## Reproduce the audit

From the repository root with [uv](https://docs.astral.sh/uv/) and Python 3.14+,
run the [study](studies/tau-bench-airline-tool-calling.yaml) against the
committed results. No model calls or API keys are needed.

```bash
uv run --locked eval-audit report studies/tau-bench-airline-tool-calling.yaml \
  --out-dir /tmp/eval-audit-reports
```

Open `/tmp/eval-audit-reports/tau-bench-airline-tool-calling/report.md`.
The same directory contains `check.json`, `analysis.json`, and `summary.json`.

## Audit your own results

Start with the [worked example](examples/byo-minimal/README.md) to declare
claims in `study.yaml` and supply per-task outcomes in `runs.parquet`.
Both models must cover the same tasks. The audit
[refuses cross-harness claims](reports/cross-harness-confound/notes.md).

## Documentation

- [Audit guide](docs/audit-guide.md) covers installation, CI gates, and example reports.
- [Study schema](docs/STUDY_SCHEMA.md) explains how to declare claims and set inference and cost options in `study.yaml`.
- [Run data format](docs/INPUT_CONTRACT.md) lists the required fields and constraints for `runs.parquet`.
- [Statistical methods](docs/design-stats.md) explain task pairing, multiple comparisons, and sensitivity checks.
