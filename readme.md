# Nepal Earthquake Building Damage Prediction

## Data set Link
https://drive.google.com/drive/folders/1z3RKx6EortuI_5RRgloNUjLvnUsBWFlf?usp=sharing

Predicts whether a building was severely damaged (Grade 4-5) in the 2015 Nepal earthquake
from building facts known before the earthquake.

## Data
2015 Nepal earthquake building survey (762,106 buildings). A random sample of 20,000 was used.

## Steps
1. Cleaned the data (age 999 treated as missing and filled with the median).
2. Removed columns recorded after the earthquake (data leakage) and ID columns.
3. Turned text columns into dummy variables and scaled the numeric columns.
4. Trained Logistic Regression, KNN, Decision Tree, Random Forest and SVM.
5. Compared accuracy on unseen test data and used a confusion matrix.

## Results
| Model | Test accuracy |
|---|---|
| Always guess "severe" | 60.4% |
| Logistic Regression | 75.1% |
| KNN | 74.7% |
| Decision Tree | 75.2% |
| Random Forest | 76.3% |
| SVM | 75.9% |

Random Forest finds 89% of severely damaged buildings.
Mud-mortar stone buildings are the most at risk (69% severe), concrete the safest (4%).

## Limitations
One earthquake, a 20,000 sample, and about 1 in 4 predictions are wrong.

## Tools
Python, pandas, scikit-learn, matplotlib, seaborn
