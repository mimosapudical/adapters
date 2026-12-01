# MedCalc-Bench Verified → Harbor

## Overview

Full public test split: 1,100 cases, 55 calculators, 20 cases each. No training
or one-shot examples are adapted. Full Docker reference validation is complete.
Live-model parity and registry publication are pending.

## What is MedCalc-Bench Verified?

A corrected release of the NeurIPS 2024 MedCalc-Bench medical-calculation benchmark.
Each case has a patient note, question, clinical calculator, reference answer,
explanation and original grading bounds. Source:
https://github.com/nikhilk7153/MedCalc-Bench-Verified

Pinned source revision: `801592132bfd833f049b517a4e013e00a5fc40fa`.
The generator checks SHA-256 for the dataset, scorer and prompt source before use.
Dataset licensing is CC-BY-SA 4.0; attribution and source provenance remain in
this documentation and task metadata, outside the agent-visible workspace.

## Adapter Features

- Stable names based on original row numbers, full test split, deterministic CI shards.
- Original `check_correctness` function loaded from its AST without unused imports.
- Inclusive decimal bounds, Python integer rounding, date and gestational-age behavior retained.
- Untrusted numeric answers accept only bounded arithmetic, not Python calls or attributes.
  This deliberate input-safety restriction is the only scorer-language change; validated
  ordinary answers and boundary values are checked against the unrestricted original.
- Prompt prefix is extracted from upstream `apply_calc`; only an output-file instruction
  is appended. The standard CLI-agent interface is an adaptation of the code-augmented
  protocol, not a reproduction of the original chat controller or direct-answer table.
- Separate verifier, explicitly collected answer file, no gold files in the agent image.
- The native Harbor bridge preserves upstream chat messages and the 20-turn controller.
  Both parity sides use a fresh, credential-free Docker worker for each model code
  block. The host owns the API connection and Harbor receives only the final answer.
- Oracle replays the published reference answer. It checks packaging/grading, not
  independent clinical correctness of the published answer or a reconstructed calculation.

## Generated Task Structure

```
case-<row>/
  task.toml
  instruction.md
  environment/Dockerfile
  solution/solve.sh
  solution/answer.txt
  tests/Dockerfile
  tests/test.sh
  tests/grade.py
  tests/grading.py
  tests/upstream_evaluate.py
  tests/gold.json
```

Each role has its own Dockerfile. Only the verifier image contains grading code and gold data; the agent image contains neither. Answer artifacts are materialized at
`/workspace/answer.txt` in the fresh verifier, per the pinned Harbor runtime.

## Run Evaluation / Harness

Use `harbor run -p` for local evaluation. After the team publishes the dataset,
use `harbor run -d <published-dataset-id>`. The proposed release tags are `v1.0`
for the full dataset and `parity` for the frozen subset.

For local reproduction, from this directory:

```bash
uv sync --locked
uv run medcalc-bench-verified --output-dir datasets/medcalc-bench-verified
uv run harbor run -p datasets/medcalc-bench-verified -a oracle -n 2 --max-retries 0
uv run harbor run -p datasets/medcalc-bench-verified -a nop -n 2 --max-retries 0
```

Compatibility/runtime pin: Harbor `99218a4611e3bd76e49ce3b5f977e8c8134ad3ac` (0.23.0).
Container base: `python:3.12.12-slim-bookworm`; the first workflow records actual
build logs. The parity plan pins the evaluation image digest. Docker with Compose
is required.

To verify the current native bridge without a model key, run the same smoke
test used in CI on a Docker host:

```bash
bash scripts/smoke_native.sh /tmp/medcalc-native-smoke
```

The output directory must be new. The test verifies real container execution
with scripted replies, grading, and the captured answer and trace on three cases.

## Usage: Create Task Directories

```bash
uv run medcalc-bench-verified --output-dir /tmp/tasks
uv run medcalc-bench-verified --output-dir /tmp/pilot --limit 5
```

The CLI also accepts `--task-ids 1 2`, `--overwrite`, `--cache-dir`, and deterministic
`--shard-index K --shard-count N`. Unknown IDs, invalid shards, nonpositive limits,
modified cached inputs and unintended overwrites fail explicitly.

## Comparison with Original Benchmark (Parity)

The 55-case paired cohort draws one row per calculator from the pinned
20-row groups. The draw uses Python's `random.Random(1331887535)` with
calculator IDs and within-group row IDs ordered numerically. The seed was
chosen before evaluating this cohort. The plan records both the seed and
selected IDs and both sides reuse it across stages. The five pilot IDs are
kept separately and are not forced into the cohort.

On the fork's `medcalc-55-random-r40` branch, choose `pilot` first, then
`run-1`, `run-2`, and `run-3` using the previous successful run ID.
Download the workflow artifact for the frozen plan and its exact task IDs.

Formal model parity is pending, so `parity_experiment.json` is empty. The team
coordinates the agent version, exact model, budget, prompt and tool interfaces,
subset, and repeat count before the formal run.

Prepared proposal: 110 deterministic cases, two per calculator; five pilot cases
cover distinct calculators and decimal/integer/date outputs. Frozen IDs and a
verified image digest are in `validation/parity-plan.proposed-r15.json`.
The model, endpoint and team approval fields are deliberately blank.

The pinned test split contains 20 cases for each of 55 calculator IDs. The
110-case subset takes two per calculator by sorting its row IDs by SHA-256 of
`medcalc-parity-v1:` plus the row ID, then selecting the first two. This freezes
the sample without using answers or model results. Both runners use the same
frozen IDs. The SHA-256 ordering is a reproducible selection rule with a fixed
salt; it is not a draw with a published, independently sampled random seed.

To prepare a full-test plan, run `uv run python -m medcalc_bench_verified.parity
prepare --full-test --output full-test-plan.json` on one line. This freezes all
1,100 original test IDs and keeps the same five pilot IDs. Fill in the confirmed
plan fields, then use the same paired commands below with this plan. A full test
round runs 1,100 cases on each side. Use `--through-run 1` for the first full
round, and see `run-1/original/result.json` and `run-1/harbor-summary.json` for
its scores. The full-test run requires a persistent host and a model endpoint
accessible to both runners.

The original-side runner feeds the pinned controller directly from test rows. The
Harbor side reconstructs the same request from generated tasks and passes the
answer through artifact collection and a separate verifier. Both paths use the
same original controller, HTTP transport, pinned worker image and restricted
scorer. A shared worker limits each Python block to 30 seconds and 64 KiB of
console output. It starts without network access or host mounts. Review these
execution differences from the published native harness with the team before
running parity. A standard Codex or Claude Code evaluation remains pending.

For a team-approved hosted endpoint, fill the plan, pull its digest-pinned image
with Docker, and provide the API key in the execution environment:

```bash
uv run python -m medcalc_bench_verified.run_paired --plan approved-plan.json --output /new/evidence-directory --pilot-only
```

The five-case pilot summary records that full parity is incomplete. The
[fork validation workflow](https://github.com/mimosapudical/adapters/blob/medcalc-55-random-r40/.github/workflows/medcalc-live-parity.yml)
provides the same entry point. Select `stage=pilot` for the first run, enter
the team-confirmed plan details, and store the key as
the `MEDCALC_API_KEY` repository Actions secret. Pushes run only the offline
smoke. Live execution requires a manual dispatch with `smoke_only` turned off.

The driver follows the same paired order for every invocation. On a persistent
Linux Docker host, start with `--pilot-only`. After reviewing the pilot, run the
same command and output path with `--resume --through-run 1`, then advance
through runs 2 and 3. Completed stages are checked from their raw results and
reused. The driver checks the plan and adapter files before resuming and stops
on incomplete stages so their attempts can be inspected. It writes the full
mean, sample SEM and range-overlap summary after all three pairs are complete.
Use a persistent host for the full experiment if the pilot projects a longer
runtime than the hosted job allows.

The offline stub validates transport, Docker execution and grading. An exploratory
one-case local-model run exercised three matching requests per side and reached
its call cap on both sides. Both runs provide engineering evidence only.

Report original/Harbor raw run scores, mean ± sample SEM, per-calculator results,
errors, and the required overlap of run-score ranges. SEM = sample standard
deviation / sqrt(number of runs). Range overlap is the repository's acceptance
rule, not a formal proof of statistical equivalence. Retain raw traces and actual
API costs. Dataset and Hugging Face evidence publication remain pending.

## Notes & Caveats

Reference validation used Harbor Docker and a separate verifier on all 1,100
test cases. Oracle returned reward 1 on 1,100/1,100 and Nop returned reward 0 on
1,100/1,100, with zero exceptions among accepted trials. One initial shard
stopped before grading because its Docker daemon was unavailable. The final
aggregation replaced that shard with its infrastructure recovery and checked
distinct IDs and matching task checksums across controls.

Repeatability check: feeding the same pinned 1,100 reference answers into the
upstream grading function and the restricted scorer produced 1,100/1,100 on
both for each of five repeats, with no case-level changes. This check runs the
grade functions directly and makes no model calls. For the malformed text
`invalid`, the upstream grading function raises `NameError` for 1,040 numeric
cases and the score wrapper returns zero for the other 60 cases. Both paired
runners use the restricted scorer, which returns zero for that malformed text
on all 1,100 cases. An endpoint or infrastructure failure is recorded as a
failed run, rather than a graded answer.

- [Final reference evidence and raw trial artifacts](https://github.com/mimosapudical/adapters/actions/runs/44444712671)
- [Native transport and Docker smoke](https://github.com/mimosapudical/adapters/actions/runs/45017558842)
- [Exploratory local-model transport run](https://github.com/mimosapudical/adapters/actions/runs/45018712034)

The original oracle replays the released gold files. Numerical answer handling
uses restricted Python arithmetic for both sides of the proposed experiment.
The live comparison covers the resulting shared code execution configuration
and the selected subset. The standard CLI agent sees an output-file instruction
and is evaluated separately from the matched native-controller pair.

## Installation / Prerequisites

Python 3.12+, uv, Linux Docker Engine with Compose; access to pinned public GitHub
files during generation. No GPU or model key is needed for oracle validation.
`uv sync --locked` installs the pinned Harbor test runtime. Production adapter
logic itself uses only the Python standard library.

## Troubleshooting

- A digest failure means the input is not the pinned release; do not bypass it.
- A missing answer scores zero. A missing scorer/gold or container error is an
  infrastructure failure and must not be described as model failure.
- CI fails for missing trials, exceptions, incorrect rewards, or shared verification.
- Structural validation currently reports missing completed parity. Do not fabricate
  an experiment entry to make that check green.

## Citation

MedCalc-Bench: Evaluating Large Language Models for Medical Calculations.
NeurIPS 2024 Datasets and Benchmarks. https://arxiv.org/abs/2406.12036

Harbor Adapters and Harbor-Index: Infrastructure and a Curated Meta-Dataset for
Large-Scale Agentic Evaluation. https://arxiv.org/abs/2609.04298

```bibtex
@inproceedings{khandekar2024medcalc,
  title = {MedCalc-Bench: Evaluating Large Language Models for Medical Calculations},
  author = {Khandekar, Nikhil and others},
  booktitle = {Advances in Neural Information Processing Systems},
  year = {2024},
  url = {https://arxiv.org/abs/2406.12036}
}
```

Runtime: https://github.com/harbor-framework/harbor/tree/99218a4611e3bd76e49ce3b5f977e8c8134ad3ac

## Authors & Contributions

Original benchmark and dataset: MedCalc-Bench / Verified contributors.
Adapter implementation and validation: Jingzhi Chen, with Codex assistance.
