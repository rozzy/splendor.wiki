# Foreword
Tasks and exercises to check your knowledge of JavaScript. If an exercise contains a questions, explain your decision.

I guess it would be better to solve the tasks in a separate repository. You can write your answers in `README` or create `.js` files with your solutions.


# Basics

## 1. Hello World  
Create a simple html-page with an alert with text "Hello World".  
    
## 2. Working with variables
1. Initialize two variables: `admin` and `name`    
2. Assign string `"root"` to the variable `admin`  
3. Copy the value from the variable `admin` to the variable `name`  
4. Print to the console both values

## 3. Questions about the type conversion
Think about what the results the following expressions will have.  
Check yourself with the console.

```javascript
"" + 1 + 0
"" - 1 + 0
true + false
6 / "3"
"2" * "3"
4 + 5 + "px"
"$" + 4 + 5

"4" - 2

"4px" - 2

7 / 0

"  -9\n" + 5
"  -9\n" - 5
5 && 2

2 && 5

5 || 0

0 || 5
null + 1
undefined + 1
null == "\n0\n"
+null == +"\n0\n"
```

## 4. Is "else" required?
The next function returns `true`, if the argument more than `18`.  
Otherwise, it returns the result of a confirm window.
```javascript
function checkAge(age) {
  if (age > 18) {
    return true;
  } else {
    // ...
    return confirm('Are you over 18?');
  }
}
```

If we remove `else`, will that function work the same?
```javascript
function checkAge(age) {
  if (age > 18) {
    return true;
  }
  // ...
  return confirm('Are you over 18?');
}
```
Is there any difference between these two variants?

## 5. Hello World for functions
Write a function `min(a, b)` to return the smaller number of the given arguments `a` and `b`.  
```javascript
min(2, 2) == 2; // true
min(3, -1) == -1; // true
min(1, 3) == 3; // false
```

## 6. Prime Number
Write a function that accepts a number as an argument and check the number is prime or not.
```javascript
isPrime(5); // true
isPrime(6); // false
```

## 7. Last value of the loop
What will be the last value of the loop? Why?
```javascript
var i = 3;

while (i) {
  console.log(i--);
}
```

## 8. Even or Odd
Write a for-loop that will iterate from 0 to 15. For each iteration, it will check if the current number is odd or even, and print a message to the console.
```javascript
// will be printed to the console:
// 0 is even
// 1 is odd
// 2 is even
// ...
```

## 9. For into While
Rewrite this code from `for-loop` to `while-loop` without changing the loop logic.
```javascript
for (var i = 0; i < 5; i++) {
  console.log("number", i);
}
```

## 10. Switch to If
Write `if...else` statement corresponding to the following `switch` construction:
```javascript
switch (browser) {
  case 'IE':
    console.log('Please, download Chrome or Firefox');
    break;

  case 'Chrome':
  case 'Firefox':
  case 'Safari':
  case 'Opera':
    console.log('This browser is supported!');
    break;

  default:
    console.log('We are not able to identify your browser');
}
```

## 11. NFE
What is the result of the following code:
```js
function a() { return 1; }

console.log(a);
```

And what of the following? What's the difference and why?
```js
(function g() { return 1; });

console.log(g);
```

## 12. Check if the object is empty
Create function `isEmpty(obj)` to return `true` if the given object doesn't have any properties, and return `false` if it have any props.
```js
function isEmpty(obj) {
 // ...
}

var schedule = {};

console.log(isEmpty(schedule)); // true

schedule["12:30"] = "lunch";

console.log(isEmpty(schedule)); // false
```

## 13. Salaries
There is an object with salaries. Write a code to print the sum of all salaries.
If the given object is empty - return 0.

```js
var salaries = {
  "Andrew": 10000,
  "Peter": 12300,
  "John": 14500
};

countSalariesSum(salaries); // 36800
```

## 14. [Maximum subarray problem](https://en.wikipedia.org/wiki/Maximum_subarray_problem)
There is an array of numbers: `var arr = [1, -2, 3, 4, -9, 6]`.  
The task is to find contiguous subarray within a one-dimensional array of numbers which has the largest sum.
You need to return only the sum.
```js
getMaxSubSum([-1, 2, 3, -9]); // 2 + 3 = 5
getMaxSubSum([2, -1, 2, 3, -9]); // 6
getMaxSubSum([-1, 2, 3, -9, 11]); // 11
getMaxSubSum([-2, -1, 1, 2]); // 3
getMaxSubSum([100, -9, 2, -3, 5]); // 100
getMaxSubSum([1, 2, 3]); // 6
```

## 15. Camelize.it
Create a function `toCamelCase` to transform strings like `border-top-left` into `borderTopLeft`.
```js
toCamelCase('to-camel-case'); // toCamelCase
toCamelCase('border-top-left-radius'); // borderTopLeftRadius
```

## 16. Unique array
Create a function `unique` to return array contains only unique values.
```js
var strings = ['apple', 'carrot', 'pie', 'orange', 'apple', 'juice', 'pie'];

unique(strings); // apple, carrot, pie, orange, juice
```

## 17. Most frequent entity
Write a function `getMostFrequentItem(array)` to find the most frequent item of an array.
```js
var items = [3, 'a', 'a', 'a', 2, 3, 'a', 3, 'a', 2, 4, 9, 3];

getMostFrequentItem(items); // output: 'a' (5 times)
```

## 18. Reverse a number
Write a function that reverse a number.
```js
reverseNumber(12345); // 54321
reverseNumber(); // null
```

## 19. Palindrome
Write a function that checks whether a passed string is palindrome or not.
```js
isPalindrome('never odd or even'); // true
```

## 20. First not repeated character
Write a function that find the first not repeated character in a given string.
```js
getFirstNotRepeatedCharacter('abcdefggfedcba'); // null
getFirstNotRepeatedCharacter('djodelkoejod'); // l
```

## 21. Is it a weekend?
Write a function to test whether a date is a weekend.
```js
isWeekend('Oct 29, 2016'); // true
isWeekend('07 07 2016'); // false
isWeekend('11-13-2016'); // true
```

## 22. What was yesterday?
Write a function to calculate yesterday day of a given date.
```js
yesterday(); // Oct 26, 2016
yesterday('Dec 12, 2015'); // Dec 11, 2015
yesterday('02 21 2013'); // Feb 20, 2013
```

## 23. Random number
Write a function to generate a random number for a given range.
```js
rand(1, 100); // 52
```

## 24. [Fibonacci Number](http://mathworld.wolfram.com/FibonacciNumber.html)
In mathematics, the Fibonacci numbers are the numbers in the following integer sequence, called the Fibonacci sequence, and characterized by the fact that every number after the first two is the sum of the two preceding ones:  
  
![Fn = Fn-1 + Fn-2](https://wikimedia.org/api/rest_v1/media/math/render/svg/0fff1a1716fcc169546079870357f92757ade5fa)  
  
Write Fibonacci realization in JavaScript that returns an array of numbers:  
```js
// fibonacci(n)  where `n` is the length of an array
fibonacci(20); // [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765]
```

## 25. Spam
Write a function `checkSpam(str)` that return `true` if the given string contains words `xxx` or `mackeeper`.  
Function must be case insensitive and **not** use regular expressions.
```js
checkSpam('Download new MacKeeper'); // true
checkSpam('New message on Slack'); // false
```

## 26. Arguments
There is a function `num` that summarize all the items of an array:
```js
function sum(arr) {
  return arr.reduce(function(a, b) {
    return a + b;
  });
}

sum([1, 2, 3]); // 6
```  

Write a function `sumArgs()` that summarize all given arguments.  
*You shouldn't use the `sum` function.*
```js
function sumArgs() {
  // ...
}

sumArgs(1, 2, 3, 10, 100); // 116
sumArgs(); // 0
```

## 27. Timers
Write a simple timer for console. Timer should be able to start and stop himself. When timer starts, it will log time into console.
```js
var timer = new Timer();

timer.start();
// console.log: 1
// console.log: 2
// console.log: 3
// console.log: ...
timer.stop();
```

## 28. Removing properties of the object
Write a function to delete given property from the following object:
```js
var song = {
  title: 'Ghentleman Render 2',
  artist: 'Bjarki',
  year: 2016,
  isLiked: true
};

song.removeProperty('isLiked');
```

## 29. Object.prototype.map
Write an analog of `Array.prototype.map` for `Object`:
```js
var song = {
  title: 'Ghentleman Render 2',
  artist: 'Bjarki',
  year: 2016
};

song.map(function(key, value, index) {
  console.log(key, value, index) // 'title' 'Ghentleman Render 2' 0
});
```

```js
var oldInstance = {
  i0: 1,
  i1: 3,
  i2: 5,
  i5: 10
};

var newInstance = oldInstance.map(function(key, value, index) {
  return value * 2;
});

console.log(newInstance); // { i0: 2, i1: 6, i2: 10, i5: 20}
```

## 30. Prototype
Add to the constructor of Article:
- ability to count created articles;
- ability to get last created article date;
- method `getStats` to print number of created objects and date of the last created object.  
  
You can use static properties for this purpose.  
```js
function Article() {
  this.created = +new Date();
  // ...
}

new Article();
new Article();

Article.getStats(); // total: 2, last: 1477572867451

new Article();

Article.getStats(); // total: 3, last: 1477572890118
```

## 31. What's wrong with `this`?
Why execution of `(1)` and `(2)` in the following code work different than `(3)` and `(4)`?  
Explain the logic of `this` for these examples:
```js
var obj, method;

obj = {
  run: function() {
    console.log(this);
  }
};

obj.run(); // (1) object
(obj.run)(); // (2) object
(method = obj.run)(); // (3) undefined
(obj.run || obj.stop)(); // (4) undefined
```

## 32. Chains
There is a `Ladder` object:
```js
var ladder = {
  step: 0,
  up: function() {
    this.step++;
  },
  down: function() {
    this.step--;
  },
  showStep: function() {
    console.log(this.step);
  }
};
```
Currently, if you want to call several methods in a row, you will do something like this:
```js
ladder.up();
ladder.up();
ladder.down();
ladder.showStep(); // 1
```
Modify the code of the object to call methods in chain:
```js
ladder
  .up()
  .up()
  .up()
  .down()
  .showStep(); // 2
```

## 33. Sum
Write a function `sum` that works like: `sum(a)(b)` = `a + b`
```js
sum(1)(2); // 3
sum(300)(-100); // 200
```

## 34. Question methods
Fix error in the code below. And explain why there is an error.
```js
var user = {
  login: 'Nick',
  password: '12345',

  success: function() {
    console.log(this.login, 'you were successfully logged in');
  },

  fail: function() {
    console.log(this.login, 'there is a problem with logging you in');
  },

  checkPassword: function() {
    ask("Enter your password", this.password, this.success, this.fail);
  }
};


function ask(question, answer, ok, fail) {
  var result = prompt(question, '');

  if (result.toLowerCase() === answer.toLowerCase()) {
    ok();
  } else {
    fail();
  }
}

user.checkPassword();
```

## 35. [String Buffer](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuffer.html)
Write a String Buffer realization for JavaScript.
```js
var buffer = makeBuffer();

buffer('closures ');
buffer('are ');
buffer('cool!');

buffer(); // 'closures are cool!'
```

## 36. Sorting objects by field
We have the array of an objects:
```js
var users = [{
  name: "John",
  age: 20
}, {
  name: "Phill",
  age: 25
}, {
  name: "Michael",
  age: 18
}];
```
Usually we sort it like this:
```js
// by `name` property
users.sort(function(a, b) {
  return a.name > b.name ? 1 : -1;
}); // John, Michael, Phill

// by `age` property
users.sort(function(a, b) {
  return a.age > b.age ? 1 : -1;
}); // Michael, John, Phill
```
We want to transfer the duties of sorting by certain field to the another function.
```js
users.sort(byField('name'));
users.forEach(function(user) {
  console.log(user.name);
}); // John, Michael, Phill

users.sort(byField('age'));
users.forEach(function(user) {
  console.log(user.name);
}); // Michael, John, Phill
```
Please realize the function `byField(field)`.  

## 37. Army
Following code creates an array of functions `shooter`. By the idea each shooter should print his serial number on execution.  
But there is an error. Fix this error and explain why the following code doesn't work properly:
```js
function makeArmy() {

  var shooters = [];

  for (var i = 0; i < 10; i++) {
    var shooter = function() {
      console.log(i); // console.log it's serial number
    };

    shooters.push(shooter);
  }

  return shooters;
}

var army = makeArmy();

army[0](); // 10
army[5](); // 10
// ... all shooters print 10 instead of their serial number
```

## 38. Nesting protos
There are some objects:
```js
var head = {
  glasses: 1
};

var table = {
  pen: 3
};

var bed = {
  sheet: 1,
  pillow: 2
};

var pockets = {
  money: 2000
};
```

Make all `__proto__`'s be nested in the following sequence: `pockets -> bed -> table -> head`.  
So when you are getting `pockets.pen` it's equals to `3`, `bed.glasses` equals to `1`, but `table.money` is `undefined`.

## 39. Alien Prototype
Let's imagine we have an object `obj`, that was created by some constructor. We don't know exactly what is the kind of constructor, but we want to create another object using this constructor.

Will it work? Why? Provide examples where it will work and where it won't.
```js
var obj2 = new obj.constructor();
```

## 40. Defer Math
We have the function `f`:
```js
function f(a, b) {
  console.log(a + b);
}
```
Make the following code work properly with the function `f`:
```js
// f.defer(ms)(a, b);
f.defer(1000)(1, 2); // will log 3 in 1000 milliseconds
f.defer(500)(15, 15); // will log 30 in 500 milliseconds
```

_... to be continued_