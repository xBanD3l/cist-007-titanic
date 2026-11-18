# Project 1 · Predicting Titanic survival

CIST-007-70538 · Foundations - Machine/Deep Learning

| File | Purpose |
| --- | --- |
| `Titanic_Survival.ipynb` | Executed notebook with the data analysis, models, evaluation, and written findings |
| `submission.csv` | Predictions for all 418 passengers in the Kaggle competition test file |
| `requirements.txt` | Python dependencies for rerunning the notebook |

## Results

| Model | Mean five-fold cross-validation accuracy |
| --- | ---: |
| Random forest | 81.3% |
| Logistic regression | 79.8% |
| Majority baseline | 61.7% |

The random forest achieved 80.4% accuracy, 87.0% precision, 58.0% recall, and 0.696 F1 on the local holdout.

## Submit

1. Upload `submission.csv` to the Titanic competition. Record the resulting accuracy in the notebook’s **Kaggle leaderboard** section. [Kaggle competition](https://www.kaggle.com/competitions/titanic) · [My Submissions](https://www.kaggle.com/competitions/titanic/submissions)
2. Upload the completed `Titanic_Survival.ipynb` to the Canvas assignment. The written findings are included in the notebook. [Canvas Project 1](https://wvm.instructure.com/courses/69934/assignments/1673548)
3. Keep the GitHub copy in sync with the version submitted to Canvas. The notebook already links to the private repository. Your instructor will need access to open it. [GitHub repository](https://github.com/xBanD3l/cist-007-titanic)

## Rerun locally

1. Download `train.csv` and `test.csv` and place them in a `data` folder beside the notebook. [Kaggle data](https://www.kaggle.com/competitions/titanic/data)
2. From this folder, install the dependencies with `python -m pip install -r requirements.txt`.
3. Run `python -m jupyterlab`, open `Titanic_Survival.ipynb`, and run all cells to regenerate the predictions.
