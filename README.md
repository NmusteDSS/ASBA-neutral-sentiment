# ABSA neutral sentiment — SemEval-2014 baseline

This repository snapshot reproduces Notebook 03 only. Notebooks 01–02 and their original data are required for end-to-end reproduction and are not included.

## Setup
Original recorded environment: Python 3.13.16, PyTorch 2.11.0+cu130, CUDA 13.0, one Tesla T4 (14.56 GiB). Create a virtual environment using the matching Python version. Install the matching PyTorch CUDA build using the official PyTorch installation instructions, then run `pip install -r requirements.txt`. Package availability and compatibility have not been independently verified. Additional dependencies were not versioned in the source; capture `pip freeze` from the original Kaggle environment if possible.

## Data
Obtain the original SemEval data through its authorised distribution channel. Run Notebooks 01 and 02 (not included) or obtain the original `semeval_preprocessing_final.zip` privately. Extract it so `data/semeval_preprocessing_final/preprocessing_config.json` exists alongside `split_config.json`, `split_checksums.json`, `splits/` and the tokenizer directories specified by the configuration. Alternatively set `ABSA_PREPROCESSING_DIR` to the actual extracted directory. The notebook verifies split checksums against the supplied manifest. Do not publish dataset text or prediction files without checking redistribution rights.

## Run
From the repository root, start `jupyter lab`, open `notebooks/03_baseline_finetuning.ipynb`, restart the kernel and run all cells. Internet access is needed for uncached pinned model revisions. Use one CUDA GPU and sufficient disk space for both models, checkpoints and backup archives. The default seed is 42; set `ABSA_SEED` before launching Jupyter for 123 or 2024. Set `ABSA_OUTPUT_DIR` to override the default output path. Each run requires a fresh output directory. Results, logs, checkpoints and verified archives are generated under `outputs/` by default. Keep these private unless redistribution is permitted.

## Evaluation
Validation macro F1 selects the best checkpoint. The official test set is not evaluated. See HISTORICAL_RESULTS.md for original seed-42 results, not guaranteed outputs of a new run. Hardware and library differences may affect results. Static syntax and notebook schema checks passed; no GPU training or dependency installation was performed for this revision.
