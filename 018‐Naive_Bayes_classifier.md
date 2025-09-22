# Probability

## Naive Bayes most importence theorams. 

It is very usefull in machine learning. you may have seen it as complicated formula regarding the some ratio of the Probability.
Naive basically says, once I have many events I do not know how handle them are there naive assumations that I can make a them to make math work easy.

For Example:

🔍 Titanic

📧 Spam detection

😀 Sentiment analysis (Review Positive/Negative)

🏥 Medical diagnosis 

📊 Text categorization (News  Politics, Sports, doing in classify Tech)

🔍 Document classification (Legal vs Non-legal docs)

😀 Face dection




<img width="500" height="250" alt="Screenshot 2025-09-22 at 9 29 59 PM" src="https://github.com/user-attachments/assets/6a25039c-3abb-4d7f-8173-a16d76380bc3" />


### Probability of Head and tail

<img width="500" height="250" alt="Screenshot 2025-09-21 at 4 12 21 PM" src="https://github.com/user-attachments/assets/19620e00-aa3e-470d-aefd-aa1e954e5903" />

Probability of pick random card which will queen

<img width="500" height="250" alt="Screenshot 2025-09-21 at 4 13 27 PM" src="https://github.com/user-attachments/assets/061d23ad-de27-48ae-8670-73bc3f0c10f2" />

We know there are four queen card out of 52 card

<img width="500" height="250" alt="Screenshot 2025-09-21 at 4 14 31 PM" src="https://github.com/user-attachments/assets/4804b64a-dcae-4ca7-aa93-4cb4ec862341" />

Now, we can calculate Probability of Queen

<img width="500" height="250" alt="Screenshot 2025-09-21 at 4 16 54 PM" src="https://github.com/user-attachments/assets/a5ad40bb-b6ee-4bbd-b815-6a32c23da465" />

# The condition Probability

If we know card is picked is diamand then wt is Probability of getting a queen well this is called condition Probability where we know that even A is occured and now you are trying to predict the Probability of B.

<img width="500" height="250" alt="Screenshot 2025-09-21 at 4 23 10 PM" src="https://github.com/user-attachments/assets/4735464e-667b-47fb-b85b-6f7eee50b7f3" /> 

Now we know total diamand cards are 13. Diamand queen this 1. 

<img width="500" height="250" alt="Screenshot 2025-09-21 at 4 32 19 PM" src="https://github.com/user-attachments/assets/0c11f84f-bd55-412c-ae4e-6e6b98256c42" />

<img width="700" height="350" alt="Screenshot 2025-09-21 at 4 34 18 PM" src="https://github.com/user-attachments/assets/109c5ac7-b3ab-4907-8fa1-c43dc98425e6" />

<img width="700" height="350" alt="Screenshot 2025-09-21 at 4 36 30 PM" src="https://github.com/user-attachments/assets/b5115917-5250-42af-8f18-5879cd4a0bac" />


<img width="700" height="350" alt="Screenshot 2025-09-21 at 4 39 22 PM" src="https://github.com/user-attachments/assets/c976cfc2-dfdc-4eab-91ec-d7d13c4b3c16" />

## Let us come on Titanic example

We have data set like below


<img width="757" height="228" alt="Screenshot 2025-09-21 at 5 39 00 PM" src="https://github.com/user-attachments/assets/6358e8f9-da7b-4ea0-bcde-c90e7ff92282" />


Based on above data we are trying to find out survival rate here we can use Bayes theorem 
where we are tyring to find Probability of survival based on the feature 

such as if the person of male the class age cabine fare and the resion is called naive bayers is becuase we make a naive assumstion that the features which is male class age cabins and so on are independence of each other in really some of features might be dependent such as fair is fair cabin are kind of related 

but we assume for simplicity that are not related. Hence it is called naive bayes and it is simple assumption which is reduce our calculation and make the algorithem simple yet effctive.


# CountVectorizer

suppose you are trying to use CountVectorizer mean there are some text you want convert it into number

So now we need to find out unique word then create it as feature or column. Here for every sentence one row in below diagram four sentance then 4 rows. Every sentance we are checking every word present or not. If present then 1 if not present then 0

<img width="700" height="350" alt="Screenshot 2025-09-22 at 10 24 57 PM" src="https://github.com/user-attachments/assets/a62a28d3-7d05-4677-bfbf-6eb13cc9b238" />



<img width="627" height="327" alt="Screenshot 2025-09-22 at 11 20 13 PM" src="https://github.com/user-attachments/assets/f4fff914-d3a9-4407-969b-d8fcc4576720" />




