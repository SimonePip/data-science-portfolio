# Neural Network Calibration

Individual coursework developed by Simone Piperno in 2022 for Neural Networks for Data Science Applications, MSc in Data Science, Sapienza University of Rome.

## Objective

Investigate the relationship between classification accuracy and confidence, compare cross-entropy and focal loss, and explore conformal prediction for uncertainty quantification.

## Methods

- Feed-forward neural network for three-class classification of white wine quality (UCI Wine Quality dataset).
- Confidence histograms, reliability diagrams and an assignment-specific implementation of expected calibration error (ECE).
- Focal loss with a comparison against cross-entropy.
- Conformal prediction following the guided coursework protocol.

## Original results

| Training loss | Test accuracy | Reported calibration error |
| --- | ---: | ---: |
| Cross-entropy | 73.22% | 0.135 |
| Focal loss (gamma = 1) | 73.39% | 0.069 |

These are the original 2022 notebook outputs, not results from a new experiment. The notebook deliberately retains the assignment's simplifications, including the reuse of the test set for conformal calibration and evaluation discussed in the instructions. The reported calibration-error implementation uses an unweighted mean and inconsistent confidence/accuracy bin boundaries, so it is not standard ECE. The baseline uses a softmax output with a cross-entropy loss configured as `from_logits=True` (historical Keras behavior has not been verified). The supplied preprocessing fits the scaler before splitting the data. The conformal plots show class inclusion counts rather than per-example prediction-set sizes; no independent coverage evaluation is reported. These results should therefore be interpreted in the context of the teaching exercise, not as an independent benchmark.

## Files and execution

- [Original coursework notebook](notebooks/neural-network-calibration.ipynb): historical code, technical assignment context, analysis and saved outputs; registration number, identifying metadata and administrative upload instructions omitted.
- The notebook uses Python, TensorFlow/Keras, NumPy, pandas, scikit-learn and Matplotlib. The data download is included in the notebook. The original environment was Google Colab; package versions were not independently validated.

The notebook includes the original references to Guo et al. (2017), Mukhoti et al. (2020) and Angelopoulos and Bates (2021). Technical course-provided instructions are retained for context; publication rights for course material should be confirmed before making this repository public.
