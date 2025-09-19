The machine learning algo are categozied into three part

1. **Superwised. ->** mean you have data set you have class level and target variable present

2. **Unsuperwised. ->** mean you have data set you have not class level and target variable present. you have set of featue. Here we are tyring find out underlying the structure in that data. Some time we are trying to finf cluster of the data. we can make some predection

3. **Reenforcement learning**

<img width="618" height="336" alt="Screenshot 2025-09-17 at 11 37 05 PM" src="https://github.com/user-attachments/assets/1087b634-9758-4539-9422-a5c6f535a829" />=2

Now here we want to identify cluster(group). Now we have data set but we have not trget. We are trying to find structure

<img width="606" height="326" alt="Screenshot 2025-09-17 at 11 42 36 PM" src="https://github.com/user-attachments/assets/ef2faafb-7884-40e8-8791-2ae442d67ef4" />

One way of looking this above cluster

K mean k is free parameter before start the algo we need to tell wt is value of k. In above diagram k=2 here there two cluster

So Now first step is consider 2 random point we called them centroid as well

<img width="821" height="466" alt="Screenshot 2025-09-19 at 8 31 52 AM" src="https://github.com/user-attachments/assets/899fc318-0d9b-4516-971d-99db1d5e46ec" />

Intially these centroid can place any place of then plane

NEXT Step is identification of distance of each of data point from these centroid. For example if one data point is nearrest red centriod then we can say it is belong to red cluster.

Simple Mathmetical way to identify distance is draw this kind of line and connecting two centroid by line then draw perpendicular line

Any thing from left side belong red cluster and anything right side of line belong green cluster

<img width="840" height="486" alt="Screenshot 2025-09-19 at 8 46 41 AM" src="https://github.com/user-attachments/assets/5f250da8-f372-4120-bbc9-b7eb592fb4d1" />

Now we have inperfect two cluster but we need to improve this cluster. Now we need to try adject two centroid mean we need to find center of gravity 

<img width="835" height="463" alt="Screenshot 2025-09-19 at 8 51 18 AM" src="https://github.com/user-attachments/assets/8caacd8a-1055-488f-ba96-820ddf33dc7e" />

 
Now again repeat the above step

We need recompute distance between data point to centroid. if the point is more than near to red then put it in red cluster otherwise in the green cluster.


So now we need to draw a line between two centroid then draw perpendicular line like below

<img width="864" height="458" alt="Screenshot 2025-09-19 at 8 59 05 AM" src="https://github.com/user-attachments/assets/f232d436-4f21-45a1-9cd1-aaadbefd2e49" />


Now again repeat the step recalculate the centroid 


<img width="790" height="462" alt="Screenshot 2025-09-19 at 9 01 25 AM" src="https://github.com/user-attachments/assets/a6c042b1-bb8d-43e1-b93c-b7639f7d3333" />


Keep on repeating this process re-calculate the centroid and re-calculate the distance indivisule data point and re-adjest the cluster untill the point that none of the data point change the cluster.

 
<img width="765" height="458" alt="Screenshot 2025-09-19 at 9 07 30 AM" src="https://github.com/user-attachments/assets/d95cf862-ea0b-410b-9ab5-5c0499ccc8d0" />

<img width="862" height="459" alt="Screenshot 2025-09-19 at 9 08 37 AM" src="https://github.com/user-attachments/assets/203d6f86-e176-451c-8e6f-683877d39f17" />


Now below is final cluster

<img width="817" height="445" alt="Screenshot 2025-09-19 at 9 09 33 AM" src="https://github.com/user-attachments/assets/80b46706-ad78-4f74-8e2b-77488e03f367" />

Now most importent point is we need to supply K to our algo but wt is good number of K becuase here we have 2 dimension space but in reality we have so many fatures. So how to visilzed the on scattle plot. So, there is technique called algo method.

<img width="880" height="363" alt="Screenshot 2025-09-19 at 9 16 01 AM" src="https://github.com/user-attachments/assets/d27447d6-f842-4b88-8b0f-1749c05059bc" />

Now just look it our data set
<img width="623" height="456" alt="Screenshot 2025-09-19 at 9 18 06 AM" src="https://github.com/user-attachments/assets/1c334233-cbb0-4011-9500-dc0beb64c4a6" />

We have started with two cluster

<img width="735" height="476" alt="Screenshot 2025-09-19 at 9 19 49 AM" src="https://github.com/user-attachments/assets/c0ffe0ea-146c-4a5d-9a7b-650df79490a7" />


But some one can start four cluster

<img width="666" height="464" alt="Screenshot 2025-09-19 at 9 20 54 AM" src="https://github.com/user-attachments/assets/1efc02f6-87b8-48a3-805a-650b010180cb" />

Thrid persion might be say there are actually 6 cluster


<img width="604" height="448" alt="Screenshot 2025-09-19 at 9 22 07 AM" src="https://github.com/user-attachments/assets/8739898f-3f27-4edb-980e-18877c017e6a" />


