# Experiment documentation standard

Each historical experiment is imported as an evidence-backed record. The Git commit date is the publication/import date, not the original experiment date.

For each major experiment document:

1. Observed problem and hypothesis.
2. Reference checkpoint and technical design (credit prior work).
3. Actual implementation and configuration, including data split and training budget.
4. Numerical results, operating points and relevant plots.
5. Error analysis and uncertainty where available.
6. Engineering decision: retain, reject, defer or investigate.
7. Limitations, missing evidence and reproduction instructions.

Do not label every comparison an ablation. A controlled ablation isolates a change under comparable conditions; exploratory benchmarks and unmatched continuation runs must be identified separately. Retain negative results. Never reconstruct missing metrics or claim unexecuted tests.

The first repository import establishes scope and evaluation conventions. Subsequent commits will import baseline evidence, error analysis, targeted experiments and model-selection evidence, with original artifacts or fingerprints where available.
