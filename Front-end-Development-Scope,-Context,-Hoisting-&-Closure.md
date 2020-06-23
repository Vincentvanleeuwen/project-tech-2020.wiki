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

In Javascript all functions and variables are hoisted. Hoisting means that you can use a function or variable before it's defined. For instance:
```javascript
animal = "dog";
const animal = "cow"
```


If you however would like to be able to use that variable outside the function you can make use of Hoisting.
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
McGinnis, T. (2018, 16 October. ). “The Ultimate Guide to Hoisting, Scopes, and Closures in JavaScript” TylerMcGinnis,  https://tylermcginnis.com/ultimate-guide-to-execution-contexts-hoisting-scopes-and-closures-in-javascript/. at date 3 June, 2020.

MDN contributors. (May 31, 2020). "Closures", https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures at date 23 June, 2020.