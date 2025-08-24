1. Install Anaconda

1. Lunch jupyter Notebook

1. Learn Basic Python

1. Learn numpy lib

1. Learn pandas lib

1. Lean Matplot lib

1. Learn SeaBorn

<img width="835" height="465"  alt="image" src="https://github.com/user-attachments/assets/7f10dbf4-e8b3-4da0-b6f2-fb1571aad674" />

<img width="835" height="465"  alt="image" src="https://github.com/user-attachments/assets/f71c1e03-2add-4dcf-ae20-f3fd6592a87b" />

<img width="835" height="465"  alt="image" src="https://github.com/user-attachments/assets/fb945680-4ed6-4a4a-aba8-376dee678033" />


<img width="835" height="465"  alt="image" src="https://github.com/user-attachments/assets/5b4a8c82-ce59-42a1-b48c-13b426fb76e0" />

<img width="835" height="465"  alt="image" src="https://github.com/user-attachments/assets/83efb85e-b2e0-45ef-9dce-03980d5fc9a0" />

# What is train_test_split

It’s a function in scikit-learn used to split your dataset into training and testing sets.

Training set → used to train your ML model.

Test set → used to evaluate your ML model (so you know how well it generalizes).

         from sklearn.model_selection import train_test_split

         X_train, X_test, y_train, y_test = train_test_split(
         X, y, test_size=0.2, random_state=42, shuffle=True
         )
        

### Parameters:

X → Features (input data, e.g., images, text, numbers).

y → Labels/targets (what we want to predict).

test_size → Fraction (or absolute number) of the dataset for testing.

0.2 → 20% test, 80% train

0.3 → 30% test, 70% train

train_size → Can also be set manually (e.g., train_size=0.7).

random_state → Fixes randomness for reproducibility.

shuffle → By default True, meaning data is shuffled before splitting.

     import numpy as np
     from sklearn.model_selection import train_test_split

     # Features (5 samples, 2 features each)
     X = np.arange(10).reshape((5, 2))  
     # Labels
     y = np.arange(5)  

     X_train, X_test, y_train, y_test = train_test_split(
         X, y, test_size=0.4, random_state=1
     )

     print("X:", X)
     print("y:", y)
     print("X_train:", X_train)
     print("y_train:", y_train)
     print("X_test:", X_test)
     print("y_test:", y_test)

# Real Time Example

We have a dataset containing prices of used BMW cars. We are going to analyze this dataset and build a prediction function that can predict a price by taking mileage and age of the car as input. We will use sklearn train_test_split method to split training and testing dataset

suppose you have data set like below

<img width="835" height="465"  alt="Screenshot 2025-08-24 at 8 59 55 AM" src="https://github.com/user-attachments/assets/0ec320ca-432e-4e46-bdfc-fd8e421b45b8" />

Now we have two approch 

1. we can train our model by using full data set
1. we can divide data into two section taining set and test set

first approch is not good. then we are going to use second approch. Hence second approch we are trained our model on training set data. After that we can test our model on test set data. Mean during the training periord we have not trained our model on test set data. Then we know our model is working fine or not.

<img width="835" height="465" alt="Screenshot 2025-08-24 at 9 14 52 AM" src="https://github.com/user-attachments/assets/7fa7a9a0-7d28-4506-929d-184bb482970f" />

Here Mileage and age(yrs) are independence variable and price is dependence variable

While we are using machine learning first clean up then proccess

         from sklearn.linear_model import LinearRegression
         clf = LinearRegression()
         clf.fit(X_train, y_train)
         clf.predict(X_test)






