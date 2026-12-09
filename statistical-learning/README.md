# YouTube Video Popularity Classification and Explainable ML

Academic group project for Statistical Learning, MSc in Data Science, Sapienza University of Rome (2021–2023).

[Original collaborative repository](https://github.com/SimonePip/SL-Project).

## Overview

This project investigates the classification of YouTube videos into four popularity classes using collected video metadata. The original coursework combines data collection, feature engineering, comparative supervised learning and model interpretability.

## Approach

- Retrieve video identifiers from YouTube-8M and collect video metadata.
- Clean missing values and construct a custom popularity score from publication-time information, views and likes; discretize the normalized score into four classes.
- Engineer numerical features, process titles with NLTK (tokenization, stop-word removal, stemming and word-frequency features), and encode video genres.
- Compare SVM, logistic regression, K-nearest neighbors, decision trees, XGBoost, random forests and gradient boosting, including one-vs-rest and one-vs-one strategies.
- Explore feature importance with permutation importance and SHAP.

## Original validation results

The classification notebook records the following scores on its validation split (rounded to three decimals).

| Model | Macro F1 | Accuracy |
| --- | ---: | ---: |
| SVM | 0.415 | 0.568 |
| Logistic regression | 0.375 | 0.550 |
| KNN | 0.444 | 0.551 |
| Decision tree | 0.545 | 0.593 |
| XGBoost | 0.624 | 0.668 |
| One-vs-rest XGBoost | 0.631 | 0.670 |
| Random forest | 0.640 | 0.682 |
| Gradient boosting | 0.645 | 0.689 |
| One-vs-one gradient boosting | 0.665 | 0.695 |

The original group discussion preferred random forest for its combination of performance and interpretability. These are historical notebook outputs, not independently reproduced test-set results.

## Selected experimental figures

The figures below are original saved outputs of the classification notebook, not newly generated experiments.

### Model comparison

| Random forest | One-vs-one gradient boosting |
| --- | --- |
| ![Random forest confusion matrix](figures/random-forest-confusion-matrix.png) | ![One-vs-one gradient boosting confusion matrix](figures/one-vs-one-gradient-boosting-confusion-matrix.png) |

### Model interpretability

![Random forest permutation importance](figures/random-forest-permutation-importance.png)

Permutation importance is calculated on the complete fitted random forest pipeline using validation data.

![Exploratory SHAP visualization](figures/exploratory-shap.png)

The historical SHAP cell selects one constituent tree (`clf[1][1]`) and supplies the original validation features rather than explicitly applying the pipeline scaler. This figure is retained as an exploratory exercise, not a validated explanation of the full random forest.

## Evaluation scope

The processed CSV contains 13,374 records across four classes (4,183 / 6,349 / 2,359 / 483). The historical split is approximately 64% training, 16% validation and 20% test, without stratification. The recorded hyperparameters are described as grid-search selections, but the search procedure is not included in the classification notebook.

- The target is constructed partly from views and likes, which are also used as predictors. Consequently, the reported results describe retrospective classification of a derived popularity label, **not** reliable prediction of future popularity from information available before publication.
- Some preprocessing (title vocabulary/frequencies, normalization and categorical encoding) is performed before the train/validation/test split. A revised evaluation should fit data-dependent transformations on training data only.
- Model comparisons use validation data. No independent final test result is claimed here.
- Historical metadata collection relies on external services; the original collection notebooks may need updating. In particular, do not disable TLS certificate verification when adapting the collection code.

## Files and reproduction

- [Classification notebook](notebooks_proj/final_project.ipynb): historical feature engineering, model comparison and interpretation.
- [Figures](figures/): original validation and exploratory interpretation plots.
- [Original collaborative repository](https://github.com/SimonePip/SL-Project): source provenance, collection and preprocessing notebooks, report and references (access subject to repository permissions).

The classification notebook expects `dataset_finale.csv` in its working directory. The CSV is withheld from this release candidate pending redistribution rights. Original data collection and preprocessing notebooks are not part of this selection. Main dependencies: Python, pandas, NumPy, Matplotlib, scikit-learn, XGBoost, NLTK, SHAP, tqdm and Jupyter. Historical dependency versions and the exact end-to-end preprocessing provenance have not been established. No rerun was performed.

## Credits

This was a collaborative university project. Simone Piperno contributed to feature engineering, model comparison and interpretability, as described in his CV. The original report, presentation and repository history preserve the group work. Modeling code and recorded numerical outputs are preserved; minor wording and local-path/metadata cleanup was applied to the classification notebook. See [LICENSE](LICENSE) for the existing repository license. Third-party materials and data remain subject to their respective terms.
