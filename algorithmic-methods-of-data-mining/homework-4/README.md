# Audio Similarity Search and Dimensionality Reduction

Academic group project for Algorithms for Data Mining, MSc in Data Science, Sapienza University of Rome.

## Selected scope

[Selected notebook](main.ipynb): historical audio feature extraction, binary representations, MinHash signatures, hash-bucket matching and PCA. Clustering, related validation and unrelated algorithm exercises are omitted. Saved outputs report 1,413 tracks, 2,579 binary features reduced to 215 and 200-entry signatures. Unsupported progress widgets were removed while textual output was retained.

The similarity threshold is implemented as an upper rather than lower limit; hashing does not distinguish bands, and MinHash mutates its input and does not handle empty representations. Results are exploratory and do not establish validated audio recognition accuracy. Original clips and feature CSVs are withheld; this excerpt is not standalone executable. Historical dependencies include NumPy, pandas, scikit-learn, librosa and Jupyter. No rerun was performed. Third-party materials remain subject to their original terms.

## Contributors

Aybüke Hamide Ak, Paolo Falcone, Gianmarco Montillo and Simone Piperno. This is collaborative coursework.
