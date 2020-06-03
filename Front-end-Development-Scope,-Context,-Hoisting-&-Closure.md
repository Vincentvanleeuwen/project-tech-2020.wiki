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

If you however would like to be able to use that variable outside the function you can make use of Hoisting.
By placing allDogs outside the function, without a definition, you can then set the variable within the function, and still use it outside the function.

```javascript
let allDogs;
async function dogVariables(req, res, next) {

  allDogs = await getDogs(); // You won't be able to use this outside the function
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

A closure is when your function returns another function. This is useful for making your custom functions. for instance:

```javascript
dogSchema.statics = {

  blockMatch: (match, currentDog) => {

    return currentDog.filter(dog => {

      if (dog !== match) {
        return dog;
      }

    });

  }
}
```
Here you can see how blockMatch returns a higher order function. It will return only dogs that match the match variable.

## Source
McGinnis, T. ,“The Ultimate Guide to Hoisting, Scopes, and Closures in JavaScript” TylerMcGinnis, (2018, 16 October. ), https://tylermcginnis.com/ultimate-guide-to-execution-contexts-hoisting-scopes-and-closures-in-javascript/. at date 3 June. 2020,
