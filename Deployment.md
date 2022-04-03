


# Deploy your app

* Login with github on Heroku.
* Connect your repository.
* Make a Procfile in your root.
* Connect the database by typing the connection string in the Config Vars.


The Procfile will tell heroku what command to run to start your server. Put the following code in your procfile:
Replace index with your file name.
```bash
web:node index.js
```