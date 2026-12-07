# Ensemble Learning for Manufacturing Quality

How much does an ensemble improve on one decision tree for predicting a three-level quality class?

## Results

| Model | Test accuracy |
|:--|:--|
| Decision Tree (baseline) | 87.5% |
| Random Forest | 96.9% |
| AdaBoost | 96.9% |
| XGBoost | **97.9%** |

## Approach

- 480 samples, 12 sensor features, stratified 80/20 split.
- Compared train and test accuracy and training time for each model.

## Outputs

**Test accuracy by model**

![Test accuracy by model](images/01-test-accuracy-by-model.png)

**Confusion matrices**

![Confusion matrices](images/02-confusion-matrices.png)

## What I learned and limits

- The ensembles reach about 100% on training data, so the train-test gap is worth watching as data grows.

## Run it

Data: `manufacturing_quality_week3.csv`

```bash
pip install -r requirements.txt
jupyter notebook
```

Notebooks: [`ensemble_quality_prediction.ipynb`](ensemble_quality_prediction.ipynb)

---

Built by [Shubham Kanauji](https://github.com/BuildwShub) during the Executive PG Programme in Data Science & AI. [Portfolio](https://shubham-kanauji-pm.vercel.app)
