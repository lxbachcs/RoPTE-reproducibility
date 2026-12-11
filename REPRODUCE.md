# Reproducing the corrected RoPTE study

The active implementation is `revision/`. In the development workspace, the historical `artifact/`, `results/`, old synthetic studies and unused solvers in `code/ropte/` do **not** implement the revised experimental protocol. Only the directed `PathSet` and associated small graph-test helpers are imported from inherited code. The packaged corrected artifact includes just those exact helper definitions, with a provenance manifest; historical code and results are excluded.

## Environment and public inputs

Reference environment: Python 3.13 on ARM macOS. The exact observed package versions are recorded in `review/environment-frozen.txt`; install them in a fresh virtual environment if reproducing that environment. CPU execution suffices; no Gurobi license or GPU is required. Platform-dependent LP ties and floating-point arithmetic can produce different optimal routes, so objective agreement and realized loads must be checked separately.

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install -r review/environment-frozen.txt
.venv/bin/python revision/fetch_inputs.py
.venv/bin/python revision/prepare_traces.py
.venv/bin/python -m pytest revision/tests -q
```

`fetch_inputs.py` downloads the two original TOTEM archives from the URLs in `data/download-manifest.json`, checks byte counts and SHA-256, and fetches the public DOTE source at commit `43e628bd457e31958eba4f696e3de869d3e7789e`. Existing mismatched inputs are rejected rather than silently replaced. Dataset citation/source information is retained in the manifests. The source pin and SHA-256 of `dote.py` are in `data/upstream-dote.json`. External code and data retain their upstream terms; no new license is asserted for them.

## Recorded evidence

- `results-revision/main/{abilene,geant}`: final protocol, per-window JSONL, routing NPZ, summary and terminal completion marker.
- `results-revision/dote/{abilene,geant}`: all ten learning curves per trace, selected checkpoints, five seed-level routing files and window results, and terminal completion marker.
- `results-revision/analysis/`: common-window paired statistics with 6/24/48-hour moving-block sensitivity. Five seeds are not five independent demand traces.
- `results-revision/stress/`: fixed synthetic bursts, capacity multipliers, all physical-link failures at prescribed times, overload-trip sensitivity, and certificates for every policy on the same set. Complete sampled indices, seeds and failure sets are in `protocol.json`.
- `results-revision/solver-audit/`: six preselected windows, both HiGHS algorithms, independent CLARABEL, cold column generation and column reuse. Preserve `optimal_inaccurate`/failed statuses; an audit can complete without every solver passing.
- `results-revision/diagnostics/`: calibrated-score/radius distributions, tail-driving commodities, forecast errors, capacity-scale sensitivity to target eligibility, empirical coverage, original-XML presence versus explicit-zero audits, and raw-XML verification of the largest training-prefix entry.
- `review/numeric-verification/`: full-window recomputation of saved routing normalization, utilization, overload flags, joint certificates and source/input hashes. This checks numerical records, not the statistical assumptions or manuscript claims.
- `results-revision/latency/`: separately timed, warmed component calls after other named experiment jobs stop. This excludes telemetry, network I/O and forwarding installation. It is not deployed end-to-end latency.

Interrupted and unconditioned failed runs are retained separately in this development workspace for audit history. They must not be merged with the final benchmark results. A `windows.jsonl` without a terminal `completion.json` is partial evidence.

## Full rerun

Use a fresh extracted artifact directory, or first move the existing `results-revision` to a separately named preserved directory. The driver refuses to overwrite an existing result tree. It runs the datasets serially and stops if a required process fails.

```bash
.venv/bin/python revision/reproduce.py --experiments
```

The reference Abilene run uses the unconditioned implementation. The GÉANT run uses the identical robust program with a change of demand units when coefficients exceed 1,000. Abilene's observed demands, forecasts and radii remain below that threshold, so the conditioned implementation would dispatch to the same original solver there. Large-radius conditioning is tested for objective equivalence and direct original-unit certificate agreement; it does not cap radii or switch to nominal routing.

Training performs five seeds, two learning rates per seed and at most 40 epochs. The main benchmark uses every eligible chronological test window, not only a sampled subset. Stress and solver audits use their separately declared deterministic subsets. Runtime depends on hardware and conditioning; the long GÉANT full run should be allowed to finish. Do not infer a stopped process from sparse progress logging alone.

## Regenerate presentation artifacts

After both networks' required result files are complete:

```bash
.venv/bin/python revision/reproduce.py --figures-only
cd manuscript
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
latexmk -pdf -interaction=nonstopmode -halt-on-error supplement.tex
```

`build_results.py` rejects partial benchmark/stress outputs. It generates the new `_revised` tables and `figures/revised` plots, with an input-hash manifest. Historical `_gen` tables are excluded from the corrected result section. Reconcile numerical prose against generated values and inspect the rendered PDF; a successful build alone does not validate claims, captions or page limits.

## Interpretation boundaries

The main objective is offered-load maximum utilization in a fixed candidate pool. A normalized routing can still overload physical links. Conformal coverage requires exchangeable joint scores; chronological trace partitions do not establish that assumption. Finite-grid risk selection separately requires iid validation losses. The burst/cascade studies are synthetic interventions on measured base demands, not measured outages or guaranteed shift adaptation. DOTE comparisons concern the public network/objective adapter under the shared protocol, not all learned TE systems.

## Redesigned controller and manuscript alignment (11 December 2026)

`revision/run_certificate_risk.py` implements the robust/scenario policy grid and rolling screening. Authoritative redesigned outputs are `results-revision/certificate-risk/{abilene,geant}`; the historical static version is preserved separately in `revision-dev-checkpoint/claims-backup/pre-scenario/`. Both saved runs deploy scenario routing throughout. `protocol.json` records the selected policies, code hashes, grid and update schedule; `windows.jsonl` and `routes.npz` retain decisions and outcomes.

The four-hour/seven-day scenario offsets are raw matrix-index offsets. Daily screening uses eligible-window counts (288 per nominal Abilene day, 96 per nominal GÉANT day), not calendar boundaries; gaps can change elapsed durations. Whole-calibration static screening initializes the policy, and the first rolling test uses the latest nominal week. If initialization has no passing candidate, the runner stops; a later empty screen retains the previous policy without a fresh risk qualification.

Development used tuning windows and the final 30% of calibration after an earlier static test evaluation. That reuse and overlapping histories fall outside the fixed-candidate iid theorem. Reproducing a low empirical exceedance rate does not prove population-risk control. The manuscript rewrite does not alter the code, saved data, test results or tuning choices. The focused numerical verification and immutable result hashes are in `review/framework-rewrite-20261211/`.

## Pro-review diagnostics (11 December 2026)

Original experiment outputs are preserved. After the original experiments, run for each dataset (`abilene`, `geant`):

```sh
.venv/bin/python revision/pro_polish_audit.py --dataset abilene --solver
.venv/bin/python revision/pro_polish_bootstrap.py --dataset abilene
.venv/bin/python revision/build_results.py
.venv/bin/python revision/build_qualitative.py
```

Repeat the first two commands with `--dataset geant` before the final generator call. The generator uses completed 100,000-draw refinements when present and rejects partial 33-row files. Diagnostics reside in `results-revision/pro-polish/`. The fixed-set control reuses saved float32 routes; the scalar control starts after 7D test observations. Both are exploratory. Full original counterfactual C/T/X tensors were not persisted, so restricted-family screens and calibration-wide strict/tolerant pass changes need regeneration. The full reproduction driver now explicitly runs certificate-risk scoring before matched analysis.
