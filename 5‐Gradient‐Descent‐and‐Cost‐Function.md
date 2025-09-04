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
          iterations = 10
          learning_rate = 0.001

          n=len(x)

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


### While you run this algo after that we can trun our algo result by using input parameter like iterations,learning_rate

OutPut

m 0.062, b 0.018000000000000002, cost 89.0 iteration 0

m 0.122528, b 0.035592000000000006, cost 84.881304 iteration 1

m 0.181618832, b 0.052785648000000004, cost 80.955185108544 iteration 2

m 0.239306503808, b 0.069590363712, cost 77.21263768455901 iteration 3

m 0.29562421854195203, b 0.086015343961728, cost 73.64507722605434 iteration 4

m 0.35060439367025875, b 0.10206956796255283, cost 70.2443206760065 iteration 5

m 0.40427867960173774, b 0.11776180246460617, cost 67.00256764921804 iteration 6

m 0.4566779778357119, b 0.13310060678206653, cost 63.912382537082294 iteration 7

m 0.5078324586826338, b 0.14809433770148814, cost 60.966677449199324 iteration 8

m 0.5577715785654069, b 0.16275115427398937, cost 58.15869595270883 iteration 9


### Now you can see cost reduce 89.0 to 58.15869595270883

### Now we can tune, take bigger step then learning_rate =0.001 to 0.01


m 0.62, b 0.18, cost 89.0 iteration 0

m 1.0928, b 0.3192, cost 52.25039999999999 iteration 1

m 1.453232, b 0.42724799999999996, cost 30.831949440000002 iteration 2

m 1.7278860800000002, b 0.5115091199999999, cost 18.347751350784 iteration 3

m 1.9370605952000002, b 0.5776057727999999, cost 11.070010749324897 iteration 4

m 2.096250917888, b 0.6298300216319999, cost 6.826353152519786 iteration 5

m 2.2172859146547204, b 0.6714583661260799, cost 4.350826141683065 iteration 6

m 2.309195511463117, b 0.7049920439242751, cost 2.9056952040975976 iteration 7

m 2.3788729763057748, b 0.7323404723580026, cost 2.0610450731046615 iteration 8

m 2.431580493177024, b 0.7549612843324961, cost 1.5663423003130599 iteration 9


### Now we can tune, take bigger step then learning_rate =0.01 to 0.1

m 6.2, b 1.8, cost 89.0 iteration 0

m -2.320000000000001, b -0.4800000000000002, cost 165.24 iteration 1

m 9.272000000000002, b 2.8080000000000007, cost 307.59840000000014 iteration 2

m -6.611200000000007, b -1.5168000000000017, cost 573.3613440000004 iteration 3

m 15.043520000000012, b 4.5532800000000035, cost 1069.4523110400019 iteration 4

m -14.584192000000016, b -3.5834880000000053, cost 1995.4416651264037 iteration 5

m 25.851123200000032, b 7.6837248000000065, cost 3723.822955597831 iteration 6

m -29.431582720000037, b -7.563694080000013, cost 6949.846718357686 iteration 7

m 46.056115712000064, b 13.407994368000011, cost 12971.181693567853 iteration 8

m -57.11213547520009, b -15.10727393280003, cost 24209.895819923568 iteration 9

 
Now here we can see cost is increasing mean it is crossing global minima and it is shoting another direction

### Now we can tune learning_rate =0.1 to 0.08

m 4.96, b 1.44, cost 89.0 iteration 0

m 0.4991999999999983, b 0.26879999999999993, cost 71.10560000000002 iteration 1

m 4.451584000000002, b 1.426176000000001, cost 56.8297702400001 iteration 2

m 0.892231679999997, b 0.5012275199999995, cost 45.43965675929613 iteration 3

m 4.041314713600002, b 1.432759910400001, cost 36.35088701894832 iteration 4

m 1.2008760606719973, b 0.7036872622079998, cost 29.097483330142282 iteration 5

m 3.7095643080294423, b 1.4546767911321612, cost 23.307872849944438 iteration 6

m 1.4424862661541864, b 0.881337636696883, cost 18.685758762535738 iteration 7

m 3.4406683721083144, b 1.4879302070713722, cost 14.994867596913156 iteration 8

m 1.6308855378034224, b 1.0383405553279617, cost 12.046787238456794 iteration 9


Now it is reducing cost mean it is comimg near global minima point

### Now we can tune iterations =10 to 10000

m 4.96, b 1.44, cost 89.0 iteration 0
m 0.4991999999999983, b 0.26879999999999993, cost 71.10560000000002 iteration 1

m 4.451584000000002, b 1.426176000000001, cost 56.8297702400001 iteration 2

m 0.892231679999997, b 0.5012275199999995, cost 45.43965675929613 iteration 3

m 4.041314713600002, b 1.432759910400001, cost 36.35088701894832 iteration 4

m 1.2008760606719973, b 0.7036872622079998, cost 29.097483330142282 iteration 5

m 3.7095643080294423, b 1.4546767911321612, cost 23.307872849944438 iteration 6

m 1.4424862661541864, b 0.881337636696883, cost 18.685758762535738 iteration 7

m 3.4406683721083144, b 1.4879302070713722, cost 14.994867596913156 iteration 8

m 1.6308855378034224, b 1.0383405553279617, cost 12.046787238456794 iteration 9

m 3.2221235247119777, b 1.5293810083298451, cost 9.691269350698109 iteration 10

m 1.7770832372205707, b 1.1780607551353204, cost 7.8084968312098315 iteration 11

m 3.0439475772474127, b 1.5765710804477953, cost 6.302918117062937 iteration 12

m 1.8898457226770244, b 1.3032248704973899, cost 5.098330841763168 iteration 13

m 2.898169312926714, b 1.6275829443328358, cost 4.133961682056365 iteration 14

m 1.9761515088959358, b 1.4160484030347593, cost 3.361340532576948 iteration 15

m 2.7784216197824048, b 1.6809279342791488, cost 2.741808050753047 iteration 16

m 2.0415541605113807, b 1.5183370872989306, cost 2.244528230107478 iteration 17

m 2.6796170361078637, b 1.735457156285639, cost 1.8449036666988363 iteration 18

m 2.090471617540917, b 1.611567833948162, cost 1.5233119201782324 iteration 19

m 2.5976890103737853, b 1.790290604096816, cost 1.2640979056612756 iteration 20

m 2.1264168621494517, b 1.6969533824619085, cost 1.0547704368105268 iteration 21

m 2.529385561184701, b 1.8447607474362664, cost 0.8853615531285763 iteration 22

m 2.1521818147302194, b 1.7754939584778073, cost 0.7479156468369821 iteration 23

m 2.472104720735685, b 1.8983676540508527, cost 0.6360820885229722 iteration 24

m 2.1699839382964696, b 1.8480185634495874, cost 0.5447903801652151 iteration 25

m 2.423763296438881, b 1.950743302915348, cost 0.4699911136477278 iteration 26

m 2.1815831093070837, b 1.9152179921582295, cost 0.4084494012702221 iteration 27

m 2.3826922006906663, b 2.0016232209455125, cost 0.35758014655339476 iteration 28

m 2.1883747814212473, b 1.9776712492627107, cost 0.31531667795040486 iteration 29

m 2.3475529664737507, b 2.0508239542984783, cost 0.280005985849834 iteration 30

m 2.19146424741668, b 2.0358666977033213, cost 0.2503251729489924 iteration 31

m 2.317271157065729, b 2.0982251873107836, cost 0.2252148202231392 iteration 32


---------------------------------------------------------------------------

---------------------------------------------------------------------------

---------------------------------------------------------------------------


m 2.000000000000002, b 2.999999999999995, cost 1.0255191767873153e-29 iteration 9987

m 2.000000000000001, b 2.9999999999999947, cost 1.0255191767873153e-29 iteration 9988

m 2.000000000000002, b 2.999999999999995, cost 1.0255191767873153e-29 iteration 9989

m 2.000000000000001, b 2.9999999999999947, cost 1.0255191767873153e-29 iteration 9990

m 2.000000000000002, b 2.999999999999995, cost 1.0255191767873153e-29 iteration 9991

m 2.000000000000001, b 2.9999999999999947, cost 1.0255191767873153e-29 iteration 9992

m 2.000000000000002, b 2.999999999999995, cost 1.0255191767873153e-29 iteration 9993

m 2.000000000000001, b 2.9999999999999947, cost 1.0255191767873153e-29 iteration 9994

m 2.000000000000002, b 2.999999999999995, cost 1.0255191767873153e-29 iteration 9995

m 2.000000000000001, b 2.9999999999999947, cost 1.0255191767873153e-29 iteration 9996

m 2.000000000000002, b 2.999999999999995, cost 1.0255191767873153e-29 iteration 9997

m 2.000000000000001, b 2.9999999999999947, cost 1.0255191767873153e-29 iteration 9998

m 2.000000000000002, b 2.999999999999995, cost 1.0255191767873153e-29 iteration 9999


### Now here we can see cost value is repeating mean when you cost value is repeating then we have reached global minima point






