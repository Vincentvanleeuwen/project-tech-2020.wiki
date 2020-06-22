##*What is Unit Testing?*

You can check for mistakes and prevent them from being seen by users.

It's a software development technique used by many in the coding scene.

It's adviced to begin with writing your tests before writing the actual code. It's much harder to anticipate what kind of test you need to write when you've already written all of the code.

##**Testrunners:**

The test runner will give you a nice output of all the tests that you have created, so you get "pretty test results".

If a test fails, it won't stop running your code thus it will finish every test you have made.

Because of good unit tests the code will be predictable for your team. 

You can run a test automaticly on each save (kind of like a linter but for the logic of your code)

##**Why?**

Code feels simple from the start, but it doesn't stay simple.

This is because it keeps growing in more and more cases, therefore it's just too much to keep in your head.

##**Examples**

[Test] if a dog is in matches or in dislikes

Have a file based on test scripts.

```jsx
it('Check for dogs', () ⇒  getDogs().then(result => expect(result.length).toBe(!0));
```

##**Tips!**

Log the errors like this "Expected a total of: 808, was: 0".
where 808 is expected outcome and 0 is the outcome of the test.
When using tests like this, you can easily find the errors within your code.