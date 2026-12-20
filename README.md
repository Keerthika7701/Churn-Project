# Churn  Prediction using Iranian Telecom Data
The objective of the project is to predict customers  who are likely to churn using machine learning
Data Scorce:[Iranian Churn](Iranian Churn [Dataset]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5JW3Z.)
## how to download the dataset
```
**install  the uci repo**
pip install ucimrepol
from ucimlrepo import fetch_ucirepo 
  
# fetch dataset 
iranian_churn = fetch_ucirepo(id=563) 
  
# data (as pandas dataframes) 
X = iranian_churn.data.features 
y = iranian_churn.data.targets 
  
# metadata 
print(iranian_churn.metadata) 
  
# variable information 
print(iranian_churn.variables) ![alt text](image.png)
```
