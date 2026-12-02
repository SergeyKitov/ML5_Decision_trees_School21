# ML5 — Decision Trees and Ensembles

Build classification and regression trees from scratch, assemble a random forest and a binary GBDT, and benchmark them on chronological splits. Compare with scikit-learn, LightGBM, XGBoost, and CatBoost.

## Experiment results

The saved experiment reported validation Gini of **0.4506** for the custom tree, **0.4613** for the custom forest, and **0.4339** for the custom GBDT. CatBoost led on validation (**0.4786**) and scored **0.4946** on test.

## Run locally

Data: [Don’t Get Kicked](https://www.kaggle.com/competitions/DontGetKicked/data). Place the labeled `training.csv` in `datasets/`. The notebook creates chronological train, validation, and test splits from that file.

From the repository root, create a Python environment, install dependencies, and open the notebook:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open [`src/decision-trees.ipynb`](src/decision-trees.ipynb) and run the cells in order. Raw data and cell outputs are omitted from this public snapshot. The reported metrics are from the saved local experiment.

Educational project from my School 21 data science track.
