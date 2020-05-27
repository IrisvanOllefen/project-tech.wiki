# Frontend - Research: Looping

## What are Loops?

Loops basically offer an easy way to quickly do something repeatedly. There are different loops that all work in different ways. I will be explaining them all below. There is something interesting to know beforehand though. There are two different types of loops. The first one is an _entry controlled loop_. This is a type of loop where the condition that will be used to test, will be tested before the loop body is entered. Examples of this type are the `for loop` and the `while loop`, which I'll tell more about later. The other type of loop is an _exit controlled loop_. In this type of loop, the test condition is only evaluated at the end of the loop body. That means that no matter what, the loop body will execute at least once, no matter if the test condition is true or false. An example of this type of loop is the `do...while loop`.

## Different types of loops

### `for loop`

The for loop gets repeated until there is a specified condition that evaluates to false. A for loop looks like the following:

``` javascript
for ([startExpression]; [condition]; [incrementExpression])
   statement
```

The for loop basically has five steps it goes through:
1. It initializes the startExpression, which is the variable that is being used.
2. It tests the condition before exiting the loop again. This must return a boolean value (true or false).
3. Once the condition is evaluated to true, there is a statement inside the loop body that will be executed.
4. Afterwards, it uses the increment or decrement that updates the variable for the next iteration.
5. If the condition becomes false, the loop will be terminated which mean the end of the loops cycle.

It is good to note that you should always use var in the loop, not let. This is because let should always be defines with scope brackets. 

### `do ... while loop`

This statement repeats until there is a condition specified that evaluates to false. The statement will always be executed once before the condition gets checked, like I explained earlier about the exit controlled loop.

``` javascript
do
   [statement]
while (condition);
```

### `while loop`

This one executes a statement as long as a specified condition gets evaluated to true, so in some ways, this looks slightly like a for loop.

``` javascript
while (condition)
   [statement];
```

This loop works quite easily. It first checks the condition, if that gets evaluated to true, whatever is in the body of the loop will get executed. Once the condition becomes false, the loop will be terminated.

### `for ... in loop`

This loop iterates a specified variable over all the enumerable properties inside of something else, like an object in the following example.

``` javascript
for (variable in object)
   statement
```

In every iteration, one property of the object gets assigned to the variable. This continues until there are no more properties to process.

### `for ... of loop`

This loop can iterate over other iterable objects like an `array` or `map`. It can invoke a custom iteration hook and do this with statements that will be executed for the value of each distinct property.

``` javascript
for (variable of object)
   statement
```

## Useable statements

### 'labeled' statement

There is also something such as a label. This provides a statement with an identifier that lets you refer to it at another place in your program. This can be quite convenient.

``` javascript
label :
   [statement]
```

### `break` statement

You can use this to terminate a loop, a switch or a conjunction with a labeled statement.

``` javascript
break;
break [label];
```

### `continue` statement

This statement can be used to restart several different types of loops like the `while` loop, the `do...while` loop, the `for` loop and also the `label` statement.

``` javascript
continue [label];
```

## Array Loops

You can also use multiple built-in array methods that can be used almost like loops, without actually sending the data inside an array to a for or while loop. These methods are attached to the `array.prototype` property. That means you can execute them directly from the array. Here are a couple of examples.

### `array.forEach`

With this method, you can execute a function for every item in the array. With every iteration step come three arguments. The value, index and object. This makes it quite similar to the for loop.

``` javascript
let family = ['mom', 'dad', 'sister', 'grandma', 'grandpa', 'cat'];
let print = function(item, index, object) {
   console.log(item);
}
family.forEach(print);
```

### `array.every`

It might look like the forEach method, but it is not the same. It will not run on every item in the array, if there is one item that does not evaluate to true, because of a specified condition.

``` javascript
let myNumbers = [10, 20, 30, 40, 50, 60, 70, 80, 90];
let myResult = myNumbers.every(value => value < 100);
result; // true
```

### `array.some`

This method looks like the example above, but it stops looping once it encounters a value that evaluates to true. It basically checks the first value to if it is true, and then stops and returns true because some of them are true.

``` javascript
let myNumbers = [10, 20, 30, 40, 50, 60, 70, 80, 90];
let condition = value => value < 20;
let some = myNumbers.some(condition) // true
```

### `array.filter`

This array contains all the original items of the array, except the ones that don't pass the given condition.

``` javascript
let myNumbers = [10, 20, 30, 40, 50, 60, 70, 80, 90];
let condition = value => value < 90;
let filtered = myNumbers.filter(condition);
console.log(filtered) // [10, 20, 30, 40, 50, 60, 70, 80]
```

### `array.map`

This method looks like the forEach method, but returns a copy of the array and lets it be modified. The original one does not change.

``` javascript
let myNumbers = [10, 20, 30, 40, 50, 60, 70, 80, 90];
let result = myNumbers.map(value => value = value + 10);
console.log(result); // [11, 21, 31, 41, 51, 61, 71, 81, 91];
```

## Sources used
MDN. (2020a, January 30). Loops and iteration. Retrieved May 27, 2020, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration                            
harsh.agarwal0. (2019, February 19). Loops in JavaScript. Retrieved May 27, 2020, from https://www.geeksforgeeks.org/loops-in-javascript/                            
JavaScript Teacher. (2019, July 2). The Complete Guide to Loops in JavaScript. Retrieved May 27, 2020, from https://www.freecodecamp.org/news/the-complete-guide-to-loops-in-javascript-f5e242921d8c/



