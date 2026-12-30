# Bankruptcy Prediction (Python, Machine Learning)

Predicting whether Polish companies go bankrupt within 3 years from 64 financial ratios
(UCI Polish Companies Bankruptcy dataset, 3rd-year file). DS4400 Machine Learning midterm project.

**What I did:** exploratory analysis, preprocessing (duplicates, impossible values, median imputation,
IQR outlier capping, scaling, class weights), feature engineering, mutual-information feature selection,
Logistic Regression and Decision Tree models, grid-search tuning, and stratified 5-fold cross-validation.

**Key result:** the tuned Decision Tree performed best (CV F1 0.400, test F1 0.393). Its bankruptcy
warnings are right half the time, about 10x better than random. Cross-validation showed the unpruned
tree's higher test score was luck.

**Files:** `DS4400_Midterm_Ankita_Sachdeva.ipynb` (full notebook with outputs),
`DS4400_Bankruptcy_Slides.pptx` (presentation).

**Tools:** Python, pandas, NumPy, scikit-learn, matplotlib, seaborn
