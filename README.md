# Data Science Mini Projects

Short, focused data science case studies in Python. Each project lives in its own folder with a notebook, the dataset and any images it uses.

## Projects

| Project | What it does | Techniques |
|---|---|---|
| [Predictive Modeling for Agriculture](Predictive-Modeling-for-Agriculture/) | Helps farmers pick the best crop by finding which single soil measure (nitrogen, phosphorus, potassium or pH) best predicts the crop type. | pandas, logistic regression, feature evaluation with scikit-learn |

## Run a notebook

```bash
uv venv
uv pip install pandas scikit-learn jupyter
uv run jupyter notebook
```

Then open the project's `notebook.ipynb`.
