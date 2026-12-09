# Fundamentals of Data Science — Numerical Optimization and Classical ML

Collaborative coursework from the MSc in Data Science at Sapienza University of Rome (winter semester 2021). The selected notebooks retain the original algorithms and historical outputs; they are archived for illustration, not presented as validated research results.

## Projects

| Notebook | Focus |
| --- | --- |
| [Numerical optimization](notebooks/numerical-optimization.ipynb) | Gradient descent, Runge–Kutta-inspired updates, Nesterov momentum, Beale function, gradient noise, logistic regression |
| [Statistical classifiers from scratch](notebooks/statistical-classifiers.ipynb) | Logistic regression, polynomial features, softmax regression, multinomial Naive Bayes |
| [Image filtering and identification](notebooks/image-filtering-and-identification.ipynb) | Gaussian and box filters, image pyramids, histogram-based retrieval, distance metrics, K-means quantization |

## Numerical optimization

The final project compares gradient-based optimization strategies on the Beale function and applies the same framework to Titanic survival prediction. The notebook records trajectories, objective values and exploratory convergence and noise experiments.

**Limitations:** the RK4-labelled routine evaluates all intermediate gradients at the original point, not at the appropriate intermediate states. The RK2-inspired update uses a locally adjusted step size rather than a validated second-order integrator. The convergence table is conditional on vanilla gradient descent passing a coordinate tolerance; five runs were retained from 100 attempts in the saved output, whereas the source cell now specifies 50,000 simulations. Fitted log-loss slope ratios are not proof of asymptotic convergence rates or measured speedups. The algorithms use different numbers of gradient evaluations and step-size policies. Python's random.seed does not seed the NumPy gradient noise. Titanic preprocessing scales train and test independently and drops rows with missing values; the printed Kaggle score is a historical, unverified claim. No new experiments were run.

## Statistical classifiers

The notebook derives and implements several classification models. The historical multinomial Naive Bayes test accuracy (0.717) matches the scikit-learn reference in the saved output. The softmax section is educational rather than validated: the function called CELoss averages the target-class probability instead of negative log probability, the parameter update subtracts a log-likelihood-style gradient, and the accuracy helper selects the minimum score rather than the maximum. Its reported accuracies should not be interpreted as validated softmax performance.

## Image filtering and identification

The notebook explores spatial filtering, color and derivative histograms, image retrieval and K-means quantization. Saved figures and recognition results are retained. The required original course image assets and model/query lists are not present in the source repository and are not distributed here.

## Reproduction and credits

The original notebooks use Python, NumPy, SciPy, pandas, Matplotlib, scikit-learn, seaborn, Pillow and tqdm. A historical environment has not been reconstructed. To run the Titanic portion, obtain the appropriate train.csv and test.csv from the original dataset provider (Kaggle Titanic competition), following its terms, and place them in the notebook's working directory. Image exercises require the original course assets.

Collaborators: Andrei Caraman, Simone Piperno, Leonardo Skerl and Gianmarco Ursini. Individual ownership of specific routines is not claimed. Source: [original FDS repository](https://github.com/SimonePip/FDS). Student registration numbers and email addresses were redacted from the homework copies, along with identifying notebook and execution-info metadata. Algorithmic code and saved results are unchanged. Duplicate notebooks, caches, presentations and raw third-party data have been omitted. Original assignment text and embedded figures remain subject to course and third-party permissions; no additional redistribution rights are granted by this portfolio.
