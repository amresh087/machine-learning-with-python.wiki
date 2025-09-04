## Gradient Descent and Cost Function

<img width="500" height="250" alt="Screenshot 2025-08-30 at 10 42 01 AM" src="https://github.com/user-attachments/assets/0867bd93-9fb1-4a90-a8c4-aa7e38f3a43a" />


<img width="500" height="250" alt="Screenshot 2025-08-30 at 10 42 44 AM" src="https://github.com/user-attachments/assets/e1e32514-3d30-4cf3-9e8c-192d3ab9f05c" />


Here by using x, y we need to drive a function so that we can predication that result


<img width="500" height="250" alt="Screenshot 2025-08-30 at 10 48 37 AM" src="https://github.com/user-attachments/assets/a117d422-db29-44e9-88ab-0075ca0df3a6" />

We saw in liner equation


<img width="500" height="250" alt="Screenshot 2025-08-30 at 10 51 31 AM" src="https://github.com/user-attachments/assets/f154c288-3b19-45ef-9ad3-b8de9d8f7131" />

mean how can draw equation our goal is get equation

<img width="500" height="250" alt="Screenshot 2025-08-30 at 10 54 33 AM" src="https://github.com/user-attachments/assets/05f7f7e0-6254-4e15-bcdf-8927fa0b98e0" />

Equation is nothing but this is blue line. The best fit line but the problem here is you might have so many line

<img width="500" height="250" alt="Screenshot 2025-08-30 at 10 57 13 AM" src="https://github.com/user-attachments/assets/4f1d60ff-98ee-4531-b4e2-bda7d1577325" />

So now how can know which line is best fit. The one way is calculate error poaint from the actual point then square and add it. Here we are square mean may be value negative

<img width="500" height="250" alt="Screenshot 2025-08-30 at 11 04 08 AM" src="https://github.com/user-attachments/assets/54eb97ef-2755-4faa-b93e-467e7d6fdce7" />

Here n=5 and mean SQUARE error. 


<img width="500" height="250" alt="Screenshot 2025-08-30 at 11 08 50 AM" src="https://github.com/user-attachments/assets/3e6e068f-892e-4216-ab32-fc3957464644" />

The mean SQUARE error is also known as cost function

<img width="500" height="250" alt="Screenshot 2025-08-30 at 11 10 29 AM" src="https://github.com/user-attachments/assets/f845a391-e67c-488d-badf-99d8b3827970" />

So we can saw that so many diff line we can draw. So we are not going to try to every permutation and combination m and b becuase that is insuffuciant

So, Is any suffuciant approch for less iteration we can reach our answer. The Gradient Descent is a algorith which is help us to find the best fit line in very less number of iteration.

<img width="700" height="150" alt="Screenshot 2025-08-30 at 11 19 49 AM" src="https://github.com/user-attachments/assets/345d5ebd-7504-4dd9-a3c3-e9bd675cf29f" />

## So now we going to lookup how Gradient‐Descent algo is work now

Now, here we have ploted m,b again the mean square error(mse) or cost function



<img width="500" height="250" alt="Screenshot 2025-08-30 at 11 23 24 AM" src="https://github.com/user-attachments/assets/da2168a6-e378-496f-8c32-a825160427a8" />


Now our starting point, we need to find where m(slope) is zero and b(intercept) is zero

<img width="500" height="250" alt="Screenshot 2025-09-02 at 10 41 57 PM" src="https://github.com/user-attachments/assets/8ba8290c-716f-422e-96a2-7e21f626ecd4" />

In above daigram, I draw red star line where m and b are zero. Now we will reduce m and b value then error is minimum. When reached minimal point then error will be min

Every value of m and b. you will find out some cost in plated diagram

<img width="500" height="250" alt="Screenshot 2025-09-02 at 10 50 36 PM" src="https://github.com/user-attachments/assets/df721414-93fe-48dc-9f2b-e2d52c8189ea" />

Let us draw line in plat then m1b1, m2b2,m3b3.....

Visualy it is very easy draw. But mathmetically while giving this task to computer we need to follow some approch


<img width="500" height="250" alt="Screenshot 2025-09-02 at 10 55 58 PM" src="https://github.com/user-attachments/assets/e1c6ada0-2ccb-45ab-a3b2-05fa3547d615" />

Now in above we will take mini step until reach minumal point. So, how can take this step.

 **One approch let us take fixed size step**.

<img width="500" height="250" alt="Screenshot 2025-09-03 at 9 49 50 AM" src="https://github.com/user-attachments/assets/90e19da1-53b6-4bea-b294-7b444b211d41" />

But here problem, we can missed global minimal point. So this approch not going work


**Second approch we need calcuale slope and tangent on every point**.


<img width="500" height="250" alt="Screenshot 2025-09-03 at 10 02 59 AM" src="https://github.com/user-attachments/assets/e2770b2f-d2a4-4488-93c1-06d9857915ec" />

So here we can see step is slowly slowly less. Here each point of step we are following curvature. So, how can do like this


<img width="500" height="250" alt="Screenshot 2025-09-03 at 10 10 54 AM" src="https://github.com/user-attachments/assets/0bd189e9-27bc-4d71-89e7-7d28507eca6a" />

Here you can see every point slope and tangent. Once I know slope then we can know in which direction we need to go

Now we need to use calculus becuase allow to get correct slope

Slope is nothing but derivative of b with respect to cost function

Let us look what is derivative 

<img width="700" height="350" alt="Screenshot 2025-09-03 at 10 20 40 AM" src="https://github.com/user-attachments/assets/84e63fcd-1d72-4a08-84af-6301e56cb2c7" />


<img width="700" height="350" alt="Screenshot 2025-09-03 at 10 25 26 AM" src="https://github.com/user-attachments/assets/4d9788ca-769c-4f50-931f-f01fdfc8bab1" />

<img width="700" height="350" alt="Screenshot 2025-09-03 at 10 30 06 AM" src="https://github.com/user-attachments/assets/bcee61f7-c33a-4450-b2c6-9cb565f22f3a" />



<img width="700" height="350" alt="Screenshot 2025-09-03 at 10 35 12 AM" src="https://github.com/user-attachments/assets/e329cb7e-0038-41cb-8042-931e936e9909" />

## Derivative

<img width="700" height="350" alt="Screenshot 2025-09-03 at 10 38 07 AM" src="https://github.com/user-attachments/assets/69ee38eb-4817-4e13-9a75-6cf67f68b4bd" />

## Partial Derivative

<img width="700" height="350" alt="Screenshot 2025-09-03 at 10 44 34 AM" src="https://github.com/user-attachments/assets/711958d2-d555-4857-867b-6b2235dd9355" />

<img width="700" height="243" alt="Screenshot 2025-09-03 at 10 47 23 AM" src="https://github.com/user-attachments/assets/9f9fe6ae-3599-4ddb-8bb7-1b05c138954b" />


<img width="760" height="323" alt="Screenshot 2025-09-03 at 10 48 27 AM" src="https://github.com/user-attachments/assets/e00ed7b2-5c26-4355-8908-1995bb43e511" />

<img width="760" height="350" alt="Screenshot 2025-09-03 at 10 50 48 AM" src="https://github.com/user-attachments/assets/d5766236-86dc-4316-b355-5db437077ad4" />

<img width="760" height="350" alt="Screenshot 2025-09-03 at 10 51 55 AM" src="https://github.com/user-attachments/assets/61f5366f-88fe-47c6-98c2-f1d7ad31fb8c" />

## Now we are going in our problem

<img width="500" height="250" alt="Screenshot 2025-09-03 at 10 56 07 AM" src="https://github.com/user-attachments/assets/9028062f-529c-46db-8b44-d40ea53c3a61" />

Here we can find out partial derivative of b and other we can find out partial derivative of m

we know our mean function() or cost function 

<img width="700" height="350" alt="Screenshot 2025-08-30 at 11 08 50 AM" src="https://github.com/user-attachments/assets/3e6e068f-892e-4216-ab32-fc3957464644" />


<img width="700" height="350" alt="Screenshot 2025-09-03 at 10 47 17 PM" src="https://github.com/user-attachments/assets/59117e6b-1359-4c22-b84d-e8824e30cb6a" />

<img width="700" height="350" alt="Screenshot 2025-09-03 at 10 54 13 PM" src="https://github.com/user-attachments/assets/0e9c1c6d-71a9-45bf-a666-ce9061e13776" />


Here you have intial value of m and we are subtract learning rate. Here learnnig rate is nothing but steps * slope 

<img width="700" height="350" alt="Screenshot 2025-09-03 at 11 03 41 PM" src="https://github.com/user-attachments/assets/b58a358b-bb7d-4830-a922-ee57a84ce506" />


## Now let write python code


      import numpy as np
      def gradient_descent(x,y):
     
          m_curr = b_curr = 0
          iterations = 10000
          n=len(x)
          learning_rate = 0.001

          for i in range(iterations):
              y_predicted = m_curr * x + b_curr
              # use cost formula
              cost = (1/n) * sum([val**2 for val in (y-y_predicted)])
              # use m derivative formula
              md = -(2/n)*sum(x*(y-y_predicted))
              # use b derivative formula
              bd = -(2/n)*sum(y-y_predicted)
              m_curr = m_curr - learning_rate * md
              b_curr = b_curr - learning_rate * bd
              print ("m {}, b {}, cost {} iteration {}".format(m_curr,b_curr,cost, i))
        

      x = np.array([1,2,3,4,5])
      y = np.array([5,7,9,11,13])

      gradient_descent(x,y)






