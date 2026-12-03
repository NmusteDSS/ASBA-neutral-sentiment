# Changes from original Notebook 03

- Preserved original source file unchanged; removed stored outputs from public copy.
- Removed Kaggle boilerplate, failed-run execution, post-hoc diagnostics and failed-run archive dependency.
- Moved numerical stability callback before Trainer creation and readiness checks after all function definitions.
- Added finite forward-pass checks for both models before training; reseed afterwards. Monitoring now applies to both models, unlike historical runs; timings and exact numerical equivalence require fresh validation.
- Fixed FP32 training on all GPUs (original successful T4 runs used FP32; original code could enable BF16 on other hardware).
- Pinned pretrained revisions to recorded original hashes instead of resolving latest revisions.
- Added configurable paths, seeds and fresh output protection. Retained training hyperparameters, data preparation, evaluation and backup logic.
- Replaced hardcoded findings with current-run metrics; retained historical findings separately. Historical DeBERTa FP16 initialisation produced non-finite predictions; corrected FP32 run succeeded.
- Recorded available dependency versions; remaining dependencies unpinned pending original environment export.
- Static syntax and notebook schema validation only; full execution requires preprocessing bundle and CUDA environment.
