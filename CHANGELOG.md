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

## Notebooks 01–02 portability update
- Removed Kaggle boilerplate and absolute paths; cleared outputs.
- At that intermediate revision, Notebook 01 was inspection-only; superseded by the recovered complete version below.
- Notebook 02 writes directly to Notebook 03 input directory, removes intermediate backup, retains final backup and checks historical CSV hashes.
- Tokenizer revisions pinned to baseline model revisions (historical tokenizer identity unverified).
- Static syntax and schema validation only; no data or training execution.

## Recovered complete Notebook 01
- Restored original extraction, overlap removal, exports and integrity checks from the complete 37-cell source.
- Added portable paths, unique XML discovery and fail-fast checks for missing exports and remaining overlap. Figures are written directly to the analysis directory.
- Preserved nested CSV export structure; Notebook 02 discovers files recursively.
- Cleared stored outputs and added section headings. Static validation only; original XML files are required for full execution.
