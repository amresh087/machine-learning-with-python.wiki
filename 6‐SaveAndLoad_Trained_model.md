*  #  Pickle
*  #  sklearn joblib


Now here we are taking existing algo Liner Regression then trainer algo then save it. After that load it then it will work previously which is alreday trained. Mean no need to trained again. Same thing we can give some one for using your model

<img width="700" height="350" alt="Screenshot 2025-09-05 at 10 24 38 AM" src="https://github.com/user-attachments/assets/c668b884-cae0-4ab5-ad42-dba63d0fcab9" />


Mean when you trained more and more then your model will predict very realstic. For example, you are football player when you are doing more and more practic then you become very good player.

Now coming our model, suppose we have more taining data like gigabyte then training step will take more times.

If we can save train model in file then it is good becuase we can load same trained then no need to every time trained it.


<img width="509" height="626" alt="Screenshot 2025-09-05 at 11 20 21 AM" src="https://github.com/user-attachments/assets/c0f10e67-43a8-4cad-9305-9f20df5a2ef8" />


# Save Model To a File Using Python Pickle

      import pickle

      with open('model_pickle','wb') as file:
          pickle.dump(model,file)

Here we are opening file in wb mean write binar mode

## Now you can see model_pickle file is created in your directory. That file contains only bainary data

# Load Saved Model

<img width="580" height="340" alt="Screenshot 2025-09-05 at 12 05 00 PM" src="https://github.com/user-attachments/assets/6fad61bc-0f7c-48ac-90cf-008b1145cd62" />

# Save Trained Model Using joblib



<img width="618" height="464" alt="Screenshot 2025-09-05 at 12 06 14 PM" src="https://github.com/user-attachments/assets/eb3f91d4-8966-437f-9197-72830626e183" />
