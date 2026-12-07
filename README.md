# Neutral Sentiment Misclassification in Aspect-Based Sentiment Analysis

## Overview

This repository contains the experimental code accompanying a thesis investigating neutral sentiment misclassification in Aspect-Based Sentiment Analysis (ABSA) using fine-tuned RoBERTa-base and DeBERTa-v3-base models on the SemEval-2014 Restaurants dataset.

The study examines three research objectives:

- The influence of class imbalance on neutral sentiment classification.
- The effectiveness of class reweighting, back-translation and their combination.
- The linear separability of neutral sentiment from positive and negative sentiment in internal model representations.

## Repository structure

The experimental pipeline consists of eight notebooks:

| Notebook | Description |
|---|---|
| 01 | Data inspection and cleaning |
| 02 | Data preparation and tokenisation |
| 03 | Baseline model fine-tuning |
| 04 | Class reweighting |
| 05 | Back-translation augmentation |
| 06 | Combined class reweighting and back-translation |
| 07 | Comparative performance analysis |
| 08 | Representation extraction and linear probing |

## Experimental environment

The original experiments were conducted using Kaggle Notebooks with NVIDIA Tesla T4 GPUs.

The recorded computational environment included:

- Python 3.13.16 and 3.13.18
- PyTorch 2.11.0
- CUDA 13.0 for GPU-enabled runs
- Hugging Face Transformers 5.20.2
- Hugging Face Datasets 4.8.5
- Hugging Face Accelerate 1.15.0
- Hugging Face Tokenizers 0.23.3
- NumPy 2.1.3
- pandas 2.3.3
- scikit-learn 1.6.1

Additional dependencies are listed in `requirements.txt`.

## Setup

Create a virtual environment using the appropriate Python version. Install the matching PyTorch build following the official installation instructions:

https://pytorch.org/get-started/locally/

Install the remaining dependencies:

`pip install -r requirements.txt`

Package availability and compatibility outside the original Kaggle environment have not been independently verified.

## Dataset

The experiments use the SemEval-2014 Task 4 Restaurants dataset introduced by Pontiki et al. (2014).

Original shared task:

https://alt.qcri.org/semeval2014/task4/

The dataset was acquired through the following repository:

https://github.com/kmayutrisna/SemEval-Dataset

Obtain the dataset through an authorised distribution channel before executing the notebooks. The original data and derived datasets should not be redistributed without verifying the applicable usage permissions.

Notebook 01 expects exactly one copy of each of the following XML files under `data/raw/` or the directory specified by `ABSA_RAW_DIR`:

- `Restaurants_Train.xml`
- `Restaurants_Test_Data_PhaseA.xml`
- `Restaurants_Test_Data_phaseB.xml`
- `Restaurants_Test_Gold.xml`

Notebook 01 performs data inspection, cleaning and CSV export. Notebook 02 prepares the training, validation and test datasets and performs tokenisation.

The conflict sentiment category is excluded from the experiments. The resulting classification task consists of three sentiment categories: negative, neutral and positive.

## Pretrained models

The pretrained classification and translation models were obtained through Hugging Face:

- `FacebookAI/roberta-base`
- `microsoft/deberta-v3-base`
- `Helsinki-NLP/opus-mt-en-de`
- `Helsinki-NLP/opus-mt-de-en`

The translation models support English–German–English back-translation of neutral training instances.

## Experimental procedure

The notebooks follow the numerical order of the experimental pipeline. Both classification architectures are evaluated under four training conditions:

- Standard baseline fine-tuning
- Class reweighting
- Back-translation augmentation
- Combined class reweighting and back-translation

The experiments reported in the thesis use a random seed of 42. Identical validation and held-out test sets are used across experimental conditions to ensure consistent comparison.

Validation macro-F1 is used for checkpoint selection. Classification performance is assessed using overall and class-specific evaluation metrics, including precision, recall, F1-score and confusion matrices.

Final-layer sentiment representations are additionally examined using multiclass and balanced one-versus-rest linear probing.

## Reproducibility

The original experiments were conducted in Kaggle. Portable versions of the notebooks are provided where available to facilitate execution outside the original environment.

End-to-end execution of the reconstructed repository has not been independently verified. Hardware, software versions, model revisions and computational differences may affect reproducibility.

Some original intermediate artefacts and trained model checkpoints may not be available. Consequently, reproducing certain stages may require rerunning earlier notebooks or recreating intermediate outputs.

Historical results, where provided, reflect the original experiments and are not guaranteed outcomes of subsequent runs.

## Data and code usage

The code is provided for academic transparency and reproducibility. Ownership of the original dataset and pretrained models remains with their respective rights holders. Their applicable licensing and redistribution conditions must be respected.

# ABSA datasets and generated preprocessing files
data/raw/
data/semeval_prepared/
data/semeval_preprocessing_final/
data/augmented/

# Experimental artefacts
outputs/
predictions/
embeddings/
representations/
checkpoints/
backups/

# Archives
*.zip
*.tar.gz
*.7z

# Authentication credentials
kaggle.json
.kaggle/
.huggingface/
.env
.env.*

## Reference

Pontiki, M., et al. (2014). SemEval-2014 Task 4: Aspect Based Sentiment Analysis.

https://aclanthology.org/S14-2004/
