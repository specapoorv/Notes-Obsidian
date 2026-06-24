# Preprocessing
since there was a lot of missing data
we had 5 paths 
1. minimal data remover (j_cv error = 84.71 using 5% dataset) 
2. aggressive data cleaning (84.47)
3.  knn imputation (83.86)
4. feature selection (84.47)
5. hybrid approach of all 4 paths (86.08)
# SMOTE
smote helped in balancing the dataset since given dataset was skewed towards rain 0 more, we used smote to create synthetic data for rain 1 for better model training
# Model
used Random Forest because of less computational power and time constraint so couldn't try adaboost or xgdboost etc
# Hyperparameter Tuning