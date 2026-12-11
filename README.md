# Corrected RoPTE reproducibility artifact

This package implements the revised measured-trace study for “RoPTE: Routing and Utilization Certificates for Small WANs.” It is separate from the historical synthetic artifact.

Start with `REPRODUCE.md`. Install the recorded Python environment, fetch and verify the public inputs and pinned DOTE source, then run `python -m pytest revision/tests -q`. The upstream downloads retain their own terms; this package does not assert a new license for third-party code or data.

Prepared measured input arrays are included in `data/processed/`; the raw public archives can be fetched and verified separately. Redesigned controller decisions and routes are in `results-revision/certificate-risk/`; post-review diagnostics and 100,000-draw intervals are in `results-revision/pro-polish/`.

Complete recorded outputs are in `results-revision/`, including all five learned checkpoints/routes per trace, every main benchmark window, paired statistics, stress inputs/results and raw solver statuses. The independent-solver audit is complete even where a solver returns an inaccurate status; those outcomes are retained and must not be treated as passing checks.

The exact inherited path-incidence and graph-test helpers are included with provenance. Unused historical solvers, synthetic generators, unsupported failure models, manuscript sources, review correspondence and credentials are excluded. Figure/table generation writes only new presentation artifacts under `manuscript/`; the LaTeX manuscript itself accompanies the paper separately.

For a fresh full rerun, preserve or rename the supplied `results-revision/` first, then use `python revision/reproduce.py --experiments`. For presentation regeneration from supplied records, use `python revision/reproduce.py --figures-only`. The driver never overwrites an existing experiment result tree implicitly.

A routing certificate is not a delivery guarantee when it exceeds one. Chronological traces do not establish score exchangeability; empirical coverage and physical overload are reported separately. The DOTE comparison is an adapter of the public network and objective, not a reproduction of all original-system components. Burst/failure/cascade tests are declared synthetic interventions, not observed outages.

## Download

Download `08-Reproducibility.zip` from the [v2026.12.11 release](https://github.com/lxbachcs/RoPTE-reproducibility/releases/tag/v2026.12.11). Extract it and follow the instructions inside the `reproducibility/` directory.

SHA-256: `d7e77d88cc225ffbcdabf1334c6bd45a1dbcecf4229d51bf2d8dc1ee7843d884`.

Validation: 38 tests passed with checksum-verified cached upstream inputs; figures and tables were regenerated. Full experiments were not rerun during packaging. A fresh upstream download timed out, so the validation used the verified cache. No manuscript acceptance or publication is implied.
