# Heroku

For our deployment we used Heroku. Heroku is a free cloud application platform that can host your Node.js apps. Connect your github repo to heroku and heroku will deploy your app so that it can be used in the cloud. We chose Heroku because are teams is familiar with this hosting platform. We have used it before and found it to work well.  


# Deploy your app

* Login with github on Heroku.
* Connect your repository.
* Make a Procfile in your root.
* Connect the database by typing the connection string in the Config Vars.


The Procfile will tell heroku what command to run to start your server. Put the following code in your procfile:
Replace index with your file name.
```bash
web:node index.js
````

# Our app

Our app is live on Heroku and can be visited with the following link:
https://matchflix-tech.herokuapp.com/
The app is made for a device with a viewport of 428x926.
web:node index.js
```