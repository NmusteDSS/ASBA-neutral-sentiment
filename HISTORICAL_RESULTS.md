# Preliminary Baseline Findings

## Experimental scope

Dataset: SemEval-2014 Restaurants
Task: Three-class aspect-term sentiment classification
Models: RoBERTa-base and DeBERTa-v3-base
Training seed: 42
Training annotations: 2889
Validation annotations: 718
Neutral validation annotations: 132

Conflict annotations were excluded.
The official test set was not used for model evaluation.

## Overall performance

RoBERTa achieved a validation macro F1 of 0.7394,
compared with 0.6893 for DeBERTa.

RoBERTa achieved a neutral F1 of 0.5692,
compared with 0.4706 for DeBERTa.

Both models exhibited the following class-level
F1-score hierarchy:

Positive > Negative > Neutral

## Neutral misclassification

RoBERTa misclassified 60 of 132 neutral annotations
(45.45%).

DeBERTa misclassified 76 of 132 neutral annotations
(57.58%).

Both architectures misclassified neutral sentiment
as positive more frequently than as negative.

## Shared neutral classification outcomes

Both models correct: 51 (38.64%)
Only RoBERTa correct: 21 (15.91%)
Only DeBERTa correct: 5 (3.79%)
Both models incorrect: 55 (41.67%)

These results demonstrate substantial overlap
in neutral classification errors.

## Research implications

The observed results motivate further investigation
of class imbalance, class-reweighting, back-translation
augmentation and internal representation separability.

The current results do not establish a causal
relationship between class imbalance and neutral
misclassification.

## Limitations

- Only one training seed was evaluated.
- Results are based on the validation set.
- Hyperparameters were not systematically optimised.
- No class-reweighting or augmentation was applied.
- Representation separability has not yet been evaluated.
- Results concern SemEval rather than Yelp reviews.
- Numerical stability monitoring differed between models.

These findings are preliminary and should not be
interpreted as definitive architectural superiority
or as findings about Yelp reviews.
