# Nodemailer
I have chosen the topic #8 - Send registration e-mails with Node-mailer. Nodemailer is a NPM package that makes sending e-mails easy for you. You can send your users emails when they for example register on your app or want to reset their password. In our application we use Nodemailer in combination with a platform where you can send test emails called Ethereal. This is the platform Nodemailer provides in their Getting Started guide and I choose to follow that.

## Installation & usage
During the installation of Nodemailer I read the following guide and used their steps. They already provided example code which was connected to the Ethereal platform to see if emails were sending. [https://nodemailer.com/about/](https://nodemailer.com/about/)

1. Install their NPM package in the project
```
npm install nodemailer
```
2. I used the following [example](https://nodemailer.com/about/#example) to test if emails were send
```JS
"use strict";
const nodemailer = require("nodemailer");

// async..await is not allowed in global scope, must use a wrapper
async function main() {
  // Generate test SMTP service account from ethereal.email
  // Only needed if you don't have a real mail account for testing
  let testAccount = await nodemailer.createTestAccount();

  // create reusable transporter object using the default SMTP transport
  let transporter = nodemailer.createTransport({
    host: "smtp.ethereal.email",
    port: 587,
    secure: false, // true for 465, false for other ports
    auth: {
      user: testAccount.user, // generated ethereal user
      pass: testAccount.pass, // generated ethereal password
    },
  });

  // send mail with defined transport object
  let info = await transporter.sendMail({
    from: '"Fred Foo 👻" <foo@example.com>', // sender address
    to: "bar@example.com, baz@example.com", // list of receivers
    subject: "Hello ✔", // Subject line
    text: "Hello world?", // plain text body
    html: "<b>Hello world?</b>", // html body
  });

  console.log("Message sent: %s", info.messageId);
  // Message sent: <b658f8ca-6296-ccf4-8306-87d57a0b4321@example.com>

  // Preview only available when sending through an Ethereal account
  console.log("Preview URL: %s", nodemailer.getTestMessageUrl(info));
  // Preview URL: https://ethereal.email/message/WaQKMgKddxQDoou...
}

main().catch(console.error);
```
3. I changed a few small details in the code and removed the comments provided by Nodemailer
```JS
async function sendEmail(email) {
    let testAccount = await nodemailer.createTestAccount();
  
    let transporter = nodemailer.createTransport({
      host: "smtp.ethereal.email",
      port: 587,
      secure: false,
      auth: {
        user: testAccount.user,
        pass: testAccount.pass,
      },
    });
  
    let info = await transporter.sendMail({
      from: '"Matchflix" <hello@matchflix.com>',
      to: email,
      subject: "Registratie voltooid | Matchflix",
      text: "Welkom bij Matchflix, " + email + "! Het registreren van je account is voltooid!",
      html: "<b>Welkom bij Matchflix, " + email + "! Het registreren van je account is voltooid!</b>",
    });
  
    console.log("Message sent: %s", info.messageId);
    console.log("Preview URL: %s", nodemailer.getTestMessageUrl(info));
}
```
4. I added that the function will run when ever someone filled in the registration form and submitted it
```JS
const register = async (req, res) => {
    console.log(req.body.name);
	const hashedPassword = await bcrypt.hash(req.body.password, saltRounds);
    const createUser = new User({
        name: req.body.name,
        age: req.body.age,
        gender: req.body.gender,
        email: req.body.email,
        password: hashedPassword
    });

    createUser.save((error) => {
        if (error) {
            console.error(error);
            return res.status(500).redirect('/register');
        } else {
            console.log("Account aangemaakt!")
            session = req.session;
            session.email = req.body.email;
            sendEmail(req.body.email).catch(console.error); // <--- Here
            return res.status(200).redirect('series');
        }
    });
};
```
5. Whenever someone finished the registration a link in the server console is provided to see if the email is sent to the test platform
![image](https://user-images.githubusercontent.com/56598338/161607275-6f226bb7-f978-4191-ab84-f95a25b8f924.png)
6. When you click on the link provided in the server console you will see the following information
![image](https://user-images.githubusercontent.com/56598338/161607421-79bf57c3-a2d5-44a3-95c1-a8a72b24ed19.png)
