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

<img width="972" height="148" alt="Screenshot 2025-08-30 at 11 19 49 AM" src="https://github.com/user-attachments/assets/345d5ebd-7504-4dd9-a3c3-e9bd675cf29f" />

## So now we going to lookup how Gradient‐Descent algo is work now

Now, here we have ploted m,b again the mean square error(mse) or cost function



<img width="607" height="393" alt="Screenshot 2025-08-30 at 11 23 24 AM" src="https://github.com/user-attachments/assets/da2168a6-e378-496f-8c32-a825160427a8" />


Now our starting point, we need to find where m(slope) is zero and b(intercept) is zero


<img width="604" height="399" alt="Screenshot 2025-08-30 at 11 29 33 AM" src="https://github.com/user-attachments/assets/8b9e9ce1-3cdf-49a7-9044-c3016875c2f6" />

In above daigram, I draw blue line where m and b are zero. If error is close to zero mean line is fit

Every value of m and b. you will find out some cost in plated diagram




