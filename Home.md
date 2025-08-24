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


[train_test_split-or-cleanup](https://github.com/amresh087/machine-learning-with-python/wiki/train_test_split-or-cleanup)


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






