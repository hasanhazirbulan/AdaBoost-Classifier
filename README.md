# AdaBoost Classification Experiment

## Project retrospective

**Problem.** Zero-coded values can distort classifier experiments.

**Engineering decision & trade-off.** Count zero values in selected columns, filter and compare classifiers with training-set scaling.

**What changed / evidence.** Notebook computes classifier metrics and confusion matrices; no clinical validation. See [project source](AdaBoostClassifier.ipynb).

**What I would do differently today.** Compare explicit imputation and dropping on identical folds, report minority recall and calibration.

