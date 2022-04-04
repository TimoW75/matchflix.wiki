# MVC
MVC stands for Model View Controller. It's an architecture pattern that can make application development much more manageable and oversee-able.  

# Model
The model is the backend, it contains all the data logic.  
We made a user model with validators in it.  
  
![image](https://user-images.githubusercontent.com/60609760/161639233-86daaf14-1276-41c5-a603-314d09d7fa26.png)

This model will manage the data and will check if it correct.

# View  
The view is the frontend of the application (or the GUI).  
The views are html documents (hbs in our case) that will be rendered as result of the controllers.  
  
![image](https://user-images.githubusercontent.com/60609760/161638914-de43ab3a-308e-48b1-9903-f05636b355b4.png)  
  
An example of an login page would be  
  
![image](https://user-images.githubusercontent.com/60609760/161639021-33d724db-0626-4c99-b08d-095c92a57332.png)


# Controllers
The controllers are the brains of the app, it controls how the data is displayed.  
### Main
We started using an MVC folder structure. With this folder structure, instead of routing requests like this:

![Screenshot 2022-03-24 103127](https://user-images.githubusercontent.com/60609760/159887295-17ec80b0-9065-411b-b928-d502e2171142.png)

We now use 2 separate folders, 1 for the routing "routes" and one for the controllers "controllers"
To actually use this folder we first have to define and use the routes folder with a body parser in our main index.js file.

![Screenshot 2022-03-24 104638](https://user-images.githubusercontent.com/60609760/159889131-8fc47c31-fc8c-4b92-94a2-866591bf36e2.png)

### routes

In our routes index.js we require express and use express.Router.
Then we require the route files we have and define a variable to it.
We then get the path from an http request and tell it which route to use.
And finally we export it as "router".
A visual example:

![Screenshot 2022-03-24 110827](https://user-images.githubusercontent.com/60609760/159893087-7c96446a-0adb-4977-a7a5-c1fbc47a22e9.png)

Now that we have our index setup in our routes folder we need to create the actual routes we told it to use.
We do that by simply creating the file you told it to use in the routes folder.
We then require express again and use express.Router 
But now we also require the controller file that we will make and we define it as a variable called "controller"
Then we write our GET, PUT, POST, PATCH and DELETE methods. We tell it which path to use, in the login route file "/" /login and "/apple" is "/login/apple". Then we tell it which controller to use and which function in that controller we want to use.
And finally we export it.

![Screenshot 2022-03-24 111821](https://user-images.githubusercontent.com/60609760/159894978-21347515-461a-4194-916a-7a330e94e3c4.png)

### Controllers

We create our controller file that we required in our route file.
We can then define our models if needed.
Then we will create the functions we wanted to use.
And last but not least, we have to export the functions (so the route file can see them).
Visual example:

![image](https://user-images.githubusercontent.com/60609760/159896423-a2c9f43c-41b0-4614-ae54-3dbee1c47a38.png)

All in all your folder structure should look something like this:  
![image](https://user-images.githubusercontent.com/60609760/159896675-ee278474-cb99-4ae0-a240-ac43e18cc475.png)

