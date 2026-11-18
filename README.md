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

Kaggle accepted `submission.csv` and reported a public leaderboard accuracy of **0.78229 (78.229%)**. [Kaggle My Submissions](https://www.kaggle.com/competitions/titanic/submissions)

## Submit

Upload `Titanic_Survival.ipynb` to Canvas. The notebook includes the written findings, Kaggle score, and GitHub link. [Canvas Project 1](https://wvm.instructure.com/courses/69934/assignments/1673548)

Your instructor will need access to open the private repository. [GitHub repository](https://github.com/xBanD3l/cist-007-titanic)

## Rerun locally

1. Download `train.csv` and `test.csv` and place them in a `data` folder beside the notebook. [Kaggle data](https://www.kaggle.com/competitions/titanic/data)
2. From this folder, install the dependencies with `python -m pip install -r requirements.txt`.
3. Run `python -m jupyterlab`, open `Titanic_Survival.ipynb`, and run all cells to regenerate the predictions.
