This repository contains my attempt on the classic Kaggle competition - Titanic

Click the link and see it on my Kaggle page ! 

Link here :point_right: https://www.kaggle.com/code/l1sdev/titanic?scriptVersionId=285199612

# My Workflow
- Check what are the attributes
- Check for : Total no of instances, No. of missing values
- Look out for some general data trends, eg on average, the distribution
- Check the relationship between every/ multiple attributes to the target
- Think of possible relations (that might explain the existence of relationships) 
- Handle missing values (preparing data) 
- Feature encoding (preparing data)
- Feature scaling (preparing data) 
- Baseline Model building
- Apply the same data processing you did on training data to the test data 
- Pipeline producing 
- Plot learning curve to diagnosis possible overfitting / underfitting 
- Inspect L1 model coefficients to identify important features
- Inspect mispredictions and attempt to identify systematic errors 
- Compare correct & wrong predictions and identify which group is causing the misprediction, then conduct specific feature engineering to address the misprediction
- Train an ensemble to have a stronger model 

# Reflections
- Train test split might be taken too late and it might have caused data leakage, should have taken the split before any preprocessing
- The model with all the feature engineering and the models has the same score with a starting simple RandomForestClassifier, this could be because of the dataset is too small, and RandomForest is too powerful for this dataset 

