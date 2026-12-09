# Information Retrieval and Anime Search

Collaborative MSc coursework by Paolo Falcone and Simone Piperno, Sapienza University of Rome. Individual contributions are not separately documented.

[Selected notebook](main.ipynb) contains the original data-loading, inverted-index, conjunctive-query, TF-IDF and custom ranking sections. Historical outputs report 19,067 indexed descriptions. Scraping, review clustering and unrelated algorithm exercises are omitted. Personal file paths were replaced by relative paths; required TSV files and URL list are not distributed. The original source is preserved in the private archive.

Dependencies include Python, pandas, NumPy, NLTK and tqdm. The excerpt is not a standalone executable search system. Query and document normalization differ, unseen terms are not robustly handled, cosine similarity is restricted to matched query dimensions, and positional URL mapping may be misaligned after missing records. The custom ranking has boundary-handling limitations. No validated retrieval benchmark or new execution is claimed. Third-party materials remain subject to their original terms.
