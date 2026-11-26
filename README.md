<p align="center">✦ &nbsp; HUZI9951 &nbsp; ✦</p>

# Customer churn, from extract to three models

Spark pipeline for a pet-club customer table. The same cleaned Parquet file, the same seed (`42`), and the same stratified 75/25 split feed three classifiers so the scores can be compared.

Apache-2.0.

## What is in this repo

| File | What it is |
| --- | --- |
| `01a_extract_and_quality.html` | Rendered extract and data-quality walkthrough |
| `01b_transform_and_load.html` | Rendered transform and load walkthrough |
| `ETL CODE 2.ipynb` | Second ETL notebook |
| `02b_random_forest.ipynb` | Random forest, plus a rendered HTML copy |
| `02c_gradient_boosted_trees.ipynb` | Gradient-boosted trees (step size 0.1, shallower trees than the forest) |
| `Logistic Regression Test.ipynb` | Logistic regression on the same feature contract |

`ETL CODE 1.ipynb` was an empty file. The extract step that belongs there is the HTML walkthrough above.

The modeling notebooks expect a local `PerfectPetClub.db` or `data/processed/customer_churn.parquet`. Those files are not in the repo. Column names come from `feature_contract.json`, written by the ETL step. Customer id is not used as a feature.

## Models

Each notebook builds a Spark ML pipeline:

- impute missing values
- index and one-hot encode strings
- assemble a feature vector
- fit the classifier
- score with a binary classification evaluator

Logistic regression also standardizes the features. The boosted trees are a sequence of small corrections. The forest is the bagged comparison.

## Run

Java 17 is required (`JAVA_HOME` set). From the project folder, with the database or Parquet file in place:

```bash
pip install pyspark pandas numpy matplotlib seaborn
```

Open the notebooks in Jupyter or the rendered HTML files in a browser if you only want to read the walkthrough.
