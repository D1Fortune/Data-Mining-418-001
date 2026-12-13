Boxing Stoppage Prediction

Final project for data mining. Can we predict if a boxing match ends early (KO, TKO or RTD) using only information known before the fight?

Authors: Bertin Simeon and Dawens Fortune

What this project does
Cleans a dataset of 387,427 professional boxing bouts (duplicates, impossible values, missing data).
Builds swap-invariant features, so the order of Fighter A and Fighter B can't affect the model.
Compares classification models, finds which factors matter, and groups bouts with K-Means.
Runs a sensitivity analysis to check that the A/B order doesn't change the results.
Main findings
Models reach about 64% accuracy, compared to a 53.2% majority baseline.
The biggest factors are the KO percentage of the bout's best puncher, the gap in win percentage, and combined experience.
Using swap-invariant features keeps accuracy the same no matter how A and B are ordered. Raw A/B columns flip about 32% of predictions when A and B are swapped.

Data:
The notebook reads boxing_matches.csv from the same folder. Each row is one bout with 12 columns for Fighter A, 12 for Fighter B, plus the result and decision. The data has no fighter names or dates.
Put the original boxing_matches.csv next to the notebook before running it. The prepared datasets are built inside the notebook, so no other data files are needed.

How to run:
Install Python 3.10 or newer.
Install the packages:
pip install -r requirements.txt
Start Jupyter and open the notebook:
jupyter notebook FinalProject.ipynb
Run all cells from top to bottom.


Notebook sections:
Data audit and EDA: shape, missing values, summary stats, histograms, correlation heatmap.
Cleaning and features: removes duplicates, unclear endings (NWS, TD, DQ) and impossible records, then builds the swap-invariant features.
Classification: majority baseline, logistic regression, decision tree, random forest, gradient boosting and KNN (Figure 2).
Stoppage patterns: stoppage rate by KO %, age and experience (Figure 3).
Clustering: K-Means with elbow and silhouette, and stoppage rate by cluster (Figure 4).
Sensitivity analysis: three ways of handling the A/B order (Figure 5).
Notes and limits
Fighter A wins 83% of bouts in this data, which is why the A/B order needed its own check.
Reach, height, stance and age are missing for many rows, so models using them are trained on far fewer bouts.
With no dates, we could not split the data by time.
The target stoppage is 1 for KO, TKO or RTD and 0 for everything else, including draws.
