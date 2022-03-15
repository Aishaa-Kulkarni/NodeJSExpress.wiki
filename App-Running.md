# Steps performed in Webstorm IDE:

1. Create an express project whose hierarchy is displayed as below:
![image](https://user-images.githubusercontent.com/59741294/158344415-18fee57b-de78-440e-8910-88c87b637c85.png)

2. Run the code on the server

![image](https://user-images.githubusercontent.com/59741294/158344591-30cbc598-4dec-42b5-a65e-717c28b61f8f.png)

3. After running it shows the output as below:

It is deployed on: http://localhost:3000/db
![image](https://user-images.githubusercontent.com/59741294/158344780-5d604894-279e-40e0-a09f-9a0618d2555d.png)

# Steps followed to push the code to GitHub:

1. Create the repository

2. Change the directory to current where all the code is written for this project and run the below commands:

git init -b main

git add .

git commit -m "First commit"

git remote add origin  <REMOTE_URL> 

$ git remote -v

 git push origin main

Now, the code is successfully pushed on the Github repository

# Heroku Express
URL: https://websystemsnodejsproject.herokuapp.com/db

Now, we can deploy the code already pushed on Github to Heroku. There are 2 ways 

1. Using Heroku CLI

2. Using Heroku web UI

I have used Heroku UI to deploy the code and below are the steps to be followed:

1. Log in to your Heroku account and click on New(create new app)
![image](https://user-images.githubusercontent.com/59741294/158347537-44a14fe7-138f-40c2-bcc9-e68795edc67d.png)

2. Enter the app name as you want then hit on create app

3. Connect the app to the GitHub code
![image](https://user-images.githubusercontent.com/59741294/158347823-49ee4341-cbe7-4d27-8309-ccb58da60842.png)

4. It will show that the GitHub account connected to your Heroku account
![image](https://user-images.githubusercontent.com/59741294/158348072-79c2044e-3bf5-4266-8101-8d5541b48466.png)

5. Click on automatic deploy, select the correct branch and hit on deploy branch button
![image](https://user-images.githubusercontent.com/59741294/158348224-35e773f2-35b5-430a-bc29-bfcff5b87c65.png)

6. It shows that app successfully deployed and shows the URL
![image](https://user-images.githubusercontent.com/59741294/158348675-eb9bdb1a-5a07-47a9-8e72-b96599351e90.png)

![image](https://user-images.githubusercontent.com/59741294/158348755-2ac426df-c802-4cc7-87f2-cc811f7ab5f2.png)

7. App deployed on Heroku
![image](https://user-images.githubusercontent.com/59741294/158348818-5b4345a6-7b90-4759-b679-f855b5cfe826.png)

Localhost URL: http://localhost:3000/db

Heroku URL: https://websystemsnodejsproject.herokuapp.com/db







