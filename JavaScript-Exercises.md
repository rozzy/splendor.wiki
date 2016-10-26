# Foreword
Tasks and exercises to check your knowledge of JavaScript.  
I guess it would be better to solve the tasks in a separate repository.
If an exercise contains a questions, explain your decision.


# Basics

## 1. Hello World  
Create a simple html-page with an alert with text "Hello World".  
    
## 2. Working with variables
1. Initialize two variables: `admin` and `name`    
2. Assign string `root` to the variable `admin`  
3. Copy the value from `admin` to the variable `name`  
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


_... to be continued_