# Predicting Expected Goals (xG) in Soccer

**Logistic regression, LDA and QDA compared on unseen matches**

Course project for MATH 2105 – Introduction to Statistical Learning (Louisiana State University, Fall 2026) · Pablo Mora Cano

![Non-penalty shots in the training set](images/shot_map_training.png)

## Research question

Which shot characteristics determine the probability that a soccer shot becomes a goal, and which classifier (logistic regression, LDA or QDA) predicts goals best in matches it has not seen?

**Expected goals (xG)** is the estimated probability that a shot becomes a goal. Analysts use it to judge the quality of scoring chances, teams and players. I wanted to see how close the models from class could get to a professional xG model.

## Data

- **Source:** [StatsBomb Open Data](https://github.com/hudl/open-data) (event data), pinned to commit `4b73468`.
- **League:** FA Women's Super League, 457 of the 461 matches in four seasons (99.1%).
- **Shots:** 11,711 non-penalty shots (penalties and shoot-outs removed).
- **Split by season:** 2018/19–2020/21 for training (8,205 shots, 898 goals); 2023/24 for testing (3,506 shots, 402 goals). No match appears in both sets.
- **Predictors:** distance to the centre of the goal and the angle between the two posts, plus header, under pressure and first-time shot in the extended model. See [`data_dictionary.csv`](data_dictionary.csv).

The StatsBomb data may be used for research but not redistributed, so this repository does not include it. The notebook downloads it.

![Shot geometry: distance and angle](images/shot_geometry.png)

## Methods

| Model | Description |
|---|---|
| Baseline | Every shot gets the training goal rate (10.9%) |
| Logistic regression (M1) | Distance + angle; implemented in NumPy with Newton's method, checked against statsmodels |
| LDA (M2) | Distance + angle; shared covariance, checked against scikit-learn |
| QDA (M3) | Distance + angle; separate covariance per class, checked against scikit-learn |
| Extended logistic (M4) | Adds header, under pressure and first-time shot |
| StatsBomb xG | Professional benchmark (never used as a predictor) |

The main metric is **test cross-entropy**, which rewards good probabilities and punishes confident mistakes. Accuracy alone is misleading here: always predicting "no goal" already gives 88.5%.

## Results (2023/24 test season)

| Model | Test cross-entropy (lower is better) | Expected goals (actual: 402) |
|---|---|---|
| Baseline | 0.3563 | 383.7 |
| Logistic (M1) | 0.3287 | 418.8 |
| LDA (M2) | 0.3335 | 411.9 |
| QDA (M3) | 0.3959 | 418.4 |
| **Extended logistic (M4)** | **0.3223** | **405.7** |
| StatsBomb xG | 0.2998 | 375.1 |

![Test cross-entropy by model](images/model_comparison_cross_entropy.png)

**Key findings**

- Closer shots and wider angles have higher conversion rates.
- With the same two predictors, logistic regression beat LDA and QDA. A more flexible model (QDA) did not predict better.
- The extended logistic model, using only five predictors, closed about **60% of the cross-entropy gap** between the baseline and StatsBomb's professional model.
- Headers convert more often in the raw data (13.2% vs 10.5%), but they are taken much closer to goal. After adjusting for distance and angle, their odds of scoring are about 60% lower. These are associations, not causal effects.

![Predicted probability of scoring by shot location](images/xg_maps.png)

## Limitations

- One league and one test season.
- No information on goalkeeper or defender positions.
- Shots from the same match may not be independent.
- LDA and QDA assume normally distributed classes, which does not fit the bounded shot geometry well.

## Repository contents

| File | Content |
|---|---|
| [`xg_analysis.ipynb`](xg_analysis.ipynb) | Full analysis with saved outputs: data download, cleaning, models, evaluation and 17 automated checks |
| [`report/xg_report.pdf`](report/xg_report.pdf) | Written report |
| [`slides/xg_presentation.pdf`](slides/xg_presentation.pdf) | Class presentation |
| [`data_dictionary.csv`](data_dictionary.csv) | Definition of every variable |
| [`requirements.txt`](requirements.txt) | Python packages |

## How to run

1. Open `xg_analysis.ipynb` in Google Colab or Jupyter.
2. Install the packages in `requirements.txt` (Colab already has them).
3. Run all cells. The notebook downloads the StatsBomb data from the pinned commit, so results are reproducible.

## Use of AI tools

I used ChatGPT and Claude for help with Python code and debugging, checking calculations, and improving my English writing (English is not my first language). I ran the full notebook myself in Google Colab, and all 17 automated checks passed.

## References

- StatsBomb Open Data, https://github.com/hudl/open-data, and Open Data Events Specification v4.0.0
- James, G., Witten, D., Hastie, T., Tibshirani, R. & Taylor, J. (2023). *An Introduction to Statistical Learning with Applications in Python*. Springer.

Data provided by StatsBomb.
