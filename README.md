# Olympic Athletes: Medal Prediction

**Machine Learning Project 3 | AI Use Cases | SRH University**  
**Team:** Suraj Maji and Gowtham Rajasekaran

## 1. Project overview

Can historical Olympic data help predict whether an athlete will win a medal in a specific event? This project treats the problem as supervised binary classification, where Gold, Silver and Bronze are grouped as **Medal (1)** and no medal is **No Medal (0)**. Each observation is an athlete-event entry, not a unique athlete or a national medal count. The intended use is to identify potential medal-winning entries before the Games, not to guarantee results.

## 2. Dataset and exploratory analysis

The course-provided `Project3_dataset.csv` contains 271,116 records and 15 columns, covering the Summer and Winter Olympics from 1896 to 2016. No external datasets were used.

| Cleaning step | Records remaining |
| --- | ---: |
| Original dataset | 271,116 |
| Remove 1,385 exact duplicates | 269,731 |
| Remove 2,263 Art Competitions entries | 267,468 |

Key observations:

- The cleaned data contains 39,616 medal entries (14.8%) and 227,852 no-medal entries (85.2%), making accuracy alone misleading.
- Age, height and weight have missing values; the original dataset contains 9,474, 60,171 and 62,875 missing values respectively.
- Medal rates differ across sports and countries. Team and individual competition formats provide different medal opportunities at the athlete-event level.
- Missing `Medal` values represent no medal rather than missing prediction labels. Physical outliers were inspected instead of automatically discarded.

## 3. Feature engineering and preprocessing

The model uses 14 input features:

| Group | Features |
| --- | --- |
| Original numerical | Age, Height, Weight |
| Original categorical | Sex, NOC, Season, Sport |
| Historical | `prior_games`, `prior_medals`, `prior_country_rate`, `prior_sport_rate`, `prior_country_sport_rate` |
| Contextual | `home_advantage`, `event_format` |

Historical features use earlier calendar years only. Validation and test histories are restricted to their respective training cutoffs. The host-country indicator uses a manually defined city-to-NOC mapping, and event format is inferred from rule-based classification of sports and events.

Numerical missing values are imputed using training medians, with missingness indicators. Categorical values are one-hot encoded; numerical inputs are standardized for Logistic Regression. Preprocessing is fitted on each training partition only. Random undersampling balances classifier training records; validation and test records retain their natural class distribution.

## 4. Model selection and evaluation

Three classification algorithms were compared: Logistic Regression, Decision Tree and Random Forest. A majority-class baseline always predicts No Medal. Five expanding chronological validation folds were used rather than random splitting, to better reflect predictions for future Olympic editions.

| Fold | Training years | Validation years |
| --- | --- | --- |
| 1 | 1896–1984 | 1988–1992 |
| 2 | 1896–1992 | 1994–1998 |
| 3 | 1896–1998 | 2000–2004 |
| 4 | 1896–2004 | 2006–2008 |
| 5 | 1896–2008 | 2010–2012 |

Five model configurations were evaluated across all folds. F1 was the primary selection metric because it balances precision and recall in an imbalanced classification problem.

| Best configuration per algorithm | Mean F1 | Mean ROC-AUC |
| --- | ---: | ---: |
| Logistic Regression | **0.4216** | 0.7889 |
| Random Forest (depth 12) | 0.4147 | **0.7895** |
| Decision Tree (depth 6) | 0.4108 | 0.7788 |

Logistic Regression was selected based on mean validation F1, not final test results. It was refitted using the 1896–2012 development partition (248,889 records before undersampling). The reserved 2014 Winter and 2016 Summer editions contain 18,579 test records. Historical features for both test editions use results through 2012 only.

### Final results

| Metric | Final test baseline | Mean validation | Final Logistic Regression |
| --- | ---: | ---: | ---: |
| Accuracy | 85.9% | 75.3% | 74.6% |
| Precision | 0.0% | 30.9% | 31.6% |
| Recall | 0.0% | 66.3% | 69.1% |
| F1 | 0.000 | 0.422 | 0.434 |
| ROC-AUC | 0.500 | 0.789 | 0.802 |

*Final scores are rounded to the precision displayed in the notebook's comparison chart. Baseline precision is reported as zero because it predicts no positive entries.*

The majority baseline achieves higher accuracy but identifies no medal winners. The selected model identifies approximately 69% of actual medal-winning entries, although only about 32% of predicted medal entries are correct. Its final F1 is close to the mean validation F1, which is encouraging but does not establish generalization to every future edition.

## 5. Important predictors

Permutation importance was measured using 5,000 records from the final validation fold and three shuffles per feature. The three highest-ranked predictors were:

1. `event_format` (Team or Individual)
2. `prior_country_sport_rate` (historical country-sport medal rate)
3. `Sport`

The two highest-ranked predictors are engineered features. This indicates model reliance on those features, not a causal relationship or proof of improvement over a model without them.

## 6. Limitations and conclusion

- Data ends in 2016; current fitness, injuries and recent performance are not available.
- Undersampling changes the training class distribution, so model scores should not be interpreted as calibrated real-world medal probabilities.
- Team-event entries may be correlated, and the rule-based event classification and historical host mapping may contain inaccuracies.
- The 2014 and 2016 records were excluded from fitting and cross-validation selection, but their aggregate patterns were explored during EDA. The holdout is therefore not completely untouched by exploratory decisions.
- Feature importance is sample-specific; correlated features can share importance. Other algorithms and tuning strategies may perform differently.

Logistic Regression achieved the highest mean F1 among the tested configurations. It offers a useful starting point for identifying potential medal-winning entries, but the substantial false-positive rate limits its reliability as a standalone prediction system.

## 7. Repository and reproduction

```text
olympic-medal-prediction/
├── Olympic_Medal_Prediction.ipynb  # Full workflow
├── README.md                      # Project report and instructions
├── requirements.txt               # Python dependencies
└── .gitignore                     # Excludes local data and caches
```

The notebook contains data exploration, cleaning, feature engineering, chronological cross-validation, final evaluation and interpretation. Interactive tables and plotting are included in the notebook; no separate model scripts are required for the documented workflow.

1. Clone or download the repository.
2. Obtain the course-provided CSV and save it as `Project3_dataset.csv` in the same folder as the notebook. The dataset is excluded by default until redistribution permission is confirmed.
3. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   # macOS / Linux (use instead of the Windows command)
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   python -m jupyter lab
   ```

4. Open `Olympic_Medal_Prediction.ipynb`, select the Python environment, and run all cells from top to bottom. If the notebook prompts for a CSV upload, choose the supplied file. Inspect plots, tables and verification checks.

The workflow uses a fixed random seed (42). Runtime and minor numeric differences can depend on the machine and library versions. The dependency list is a starter environment rather than a verified exact lockfile; record the versions from the environment used for the final successful run if exact reproduction is required.

**Sources:** Course-provided Olympic athlete-event dataset, Project 3 assignment brief, and AI Use Cases lecture material.
