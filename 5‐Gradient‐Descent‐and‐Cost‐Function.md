## Gradient Descent and Cost Function

<img width="301" height="186" alt="Screenshot 2025-08-30 at 10 42 01 AM" src="https://github.com/user-attachments/assets/0867bd93-9fb1-4a90-a8c4-aa7e38f3a43a" />


<img width="301" height="186" alt="Screenshot 2025-08-30 at 10 42 44 AM" src="https://github.com/user-attachments/assets/e1e32514-3d30-4cf3-9e8c-192d3ab9f05c" />


Here by using x, y we need to drive a function so that we can predication that result


<img width="301" height="186" alt="Screenshot 2025-08-30 at 10 48 37 AM" src="https://github.com/user-attachments/assets/a117d422-db29-44e9-88ab-0075ca0df3a6" />

We saw in liner equation


<img width="301" height="186" alt="Screenshot 2025-08-30 at 10 51 31 AM" src="https://github.com/user-attachments/assets/f154c288-3b19-45ef-9ad3-b8de9d8f7131" />

mean how can draw equation our goal is get equation

<img width="301" height="186" alt="Screenshot 2025-08-30 at 10 54 33 AM" src="https://github.com/user-attachments/assets/05f7f7e0-6254-4e15-bcdf-8927fa0b98e0" />

Equation is nothing but this is blue line. The best fit line but the problem here is you might have so many line

<img width="301" height="186" alt="Screenshot 2025-08-30 at 10 57 13 AM" src="https://github.com/user-attachments/assets/4f1d60ff-98ee-4531-b4e2-bda7d1577325" />

So now how can know which line is best fit. The one way is calculate error poaint from the actual point then square and add it. Here we are square mean may be value negative

<img width="301" height="186" alt="Screenshot 2025-08-30 at 11 04 08 AM" src="https://github.com/user-attachments/assets/54eb97ef-2755-4faa-b93e-467e7d6fdce7" />

Here n=5 and mean SQUARE error. 


<img width="301" height="186" alt="Screenshot 2025-08-30 at 11 08 50 AM" src="https://github.com/user-attachments/assets/3e6e068f-892e-4216-ab32-fc3957464644" />

The mean SQUARE error is also known as cost function

<img width="301" height="186" alt="Screenshot 2025-08-30 at 11 10 29 AM" src="https://github.com/user-attachments/assets/f845a391-e67c-488d-badf-99d8b3827970" />

So we can saw that so many diff line we can draw. So we are not going to try to every permutation and combination m and b becuase that is insuffuciant

So, Is any suffuciant approch for less iteration we can reach our answer. The Gradient Descent is a algorith which is help us to find the best fit line in very less number of iteration.

<img width="301" height="186" alt="Screenshot 2025-08-30 at 11 19 49 AM" src="https://github.com/user-attachments/assets/345d5ebd-7504-4dd9-a3c3-e9bd675cf29f" />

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

Now in above we will take mini step until reach minumal point. So, how can take this step. **One approch let us take fixed size step**.

<img width="500" height="250" alt="Screenshot 2025-09-03 at 9 49 50 AM" src="https://github.com/user-attachments/assets/90e19da1-53b6-4bea-b294-7b444b211d41" />

But here problem, we can missed global minimal point. So this approch not going work





