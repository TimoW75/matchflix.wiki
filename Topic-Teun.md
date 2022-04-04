# Mongoose  
<p align="center" width="100%">
    <img width="33%" src="https://user-images.githubusercontent.com/60609760/161625512-89e7fa08-e614-4528-91f7-7bebc3468a6c.png"> 
</p>

## What is mongoose?
Mongoose is an Object Data Modeling library for MongoDB and Node.js.  
It allows you to model your data with schema's. And it includes; type casting, validation, query building, business logic hooks and more.

- ### Type casting
Type casting can be seen as the process of converting the data type of an outcome to another data type.  
This can be done with: `value «Object» value to cast`
An example of this can be  
````js
const schema = new Schema({ name: String });
````  

- ### Validation
Validation is middleware which is defined in the SchemaType.  
All SchemaTypes can have built-in validators like `required: true`, Numbers can have min or max validators and Strings have validators like  `enum`, `match` or `minLength`.
An example I used in our application:
````js
  gender: {
        type: String,
		enum: {
			values: ['Man', 'Woman', 'Other'],
			message: '{VALUE} is not a valid gender'
		}
    },
````  

- ### Query building  
A query is a request for information from a database.  
Mongoose allows you to execute a mongoose query in 2 ways. Asynchronously with a callback or as a promise with `.then()` 
An example of one of those queries can be 
````js
const Person = mongoose.model('Person', yourSchema);

// find each person with a last name matching 'Ghost', selecting the `name` and `occupation` fields
Person.findOne({ 'name.last': 'Ghost' }, 'name occupation', function (err, person) {
  if (err) return handleError(err);
  // Prints "Space Ghost is a talk show host".
  console.log('%s %s is a %s.', person.name.first, person.name.last,
    person.occupation);
});
````  

- ### Business Logic Hooks 
Business logic is the custom rules or algorithms that handle the exchange of information between a database and user interface.  
Hooks are used to add any functionality before or after our Mongoose methods like save, validate etc.  
The `save()` function triggers `validate()` hooks, because mongoose has a built-in `pre('save')` hook that calls `validate()`.  
All `pre`- and `post('validate')` hooks get called before any `pre('save')` hooks.  
An example of this would be:  
````js
schema.pre('validate', function() {
  console.log('this gets printed first');
});
schema.post('validate', function() {
  console.log('this gets printed second');
});
schema.pre('save', function() {
  console.log('this gets printed third');
});
schema.post('save', function() {
  console.log('this gets printed fourth');
});
````
## Installing and setting up mongoose  
  
First you need to have your project set up and MongoDB  
then
`> npm install mongoose` 
After it is installed require it as follows  
````js
const mongoose = require('mongoose');
````
then we connect to the DB with:
`mongoose.connect('mongodb://username:password@host:port/database?options...');` 
We will then create a model directory with a new .js file (which will be our model)
first we wil require mongoose again in this file,
then we will define a new schema with: 
````js
const schemaName = new mongoose.Schema({
name:{
		type: String,
		required: true
	}
})
````
Then compile and export this schema with
````js
module.exports = mongoose.model("exportName", schemaName); 
````


## What did we use?  
  
In our project we made a userSchema and exported it as an model  
````js
const mongoose = require("mongoose");

//Define a schema
const userSchema = new mongoose.Schema({
	name:{
		type: String,
		required: true
	},
	age: {
		type: Number,
		required: true
	},
    gender: {
        type: String,
		enum: {
			values: ['Man', 'Woman', 'Other'],
			message: '{VALUE} is not a valid gender'
		}
    },
    email: {
        type: String,
		required: true,
		unique: true,
    },
    password: {
        type: String,
		required: true,
    },
	about:{
		type: String
	},
	shows:[{       
			type: String
		}],	
	matches:[{
		type: mongoose.Schema.Types.ObjectId
	}]
});


//compile schema into model
module.exports = mongoose.model("User", userSchema); 
````  
In this schema we used some validation:
`required` validators at the most schemaTypes, an `enum` at the gender, and an `unique` validator at email.  
As schemaType we mostly used strings, a number for age and an objectId in the array of matches.  
  
Besides type casting and validation, we also used Queries  
some examples shown below  
````js
const addToMatches = await User.findOneAndUpdate({email: session.email}, {
		$addToSet: {
			matches: matchedPerson
		}}).lean().exec();
	// $addToSet will add the matched person's ObjectID to the "matches" list of the app User if it does not already exist in there.
    res.redirect("match");
...
````  
and  
````js
  const createUser = new User({
        name: req.body.name,
        age: req.body.age,
        gender: req.body.gender,
        email: req.body.email,
        password: hashedPassword
    });
    // Creates user and saves it in the database
    createUser.save((error) => { 
...
````


#### Sources used
[Mongoose docs](https://mongoosejs.com/docs/guide.html)  
[FreeCodeCamp](https://www.freecodecamp.org/news/introduction-to-mongoose-for-mongodb-d2a7aa593c57/)  
[Investopedia (business logic)](https://www.investopedia.com/terms/b/businesslogic.asp)