# An Empirical Evaluation of Supervised Learning Algorithms Across Different Datasets

This project investigates the performance of different machine learning classification algorithms across multiple datasets from the UCI Machine Learning Repository. Following the empirical study by Caruana and Niculescu-Mizil (2006), I evaluated five classifiers on three datasets from the UCI repository using a 5-fold cross-validation for hyperparameter tuning. I compared their classification performance (F1 score and accuracy) across different training/testing partitions (20/80, 50/50, and 80/20) to examine how algorithm choice and training data size influence predictive performance.

Similar to the study, the ensemble algorithm (random forests) was the strongest classifier overall, with the highest mean F1 and accuracy scores across most problems. Our logistic regression, linear SVM, and decision tree all had very similar results to one another, making it difficult to definitively rank the second-best performer. However, KNN performed the worst out of the group, with notably lower F1 than the others. 

This served as a final project for COGS 118A.
