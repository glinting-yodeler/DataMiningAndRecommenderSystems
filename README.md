# Data Mining and Recommender Systems

Coursework from **CS432: Tasks and Techniques of Data Mining** by Muhammad Ibrahim. The notebooks explore data, mine frequent patterns, compare sequence models, learn compact representations, and build movie recommendation systems.

| Area | Notebooks | Work covered |
| --- | --- | --- |
| Exploratory analysis | `exploratory-analysis-and-pattern-mining/27100119_PA1_1.ipynb` | Dataset profiling, visualization, outlier analysis, and feature engineering. |
| Pattern mining | `exploratory-analysis-and-pattern-mining/27100119_PA1_2.ipynb` | Brute force itemsets, Apriori, FP Growth, closed patterns, support thresholds, and timing comparisons. |
| Forecasting and representations | `time-series-and-autoencoders/27100119_PA2.ipynb` | Chronological splitting, LSTM and Transformer time series forecasting, RMSE comparisons, and autoencoder dimensionality reduction. |
| Collaborative filtering | `movie-recommender-systems/27100119_MuhammadIbrahim_01.ipynb` | User and item similarity, neural collaborative filtering, rating and ranking evaluation. |
| Content recommendations | `movie-recommender-systems/27100119_MuhammadIbrahim_02.ipynb` | Genre similarity, Word2Vec movie embeddings, hybrid scoring, and ranking evaluation. |

## Running the notebooks

Use Python 3 and Jupyter. Install the packages imported by the notebook you want to run; these include pandas, NumPy, scikit-learn, matplotlib, seaborn, PyTorch, mlxtend, and gensim across the collection. Data sources vary by assignment: the recommender notebooks retrieve MovieLens `latest-small`; the exploratory and pattern-mining notebooks expect local CSV/text inputs named in their code. Supply those inputs in the notebook working directory before running. Some data sources and package versions from the original course environment may require adjustment.

The submitted notebooks have been preserved with their analysis and code, with saved execution outputs removed to keep the repository reviewable. No trained weights or datasets are included. The clustering assignment is not included because the available standalone notebook contains unfinished template cells; it will be added once the completed submission is located.
