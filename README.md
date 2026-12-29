# GNCIPL PIIP Internship: Weekly Projects

- **Programme:** PIIP internship, Global Next Consulting India Private Limited (GNCIPL)
- **Author:** Nisha Kumari, B.Tech ECE, NIT Sikkim
- **What this repository is:** the weekend projects submitted week by week. Each week has its own folder with the notebook, the written report, the presentation and its own README.

| Week | Project | The question it answers | Headline result |
| --- | --- | --- | --- |
| [Week 1](week1) | 17, Medical Science: Disease Diagnosis Accuracy | How is the accuracy of a diagnostic test measured, and what do its mistakes look like? | 96.5% accuracy and AUC 0.996 on 114 held-out cases, with one false alarm and three missed cancers |
| [Week 2](week2) | Stock Market Crash 2008: Insights from Sector Data | How deep was the 2008 crash, and did every sector fall the same way? | The S&P 500 fell 56.8%, financials fell 81.6% against 28.5% for staples, and average sector correlation rose from 0.67 to 0.80 |

## Repository layout

```
.
├── README.md
├── week1/
│   ├── README.md
│   ├── disease_diagnosis_accuracy.ipynb
│   ├── Week1_Report_Disease_Diagnosis_Accuracy.pdf
│   ├── Disease_Diagnosis_Accuracy_Week1_Nisha_Kumari.pptx
│   ├── Disease_Diagnosis_Accuracy_Week1_Nisha_Kumari.pdf
│   └── figures/
│       ├── confusion_matrices.png
│       └── roc_curves.png
└── week2/
    ├── README.md
    ├── stock_market_crash_2008.ipynb
    ├── Week2_Report_Stock_Market_Crash_2008.pdf
    ├── Week2_Stock_Market_Crash_2008.pptx
    ├── Week2_Stock_Market_Crash_2008.pdf
    └── figures/
        ├── sp500.png
        ├── drawdown.png
        ├── sectors_indexed.png
        ├── sectors_bars.png
        ├── volatility.png
        └── correlation.png
```

## Week 1: Disease Diagnosis Accuracy

**Dataset:** Breast Cancer Wisconsin (Diagnostic), UCI Machine Learning Repository, which ships inside scikit-learn.

The brief asks for a worked example of how the accuracy of a diagnostic test is measured: a confusion matrix, ROC curves and false positive rates. Two simple classifiers are trained and compared, and their mistakes are examined rather than only their hit rate.

This is a demonstration, not a diagnosis tool. Nothing here is validated for clinical use and nothing in it is a medical claim. The data is a public teaching dataset, not patient data from a screening programme.

**Approach**

- **Malignant is the positive class.** scikit-learn stores this dataset with 0 = malignant and 1 = benign, so the label is flipped to make 1 mean "the condition is present". Without that step, the false positive rate would be measured on the wrong group and every number after it would be misread.
- **80/20 stratified split.** 455 samples for training, 114 held back for testing, with the same malignant and benign mix in both halves. A fixed random seed makes the split reproducible.
- **Features standardised** to mean 0 and standard deviation 1, with the scaler fitted on the training data only and then applied to both sets, so no information from the test set leaks into training.
- **Two classifiers trained and compared:** logistic regression and a decision tree at default settings, both on the same scaled data.

**Why accuracy alone is not enough.** The test set holds 114 cases: 72 benign and 42 malignant. A model that always answers "benign" would be right on all 72 benign cases and score about 63%, while catching no cancers at all. Accuracy on its own would call that a pass. So the numbers that matter are the confusion matrix and the two error rates:

- **False positive rate**: of the truly benign cases, the share wrongly flagged. A false alarm sends a healthy person for tests they did not need.
- **False negative rate**: of the truly malignant cases, the share missed. A missed cancer is the error with the worse consequence.

Sensitivity (the share of cancers caught) and specificity (the share of healthy cases correctly cleared) are the same two facts seen from the other side.

**Results**, test set, 114 cases, malignant as the positive class:

| Metric | Logistic regression | Decision tree |
| --- | --- | --- |
| Accuracy | 96.5% | 93.0% |
| False positive rate | 1.4% (1 of 72) | 5.6% (4 of 72) |
| False negative rate | 7.1% (3 of 42) | 9.5% (4 of 42) |
| Sensitivity | 92.9% | 90.5% |
| Specificity | 98.6% | 94.4% |
| AUC | 0.996 | 0.925 |

Logistic regression got 110 of the 114 cases right: one false alarm and three missed cancers. The decision tree got 106 right: four false alarms and four missed cancers. The tree scored 100% on its training data, so part of the gap to its test score is memorisation.

![Confusion matrices for logistic regression and the decision tree on the 114 test cases](week1/figures/confusion_matrices.png)

Rows are the true label, columns the prediction. The bottom row is the cancers, and the left-hand cell of that row is the one that hurts.

![ROC curves for both models on the test set](week1/figures/roc_curves.png)

Both models above were scored at one fixed threshold, 0.5. The ROC curve asks the same question at every threshold. AUC compresses the whole curve into one number: the probability that a randomly picked malignant case scores higher than a randomly picked benign one. 0.5 is a coin flip, 1.0 is perfect.

**What these numbers do not tell you**

- The test set is only 114 samples, so one or two cases moving shifts the rates by a percentage point or two, and a different random seed would give slightly different figures.
- There was no hyperparameter tuning, no cross-validation and no feature selection. Both models are at their defaults.
- This is one dataset from one source, with clean measurements. Real screening data is messier, the share of malignant cases is far lower, and the images come from different scanners and different people.
- These rates describe how two models behave on this data. They say nothing about whether a test like this would help real patients.

**Files:** [week1/README.md](week1/README.md) has the full write-up. `week1/disease_diagnosis_accuracy.ipynb` is the notebook, saved with its outputs. `week1/Week1_Report_Disease_Diagnosis_Accuracy.pdf` is the three-page report. `week1/Disease_Diagnosis_Accuracy_Week1_Nisha_Kumari.pptx` is the eight-slide deck, and the `.pdf` beside it is the same deck as a PDF. `week1/figures/` holds the two charts.

## Week 2: Stock Market Crash 2008, Insights from Sector Data

**Data:** daily prices for the S&P 500 and the nine SPDR sector ETFs, 1 January 2007 to 31 December 2010, from Yahoo Finance through `yfinance`, dividend-adjusted, with Stooq CSV downloads as a fallback. 1,008 trading days after cleaning.

This one is exploratory data analysis and no model is trained. It asks four questions of the same four years of prices: how deep was the fall and when did it happen, did every sector fall by the same amount, how did day-to-day volatility behave, and did the sectors start moving together.

**Approach**

- **Peak and trough** are the highest close in the window and the lowest close after that peak, so the fall is measured on closes rather than on an intraday number.
- **Drawdown** is each day's distance below the highest close reached so far, which is how risk is usually reported.
- **Sectors are rebased to 100 on the peak date**, so the nine lines start together and what is left is return rather than price level.
- **Volatility** is the standard deviation of daily returns over a rolling 30 trading days, annualised by multiplying by the square root of 252.
- **Correlation** is measured on daily returns in three windows: a calm one from January to June 2007, before the credit problems were public; the crisis from 15 September 2008 to the 9 March 2009 low; and 2010, to check whether the change lasted.
- **One set of figures.** Every chart is saved into `figures/` and that saved PNG is the only version, so the notebook, the report and the slides all show the same image.

**Results**

The S&P 500 peaked at 1,565.15 on 9 October 2007 and bottomed at 676.53 on 9 March 2009: a fall of **56.8%**, over 517 calendar days and 355 trading days. At the end of 2010 it was still 19.7% below that peak.

| Sector | Peak to trough | Peak to December 2010 | January 2007 to December 2010 |
| --- | --- | --- | --- |
| Financials | -81.6% | -51.5% | -52.3% |
| Industrials | -62.3% | -10.2% | +7.8% |
| Materials | -56.7% | -3.3% | +22.8% |
| Consumer discretionary | -56.6% | +4.2% | +3.3% |
| Technology | -51.4% | -4.5% | +13.5% |
| Energy | -47.9% | -5.1% | +28.4% |
| Utilities | -42.5% | -13.6% | -1.2% |
| Health care | -38.3% | -7.6% | +1.4% |
| Consumer staples | -28.5% | +14.3% | +23.7% |

Financials fell 81.6% and consumer staples 28.5%, a gap of 53 percentage points. Seven of the nine sectors were still below their peak at the end of 2010.

Volatility averaged **15.6%** in 2007, peaked at **81.2%** on 21 November 2008, about five times the calm level, and averaged 26.9% across 2009.

Average correlation between the nine sectors went from **0.67** in the calm window to **0.80** in the crisis window, and stayed at 0.81 through 2010. The sectors stopped diversifying each other exactly when that mattered most. The largest one-day fall in the index was 9.03% on 15 October 2008; the largest one-day rise was 11.58% on 13 October 2008.

![The S&P 500 across the four years, with the peak and the trough marked](week2/figures/sp500.png)

![The same fall read as distance below the peak](week2/figures/drawdown.png)

![The nine sectors rebased to 100 at the peak](week2/figures/sectors_indexed.png)

![Sector falls from the peak to 9 March 2009](week2/figures/sectors_bars.png)

![Rolling 30-day annualised volatility](week2/figures/volatility.png)

![Sector correlation in the calm window and in the crisis window](week2/figures/correlation.png)

**What these numbers do not tell you**

- **Prices are not the economy.** A share price is what buyers and sellers agreed on that day. It is not output, employment or lending, so a chart of prices cannot tell you how much damage the recession did.
- **The sector ETFs are proxies.** XLF is not "the financial industry"; it is a fund holding a particular list of large companies. Those lists changed over the period, so part of any difference between sectors is a difference in which companies sat in the fund.
- **Correlation is not causation.** When nine sectors all fall together, the arithmetic says they moved together. It does not say which one caused it. The usual reading is that a funding shock hit everything at once, but that is an interpretation, not a result.
- **The window is a choice.** 2007 to 2010 was picked because it contains the crash. Change the start date and the peak, the trough and every percentage here change with it. The calm window is six months long; a different six months would give a slightly different baseline.

**Files:** [week2/README.md](week2/README.md) has the full write-up. `week2/stock_market_crash_2008.ipynb` is the notebook, saved with its outputs. `week2/Week2_Report_Stock_Market_Crash_2008.pdf` is the three-page report. `week2/Week2_Stock_Market_Crash_2008.pptx` is the nine-slide deck, and the `.pdf` beside it is the same deck as a PDF. `week2/figures/` holds the six charts.

## How to run the notebooks

Week 1:

```
pip install numpy pandas matplotlib scikit-learn
```

Open `week1/disease_diagnosis_accuracy.ipynb` and run it top to bottom. It writes the two figures into `week1/figures/` and takes about a second.

Week 2:

```
pip install numpy pandas matplotlib seaborn yfinance
```

Open `week2/stock_market_crash_2008.ipynb` and run it top to bottom. The first cell downloads four years of prices, so it needs an internet connection; if the download fails the notebook falls back to Stooq and prints which source it used. It writes the six figures into `week2/figures/` and a set of CSV files plus `metrics.json` into `week2/outputs/`, which is where the report and the slides take their numbers from.
