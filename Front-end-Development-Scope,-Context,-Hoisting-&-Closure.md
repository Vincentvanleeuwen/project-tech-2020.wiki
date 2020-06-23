## Global Execution Context
The Global Execution Context is fairly simple.
The window contains the global object. If you'd like to use the global context, you can either call window or this.
It starts by creating all the variables and functions. Once it created these, it'll assign them to the name you've given it. e.g.:
```javascript
let matches = require('./routes/matches');
```
It'll first create the require function. Once this has been created it'll assign it to the variable "matches".
Therefore in the creation phase, matches will be undefined. Once the Global execution context executed, it won't be undefined anymore.

## Scope
The scope means, where you can access the functions/variables.
If you for example put a "const test" in a function, you won't be able to read that variable outside that function.

```javascript
async function dogVariables(req, res, next) {

  const allDogs = await getDogs(); // You won't be able to use this outside the function
  const allMessages = await getMessages();

  req.session.user = {email: req.body.email};
  req.session.matches = Dog.dogMatches(allDogs, req.session.user);
  req.session.allDogs = allDogs;
  req.session.selected = Dog.selectedConversation(req.session.allDogs,req.session.user, 0);
  req.session.messages =  Message.getMessages(allMessages, req.session.user.email, req.session.selected.email);

  next();

}
dogVariables();
console.log(allDogs) // undefined
```
## Hoisting

In JavaScript all functions and variables are hoisted. Hoisting means that you can use a function or variable before it's defined, this is done by placing all the code starting with **var** or **function** into memory space. Let and const however won't be accessible. let will show "Cannot access variable before initialization" and const will show "Missing initializer in const declaration". Also during this the scope chain will be created, and lastly the value of this will be set to the default global namespace, AKA, the window object. They call this **the creation phase**. After the creation phase **the execution phase** starts. In the execution phase JavaScript will read each line of code. During this JavaScript allows each variable or function to access the memory space to add the values that have been set before the initial declaration of the variable or function.
The act of saving the functions and variables in a so called memory space and making them available in the execution phase is called hoisting.

For example:
```javascript
animal = "dog";
const animal;
console.log(animal) // returns "dog"
```

If you would like to be able to use a variable outside the function you can make use of Hoisting.
By placing allDogs outside the function, without a definition, you can then set the variable within the function, and still use it outside the function.

```javascript
let allDogs;
async function dogVariables(req, res, next) {

  allDogs = await getDogs(); // You can now acces allDogs outside this function!!
  const allMessages = await getMessages();

  req.session.user = {email: req.body.email};
  req.session.matches = Dog.dogMatches(allDogs, req.session.user);
  req.session.allDogs = allDogs;
  req.session.selected = Dog.selectedConversation(req.session.allDogs,req.session.user, 0);
  req.session.messages =  Message.getMessages(allMessages, req.session.user.email, req.session.selected.email);

  next();

}
dogVariables();
console.log(allDogs) // All the dogs!
```

## Closures

A closure is actually just a function bundled with another function. With closures you can access the outside scopes from the inner function.
Read the comments for further explanation.

```javascript
const dogs = []; // This is the global scope. You can access this constant everywhere.

console.log(dogs) //Returns an empty array

function dogVariables() { // The function within the global scope.

  // Get dogs collection & messages collection from mongoDB
  dogs = await Dog.getDogs(); // This is the local scope. This can only be read within the function

  // Set the session for this user if undefined
  function setSession() { // This is the closure. It's the function within dogVariables(req, res, next);
      console.log(dogs) // returns an array with dogs  ['dog 1', 'dog 2', 'dog 3']
  }

}
console.log(dogs) // Empty array

dogVariables();

console.log(dogs) // returns an array with dogs  ['dog 1', 'dog 2', 'dog 3']
```


## Sources
McGinnis, T. (2018, 16 October. ). “The Ultimate Guide to Hoisting, Scopes, and Closures in JavaScript” TylerMcGinnis, at https://tylermcginnis.com/ultimate-guide-to-execution-contexts-hoisting-scopes-and-closures-in-javascript/. at date 3 June, 2020.

MDN contributors. (May 31, 2020). "Closures", at https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures at date 23 June, 2020.

Gillus, T. (December 13, 2015). "JavaScript Variables and Functions are Hoisted Prior to Execution" at http://tramaine.me/blog/javascript-variables-and-functions-are-hoisted-prior-to-execution#:~:text=All%20JavaScript%20code%20executes%20in,and%20functions%20into%20memory%20space.