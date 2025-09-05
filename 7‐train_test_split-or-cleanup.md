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
