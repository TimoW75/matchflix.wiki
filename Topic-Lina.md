# Error Handling
There are many types of errors that can occur when using an app. With every error it is important that it is communicated to the user clearly and calmly. The message of error must be clear, in order to not scare the user. It is best if the message helps the user to solve the error. This can be with a line of text as explanation, or a clear marking of where the error is.

## Error object
An error object is built into Node.js. It gives you information on what is going wrong when there is an error. Running the code below will stop the program when something goes wrong. The error can then be corrected by the information that is provided.
````javascript
throw new Error('Can not load page')
````

## Exception Handler
One of the Exception Handlers is try/catch. If something goes wrong with the code in the "try" section, the code in "catch" is executed. So this code takes control and the app can continue to work. If there is no exception in "try", the code in "catch" is never touched.
````javascript
try {
//code
} catch (value) {
//code
}
````

## Uncaught exception
An unexpected error may occur. Your program will then crash. By adding the code below, the user will receive a message and he/she knows that something has gone wrong. This helps the user to solve the problem.
````javascript
process.on('uncaughtException', err => {
console.error('There was an uncaught error', err)
process.exit(1)
})
````

## Progressive Enhancement
When logging in and creating an account, a lot can go wrong. For example, the user forgets to enter a password after entering the username. It is important that the user is then kindly reminded to enter a password. This also applies when creating an account, if the user forgets to fill in an input field. In this app, the user is told to fill in the other input fields, the moment he/she clicks the button to continue. The user is then not redirected to the next page. Instead, a message will appear on the screen. This is a simple message that only helps the user with fixing the problem.

````javascript
if (form) {
form.addEventListener("submit", (event) => {
// Make sure the message doesnt appear yet
event.preventDefault();
// Invoke the fields that need to be checked
const inputs = event.target.querySelectorAll("input");
// Indicate where the error must come
const errormelden = event.target.querySelector(".error");
if (!inputs[0].value || !inputs[1].value) {
// css for error message
errormelden.classList.add("errorcss");
// Text for error message
errormelden.innerHTML = "Niet alle invoervelden zijn ingevuld!";
} else {
event.target.submit();
}
});
}
````

## 404
It may happen that the user wants to link to a page that does not exist, or that the device is not connected to the internet. The app will then not proceed beyond its current state, but it may not be clear to the user why the app is not proceeding. It is important that the user gets clarity about why nothing is happening. In this case, the app links to a 404 page. Here the user can see what is going wrong and he/she can fix the problem.
The code below says: for any page (*), if there is a 404 message, then link to 404.hbs.

````javascript
router.get('*', (req, res) => {
  res.status(404).render('404');
});
````