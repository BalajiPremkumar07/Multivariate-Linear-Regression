# Implementation of Multivariate Linear Regression
## Aim
To write a python program to implement multivariate linear regression and predict the output.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1
1.Start and Import Libraries:Begin the program and import the required Python libraries: pandas for data handling and linear_model from sklearn for regression modeling.

### Step2
2.Load and Prepare the Dataset:Read the carsemission.csv file into a DataFrame. Assign Weight and Volume as the independent variables ($X$), and CO2 as the dependent target variable ($y$).

### Step3
3.Initialize and Train the Model:Create a LinearRegression object (regr) and fit it to the training data (X and y) to compute the optimal weights.

### Step4
4.Display Model Parameters:Print the learned regression coefficients (regr.coef_) for Weight and Volume along with the y-intercept (regr.intercept_).

### Step5
5.Predict and Output CO₂ Emission:Create a new input DataFrame with Weight = 3300 and Volume = 1300, pass it to regr.predict(), display the predicted CO₂ emission (114.76), and stop the program.

## Program:
```
import pandas as pd

url = "https://raw.githubusercontent.com/arunpradeep-sec/Linear-Algebra-Lab/main/carsemission.csv"

df = pd.read_csv(url)
df.to_csv("carsemission.csv", index=False)

print("Dataset loaded successfully.")

import pandas as pd
from sklearn import linear_model
df = pd.read_csv("carsemission.csv")
X = df[['Weight', 'Volume']]
y = df['CO2']
regr = linear_model.LinearRegression()
regr.fit(X, y)
print('Coefficients:', regr.coef_)
print('Intercept:', regr.intercept_)
input_data = pd.DataFrame({'Weight': [3300], 'Volume': [1300]})
predictedCO2 = regr.predict(input_data)
print('Predicted CO2 for the corresponding weight and volume:', predictedCO2)





```
## Output:

<img width="1188" height="500" alt="image" src="https://github.com/user-attachments/assets/a9385f7a-4a85-40e9-a8db-bae989c35b3d" />




## Result
Thus the multivariate linear regression is implemented and predicted the output using python program.
