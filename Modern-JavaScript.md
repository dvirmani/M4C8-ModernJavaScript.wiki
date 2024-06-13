# JavaScript: A Comprehensive Guide

## What type of loops are there in JS? <a name="section-1"></a>
Loops in JavaScript allows us to execute a block of code multiple times. JavaScript provides several types of loops to handle different scenarios. This guide will cover the most common loops in JavaScript, including their syntax, use cases, and examples.

### 1. `for` Loop

The `for` loop is one of the most common loops in JavaScript. It is used when you know in advance how many times you want to execute a statement or a block of statements. It consists of three parts:

- Initialization: Executed once before the loop starts.
- Condition: Checked before each iteration. If true, the loop continues. If false, the loop stops.
- Increment/Decrement: Executed after each iteration.

The Syntax is as follows: 

```javascript

for (initialization; condition; increment) {
  // Code to be executed
}
```


 For example, 
```javascript

for (let i = 0; i < 5; i++) {
  console.log("Iteration number " + i);
}
```
Output
```
Iteration number 0
Iteration number 1
Iteration number 2
Iteration number 3
Iteration number 4
```

The `for` loop can used to iterate over arrays or collections or for running a fixed number of iterations. 

### 2. `for` `in` Loop
The `for` `in` statement is used for iterating over the properties of an object. It allows to Access the keys and values of an object.

Syntax
```javascript
for (variable in object) {
  // Code to be executed
}
```

Example

```javascript
const car = {model: "Polo", brand: "Volkswagen", make: 2024};
for (let property in car) {
  console.log(property + ": " + car[property]);
}
```
Output

```
model: Polo
brand: Volkswagen
make: 2024
```
Here the, `for` `in` loop iterates over a `car` object. Each iteration returns a key `property`, the key is used to access the value of the key
via car[property]. 
The `for` `in` loop can also be used to iterate over an array. For example:

```javascript
const cars = ['Polo','Golf', 'Passat', 'Beetle'];
for (car in cars) {
  console.log(cars[car]);
}
```
Output

```
Polo
Golf
Passat
Beetle
```
Here, the `for` `in` loop iterates over each element of the `car` array and prints them without the need for explicitly declaring the initialization,condition or the increment.

There is another option to execute the same task using the forEach loop. The syntanx is as follows: 

```javascript
cars.forEach(function(element) {
console.log(element);
});
```
Output

```
Polo
Golf
Passat
Beetle
```
A traditional for loop for the same task will look as follows:
```javascript
for (var i = 0; i < cars.length; i++) {
  console.log(cars[i]);
}
```

### 3. `for` `of` Loop
The `for` `of` loop is used to iterate over iterable objects (including arrays, strings, maps, sets, etc.). It iterates over the values of an iterable.

Syntax
```javascript
for (variable of iterable) {
  // Code to be executed
}
```
Example

```javascript
const array = [1, 2, 3, 4, 5];
for (let value of array) {
  console.log(value);
}
```
Output

```
1
2
3
4
5
``` 

### 4. `while` Loop

The `while` loop executes a block of code as long as the specified condition is true. It is useful when the number of iterations is not known in advance.

Syntax
```javascript
while (condition) {
  // Code to be executed
}
```



Example

```javascript
Copy code
let i = 0;
while (i < 5) {
  console.log("Iteration number " + i);
  i++;
}
```
Output

```
Iteration number 0
Iteration number 1
Iteration number 2
Iteration number 3
Iteration number 4
```
A `while` loop can be used for example to Read data until the end of a file or to wait for a condition to become true.
#### 5. `do` `while` Loop
The `do` `while` loop is similar to the `while` loop, but it guarantees that the block of code is executed at least once before the condition is tested, then it will repeat the loop as long as the condition is true.

Syntax

```javascript
do {
  // Code to be executed
} while (condition);
```


Example

```javascript
let i = 0;
do {
  console.log("Iteration number " + i);
  i++;
} while (i < 5);
```

Output

```
Iteration number 0
Iteration number 1
Iteration number 2
Iteration number 3
Iteration number 4
```
In summary, JavaScript provides several looping mechanisms, each suited to different tasks:

- `for` loop: Best for iterating a fixed number of times.
- `while` loop: Ideal when the number of iterations is not predetermined.
- `do` `while` loop: Ensures the loop runs at least once before checking the condition.
- `for` `in` loop: Used for iterating over object properties.
`for` `of` loop: Perfect for iterating over iterable objects like arrays.

Best Practices:
Avoid using  the `for` `in` to iterate over arrays, as it can lead to unexpected results if the array is extended.
Prefer `for` `of` for arrays and other iterable objects to ensure clean and straightforward code.

#### `break` and `continue` statement in Javascript

The `continue` and `break` statements in JavaScript are essential for controlling the flow of loops.

##### `break` Statement
The `break` statement is used to terminate the loop immediately, skipping any code that follows it and exiting the loop.

Example

```javaScript

for (let i = 0; i < 10; i++) {
  if (i === 5) {
    break; // Exits the loop when i is 5
  }
  console.log(i);
}
```
Output
```
0
1
2
3
4
```


A `break` statement is used whenever you need to stop the loop based on a condition, such as finding a specific value or an error occurs.

##### `continue` Statement
The `continue` statement skips the current iteration of the loop and continues with the next one.


```javaScript

for (let i = 0; i < 10; i++) {
  if (i === 5) {
    continue;
  }
  console.log(i);
}
```
Output
```
0
1
2
3
4
6
7
8
9
```
In the example, the loop will only skip the step where i = 5. 
The `continue` statement can be used to skip over certain values or conditions within your loop, allowing the loop to run for the remaining iterations.

## What are the differences between const, let and var? <a name="section-2"></a>
In JavaScript, `const`, `let`, and `var` are keywords used to declare variables, but they have different characteristics and behaviors. Understanding these differences is crucial for writing efficient and bug-free code. A variable in JavaScript can be defined as follows:

```javascript
var num = 2;
let str = "Hello"
const person = {firstName:"John", lastName:"Doe"};

console.log(num);
console.log(str);
console.log(person.firstName);
```

Output
```
2
"Hello"
"John"
```

#### `var` and `let` keywords

`var` is the oldest way to declare a variable in JavaScript.  It is used to declare a variable that can be reassigned.For example, 
```javascript
var myVariable = 'initial value';
myVariable = 'new value';
console.log(myVariable); 
```
Output
```
"new value"
```
 The `let` keyword is almost the same as `var`. Both declares a variable but in a slightly different, `var` is the “old-school” way. For most modern ways `let` should be used for variable declaration. just like `var`, `let` can be used to declare a single or multiple variables at the same time. For example, 
 ```javascript
 let user = 'John', age = 25, message = 'Hello';
let lastName = 'Doe'
console.log(user + ' ' + lastName + ', ' + age + ', ' + message)
 ```
 Output
 ```
 "John Doe, 25, Hello"
 ```
 Most of the time we can replace `let` by `var` or vice-versa and expect things to . But internally `var` is a very different beast. Lets look at some key differences between `let` and `var`.
 1. `var` has no block scope 
 
    Variables, declared with var, are either function-scoped or global-scoped. They are visible through blocks. For example in the screenshot below it is evident that `var` ignores code blocks, we’ve got a global variable `test`.

    ![var-scope](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-4.png)

    If we used `let test` instead of `var test`, then the variable would only be visible inside the `if` loop:

    ![let-scope](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-5.png)

    The same thing is true for loops, `var` cannot be block- or loop-local. If a code block is inside a function, then `var` becomes a function-level variable, an example is shown in the screenshot:
    
    ![var-scope](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-2.png)

2. `var` tolerates redeclarations
If we declare the same variable with `let` twice in the same scope, that’s an error:

    ![let-redeclaration](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-6.png)

    With `var`, we can redeclare a variable any number of times. If we use `var` with an already-declared variable, it’s just ignored:

    ![var-redeclaration](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-7.png)

    In princple, A variable should be declared only once. A repeated declaration of the same variable should lead to an error as is th case when using `let`.






3. `var` declarations are processed at function start (script start for globals), such that the following code blocks result in the same output 
    ```javascript
    function sayHi() {
      phrase = "Hello";

      console.log(phrase);

      var phrase;
    }
    sayHi(); // Output: "Hello"

    function sayHi() {
      var phrase;

      phrase = "Hello";

      console.log(phrase);
    }
    sayHi(); // Output: "Hello"
    ```
 To summarize, `var` is  function-scoped whereas `let` is block-scoped.  Variables declared with `var` are hoisted to the top of their scope and initialized with undefined, whereas variables declared with `let` are hoisted but not initialized. Variables defined using `var` can be re-declared within the same scope, whereas the ones declared by `let` cannot be re-declared within the same scope but can be updated.



#### `const` Keyword

To declare a constant (unchanging) variable, use `const` instead of `let`. Variables declared with `const` cannot be re-declared or updated. They must be initialized at the time of declaration. For example:
```javascript
const myBirthday = '18.04.1680';
```
Variables declared using `const `are called “constants”. They cannot be reassigned. An attempt to do so would cause an error:

![const-redeclaration](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-8.png)

Just like `let`, `const` is also block-scoped and variables declared with `const` are hoisted but not initialized. Variables defined using `const` cannot be re-declared or updated within the same scope.

To uderstand the difference between the variable scope lets look at the example in the screaanshot : 
![var-let-const-comparison](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-9.png)
As can be seen neither,  `let` or `const` variables are accessible outside the `if` block.

#### Best Practices
Use `const `by Default: For variables that should not be reassigned. This helps prevent accidental reassignments and bugs.
Use `let` for Variables that Change: When you need to reassign values, use `let`.
Avoid `var`: Unless necessary for legacy code, prefer `let` and `const` for their block-scoping and reduced potential for errors.

## What is an arrow function?<a name="section-3"></a>

Arrow functions are a concise way to write function expressions as they offer a shorter syntax compared to traditional function expressions making the code cleaner and easier to read.
It’s called arrow functions because it looks like this:

```javaScript
let func = (arg1, arg2, ..., argN) => expression;
```
This creates a function `func` that accepts arguments `arg1..argN`,  then evaluates the expression on the right side with their use and returns its result.

In other words, it’s the shorter version of:
```javascript
let func = function(arg1, arg2, ..., argN) {
  return expression;
};
```
Let's look at an example
```javascript
let sum = (a, b) => a + b; 
console.log( sum(1, 2) ); // Output: 3
```
This arrow function is a shorter form of:

```javascript
let sum = function(a, b) {
  return a + b;
};
console.log( sum(1, 2) ); // Output: 3
```
As you can see, (a, b) => a + b means a function that accepts two arguments named a and b. Upon the execution, it evaluates the expression a + b and returns the result.

If we have only one argument, then parentheses around parameters can be omitted, making that even shorter. For example:

```javascript
let double = n => n * 2;
console.log( double(3) ); // 6
```
If there are no arguments, parentheses are empty, but they still must be present:

```javascript
let sayHi = () => console.log("Hello!");

sayHi();
```
Arrow functions can be used in the same way as Function Expressions. For instance, to dynamically create a function:

```javascript
let age = prompt("What is your age?", 18);

let welcome = (age < 18) ?
  () => console.log('Hello!') :
  () => console.log("Greetings!");

welcome();
```
Arrow functions may appear unfamiliar and not very readable at first, but that quickly changes as the eyes get used to the structure. They are very convenient for simple one-line actions, when we’re just too lazy to write many words.

#### Multiline arrow functions
The arrow functions that we’ve seen so far were very simple. They took arguments from the left of `=>`, evaluated and returned the right-side expression with them.

Sometimes we need a more complex function, with multiple expressions and statements. In that case, we can enclose them in curly braces. The major difference is that curly braces require a return within them to return a value (just like a regular function does). For example: 

```javascript
let sum = (a, b) => {  // the curly brace opens a multiline function
  let result = a + b;
  return result; // if we use curly braces, then we need an explicit "return"
};

console.log( sum(1, 2) ); // 3
```
#### `this` in Arrow Functions
Arrow functions do not have their own `this` context but inherit it from the enclosing execution context. This is particularly useful when dealing with event handlers and callbacks. for example:

```javascript
class Button {
  constructor(value) {
    this.value = value;
  }
  click() {
    setTimeout(() => {
      console.log(this.value);
    }, 2000);
  }
}

const button = new Button('hello');
button.click(); // Output: hello (after 2 second)
```
In the above example, `this.value` inside the arrow function correctly refers to the button instance because `this` is lexically bound to the Button class.

In Summary, arrow functions should be used for 
- Conciseness, as they allow for writing shorter code.
- `this` behavior: In arrow functions, the `this` keyword always represents the object that defined the arrow function, which is different from traditional functions where `this` can vary based on the context in which the function is called.
- Implied return: If the function body consists of a single expression, an arrow function implicitly returns the value of that expression without needing the return keyword.

Arrow functions are particularly useful in the following situations:
- One-Line Functions: Arrow functions are ideal for creating small, one-line functions that perform a simple operation.
- Event Handlers: Arrow functions can be used as event handlers, making them a good choice for handling events like button clicks or mouse movements.
- Functional programming: They fit well with the functional programming style due to their concise syntax.

## What is variable deconstruction?<a name="section-4"></a>

Variable deconstruction/destructuring is a powerful feature in JavaScript that allows you to unpack values from arrays or properties from objects into distinct variables. This feature simplifies the process of extracting specific data from complex data structures, making your code more readable and efficient. Lets look at some examples of variable deconstruction in JavaScript. 

#### Swapping variable values
You can swap the values of two variables using a deconstructing assignment:
```javascript
let userOne = 'John';
let userTwo = 'Kris';
[userOne, userTwo] = [userTwo, userOne];

console.log(`
Player One: ${userOne}
Player Two: ${userTwo}
`);
```
Output
```
"
Player One: Kris
Player Two: John
"
```
#### Array Deconstruction
This is a very powerful tool as it is an efficient way of grabbing elements from an array and assigning them to variables. For example:
```javascript
let numbers = [1, 2, 3, 4, 5];
let [one, two, ...remainder] = numbers;
console.log(one); 
console.log(two); 
console.log(remainder); 
```
Output
```
1
2
// [object Array] (3)
[3,4,5]
```

#### Object Deconstruction
```javascript
let user = {
  name:'John',
  id: 42,
  isVerified: true,
};
let { name, id, isVerified } = user;
console.log(name);
console.log(id); 
console.log(isVerified); 
```
Output
```
"John"
42
true
```
#### Deconstructing with Default Values
```javascript
let user = {
  username: "John",
  status: "away"
}

function loginEvent() {
  user.status = "active";
  return `${user.username} is ${user.status} `;
}
console.log(loginEvent());
```
Output
```
"John is active "
```
This is incredibly important because if you didn't have a type of default setting like this. One would have to set up all kinds of nested conditionals to check whether a value is present or not and then reassign the new value to the variable. This becomes a challenging task especially if you had a large number of keys and attributes. But with this type of syntax you can simply pass and what you want the default to be just in case of the value and that key is not found inside of the object. 

In summary, deconstruction is a powerful feature in JavaScript that can greatly simplify the way you assign and use variables from objects and arrays. It is especially useful in modern JavaScript frameworks and libraries, where the handling of numerous parameters and settings is common. 


## What does the spread operator do in JS? <a name="section-5"></a>
The spread operator, denoted by three dots `...`, is a versatile and powerful feature in JavaScript that allows you to expand iterables (like arrays) into individual elements, and also to combine multiple objects into one.
The syntax for using the spread operator is as follows:
```javascript
let myFunction(...iterableObj);
let newArray = [...iterable];
let newObject = {...object};
```
The spread operator can be used in various scenarios:
1. Concatenating Arrays: You can use the spread operator to concatenate arrays by spreading the elements of one array into another. For example: 
    ```javascript
    const arr1 = [1, 2, 3];
    const arr2 = [4, 5, 6];

    const concatenatedArr = [...arr1, ...arr2];
    console.log(concatenatedArr); 
    ```
    Output:
    ```
    [1, 2, 3, 4, 5, 6]
    ```
2. Expanding Arrays into Arguments:  The spread operator is useful for passing elements of an array as separate arguments to a function:
    ```javascript
    function sum(a, b, c) {
      return a + b + c;
    }

    const numbers = [1, 2, 3];
    const result = sum(...numbers);
    console.log(result); // Output: 6
    ```

3. Cloning Arrays and Objects: You can use the spread operator to create shallow copies of arrays and objects:
    ```javascript
    // Cloning an array
    const originalArray = [1, 2, 3];
    const clonedArray = [...originalArray];

    // Cloning an object
    const originalObject = { name: 'John', age: 30 };
    const clonedObject = { ...originalObject };
    ```
4. Merging Objects: The spread operator allows you to merge objects by spreading the properties of one object into another:
    ```javascript
    const user1 = { name: 'John', age: 30 };
    const user2 = { email: 'john@example.com', city: 'New York' };

    const mergedUser = { ...user1, ...user2 };
    console.log(mergedUser);
    ```
    Output:
    ```
    { name: 'John', age: 30, email: 'john@example.com', city: 'New York' }
    ```
5. Spreading Strings into Arrays: You can use the spread operator to spread the characters of a string into an array:
    ```javascript
    const message = 'Hello';
    const charArray = [...message];
    console.log(charArray); 
    ```
    Output: 
    ```
    ['H', 'e', 'l', 'l', 'o']
    ```
To conclude, The spread operator is a versatile and powerful feature in JavaScript that simplifies various operations, such as concatenating arrays, spreading elements as function arguments, cloning arrays and objects, merging objects, and spreading strings into arrays.
By using the spread operator, you can write more concise, readable, and efficient code, making it an essential tool for any JavaScript developer.


## What is object-oriented programming? <a name="section-6"></a>
Object-Oriented Programming (OOP) is a programming focuses on creating objects that contain both data (properties) and code (methods). OOP helps in structuring complex code. It provides a clear modular structure for programs which makes it good for defining abstract data types where implementation details are hidden and the unit has a clearly defined interface. In JavaScript, while it doesn't have classes in the traditional sense like other OOP languages, it still supports many OOP concepts through the use of objects, prototypes, and constructors.
The main concepts of OOP in JavaScript are as follows:
1. Objects: An object is a collection of related data and/or functionality. In JavaScript, almost everything is an object.
2. Classes: A class is a blueprint for creating objects. A class is simply a list of definitions that say exactly how the class should behave. It will list out attributes so it can describe what the class is supposed to do and the behavior it's going to have. In JavaScript, we use constructor functions or classes to create objects.
3. Encapsulation: The bundling of data, along with the methods that operate on that data, into a single unit or class.
4. Abstraction: The concept of hiding the complex reality while exposing only the necessary parts. It helps in reducing programming complexity and effort.
5. Inheritance: A mechanism where you can to derive a class from another class for a hierarchy of classes that share a set of attributes and methods.
6. Polymorphism: The ability to present the same interface for differing underlying data types.

#### Objects
An object is a collection of related data and/or functionality. In JavaScript, almost everything is an object. We can create objects using object literals, constructor functions, or classes. For example, 
```javascript
// Object literal
const person = {
  name: "John Doe",
  age: 30,
  greet: function() {
    console.log(`Hello, my name is ${this.name}`);
  }
};

person.greet(); // Output: Hello, my name is John Doe
```
#### Classes and Instances
In JavaScript, a class is defined with the class keyword:
```javascript
class Car {
  constructor(brand) {
    this.carname = brand;
  }
  present() {
    return 'I have a ' + this.carname;
  }
}

// To create an instance of a class:
let myCar = new Car("Ford");
```
The `constructor()` method is a special method for creating and initializing an object created with a class. The constructor method is called automatically when a new object is created.
The example above creates a `class` named `Car`. The `class` has one initial property: `brand`. Once you have a `class`, you can use the `class` to create objects (`myCar`) in the example.
#### Inheritance
JavaScript uses the `extends` keyword to implement inheritance between classes. Lets look at an example: 
```javascript
class Person {
  name;

  constructor(name) {
    this.name = name;
  }

  introduceSelf() {
    console.log(`Hi! I'm ${this.name}`);
  }
}

const giles = new Person("Giles");

giles.introduceSelf(); // Output: Hi! I'm Giles

class Professor extends Person {
  teaches;

  constructor(name, teaches) {
    super(name);
    this.teaches = teaches;
  }

  introduceSelf() {
    console.log(
      `My name is ${this.name}, and I will be your ${this.teaches} professor.`,
    );
  }

  grade(paper) {
    const grade = Math.floor(Math.random() * (5 - 1) + 1);
    console.log(grade);
  }
}
const walsh = new Professor("Walsh", "Psychology");
walsh.introduceSelf(); // Output: 'My name is Walsh, and I will be your Psychology professor'

walsh.grade("my paper"); //Output: 2
```
We use the `extends` keyword to say that this class inherits from another class. The `Professor` `class` adds a new property `teaches`, so we declare that. Since we want to set `teaches` when a new `Professor` is created, we define a `constructor`, which takes the `name` and `teaches` as arguments. The first thing this `constructor` does is call the superclass `constructor` using `super()`, passing up the name parameter. The superclass constructor takes care of setting `name`. After that, the `Professor` constructor sets the `teaches` property. We've also overridden the `introduceSelf() `method from the superclass, and added a new method `grade()`, to grade a paper (our professor isn't very good, and just assigns random grades to papers).

#### Encapsulation
 In JavaScript, we can achieve encapsulation using closures and the `this` keyword. Lets look at an example: 
 ```javascript
 function Car(brand) {
  let cName = brand;
  this.getCarName = function() {
    return cName;
  };
}

let myCar = new Car("Ford");
 ```
 In this example, `cName` is a private variable that holds the value of `brand`. The `getCarName` method is publicly accessible and provides a way to get the value of `cName`. This method  has access to the `cName` variable even after the `Car` function has been executed. This is because in JavaScript, functions create a scope, and closures have access to all variables within their scope chain. The key point here is that the `cName` variable is not accessible from outside the `Car` function, which means it’s encapsulated within the `Car` object. The only way to interact with `cName` is through the `getCarName` method, which is exposed publicly.

#### Polymorphism
Polymorphism in JavaScript is mostly achieved through method overriding:
```javascript
class Animal {
  speak() {
    return "This animal speaks";
  }
}

class Dog extends Animal {
  speak() {
    return "This dog barks";
  }
}

let pet = new Dog();
pet.speak(); //Output:  This dog barks

```
In the example above, you have a base `class` called `Animal` with a method `speak()` that returns a generic string “This animal speaks” and you have a derived `class` called `Dog` that extends the `Animal` class. The `Dog` class provides its own implementation of the `speak()` method, returning “This dog barks” instead. When you create an instance of `Dog` and call `speak()`, the method from the `Dog` class is used, not the one from `Animal`. This is because the `Dog` class has overridden the `speak()` method. Polymorphism allows `Dog` objects to be treated as `Animal` objects but still behave like `Dog` objects when it comes to their behavior. This is useful in many scenarios, such as when you have a collection of `Animal` objects but each might be a different subclass (Dog, Cat, etc.), and you want each to speak in its own way when iterated over and the `speak()` method is called.

## What is a promise in JS? <a name="section-7"></a>
Promises in JavaScript are a tool for handling asynchronous operations, which are operations that take some time to complete, such as network requests or database queries. They allow you to write code that assumes a value will be available at some point in the future, without stopping the entire program to wait for that value. Promises are primarily used for 
- Handling asynchronous Operations like reading files, network requests, or any task that takes time to complete.
- Chaining: Promises can be chained, making it easier to write sequences of asynchronous operations that depend on each other.
- Error Handling: They provide a better way to handle errors compared to traditional callback functions.
The syntax for creating a promise in JavaScript is as follows:
```javascript
let promise = new Promise(function(resolve, reject) {
    // Code that takes some time to complete
    if (condition) {
        resolve(value); // Resolve the promise with the value
    } else {
        reject(error); // Reject the promise with the error
    }
});
```
Here is an example of a promise that resolves with a value:
```javascript
let promise = new Promise(function(resolve, reject) {
    setTimeout(function() {
        resolve("I have arrived as promised!!");
    }, 3000);
});

promise.then(function(value) {
    console.log(value);
});
```
In this example, the promise is created using the `Promise` constructor. The `setTimeout function is used to simulate an asynchronous operation that takes 3 seconds to complete. When the operation is complete, the resolve function is called with the value "I have arrived as promised!!"
A promise can be in one of three states:
- Pending: The promise is still pending, meaning it has not been resolved or rejected. (see image below)
- Fulfilled: The promise has been resolved with a value. (see image below)
- Rejected: The promise has been rejected with an error.


![promise-states](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-10.png)

#### Promise Methods
Promises support several methods that allow you to handle the different states of a promise. For example: 
- `then()`: This method is used to handle the fulfillment of a promise. It takes two arguments: a callback for success and another for failure.
- `catch()`: This method is used to handle the rejection of a promise. It takes a callback for error handling. 
For example:
```javascript
const questionsPromise = fetch("https://opentdb.com/api.php?amount=10")
// console.log('After fetch call');
console.log(questionsPromise);
// console.log('After program has run');

questionsPromise
  .then(data => data.json())
  .then(data => {
        data.results.forEach((item) => {
          console.log(item.category);
        });
  })
  .catch((err) => {
    console.log(err);
});
```
Here a promise is used to display the category of the question accesed from a database containing quiz questions. If the promise is met then the following output will be shown
```
"Entertainment: Music"
"Entertainment: Video Games"
"Entertainment: Video Games"
"Entertainment: Comics"
"Entertainment: Video Games"
"Sports"
"Vehicles"
"Science &amp; Nature"
"Vehicles"
"Entertainment: Video Games"
```
For example if the database is not available then the promise fails and an error will be displayed as in the screenshot below.
![failed-promise](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-11.png)

## What do async and await do for us? <a name="section-8"></a>
`async` and `await` are two keywords in JavaScript that simplify the process of handling asynchronous code, such as making network requests or performing tasks that take time to complete.  They help make asynchronous code easier to read and maintain by allowing you to write asynchronous code that looks and feels like synchronous code.
##### The `async` Keyword
The `async` keyword is used to declare an asynchronous function, which returns a `Promise`. When you mark a function as `async`, it wraps the returned value in a `Promise`. 
##### The `await` Keyword
The `await` keyword is used inside an `async` function to pause the execution until the `Promise` is resolved or rejected. It can only be used within an `async` function.
The syntax of an `async`  and `await` functions is as follows: 

```javascript
async function myFunction() {
    try {
        const result = await myAsyncOperation();
        console.log(result);
    } catch (error) {
        console.error(error);
    }
}
```
Here's a step-by-step explanation of how `async` and `await` work:
- `async` function: The `async` keyword is used to declare an asynchronous function. This function returns a `Promise`.
- `await`: The `await` keyword is used inside the `async` function to wait for the `Promise` returned by `myAsyncOperation()` to resolve.
- `Promise` Resolution: When `myAsyncOperation()` resolves, the value returned is assigned to the `result` variable.
- Error Handling: If `myAsyncOperation()` rejects, the error is caught by the `catch` block and handled accordingly.

Lets look at some examples of using `async` and `await` : 

##### If events need to happen in a sequential manner

```javascript
const login = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('User logged in...');
    }, 2000);
  });
}

const updateAccount = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('Updating last login...');
    }, 2000);
  });
}

// for processes to occur sequentially

async function loginActivities() {
  const returnedLogin = await login();
  console.log(returnedLogin);
  
  const returnedUpdateAccount = await updateAccount();
  console.log(returnedUpdateAccount);
}

loginActivities();
```
This example includes two functions, `login` and `updateAccount`, which simulate asynchronous processes using `setTimeout`. The `loginActivities` function uses `async` and `await` to execute these processes sequentially. When `loginActivities` is called, it executes the following steps:
- `login`: The `login` function is called, which creates a `Promise` that resolves after a 2-second delay. The function execution is paused until `login` resolves, at which point the result 'User logged in...' is stored in `returnedLogin`.
- `console.log`: The `console.log` statement is executed, printing the result of `login` to the console.

    Output:
    ```
    "User logged in..."
    ```
- `updateAccount`: The `updateAccount` function is called, which creates a `Promise` that resolves after a 2-second delay. The function execution is paused until `updateAccount` resolves, at which point the result 'Updating last login...' is stored in `returnedUpdateAccount`.
- `console.log`: The `console.log` statement is executed, printing the result of `updateAccount` to the console.

    Output:
    ```
   "Updating last login..."
    ```
This code demonstrates how `async` and await` can be used to manage asynchronous operations in a sequential manner, making the code easier to read and understand. 
`async`  and  `await` can be combined with closures to ensure that all processes have run, such that the Output is displayed simultaneously.  Closure is a function that can be wrapped inside a variable  this way the output will only be shown when both the processes are complete. For example lets modifiy the `loginActivities` function from the example shown above to accomplish this task:
```javascript
const login = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('User logged in...');
    }, 2000);
  });
}

const updateAccount = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve('Updating last login...');
    }, 2000);
  });
}

async function loginActivities(login, updateAccount) {
  const returnedLogin = await login;
  console.log(returnedLogin);
  
  const returnedUpdateAccount = await updateAccount;
  console.log(returnedUpdateAccount);
}

loginActivities(login(), updateAccount());
```
Output
```
"User logged in..."
"Updating last login..."
```
In this case the the Output will be displayed when the whole code has ran, roughly after a delay of 4 seconds. 
##### `async` and `await` for API calls
Lets take a look at an example which uses `async` and `await`to handle asynchronous operations, specifically for making an API request using the `fetch` function.
```javascript
async function queryApis() {
  try {
    const postsPromise = fetch('https://opentdb.com/api.php?amount=3');
    const posts = await postsPromise.then(res => res.json());
    console.log(posts);
  } catch(err) {
    console.log(err);
    console.log('There was an error with the API');
  }
}
queryApis();
``` 
Output
```
{
  "response_code": 0,
  "results": [
    {
      "type": "multiple",
      "difficulty": "medium",
      "category": "Entertainment: Video Games",
      "question": "Who created Agent 47 in the game series &quot;Hitman&quot;?",
      "correct_answer": "Dr. Otto Wolfgang Ort-Meyer",
      "incorrect_answers": [
        "Professor Hertz Amadeus Schneider",
        "Dr. Josef Mengele",
        "Professor Otto Rothwinkler"
      ]
    },
    {
      "type": "multiple",
      "difficulty": "medium",
      "category": "Entertainment: Music",
      "question": "What is the relationship between the band members of American rock band King of Leon?",
      "correct_answer": "Brothers &amp; cousins",
      "incorrect_answers": [
        "Childhood friends",
        "Former classmates",
        "Fraternity house members"
      ]
    },
    {
      "type": "multiple",
      "difficulty": "hard",
      "category": "Art",
      "question": "Albrecht D&uuml;rer&#039;s birthplace and place of death were in...",
      "correct_answer": "N&uuml;rnberg",
      "incorrect_answers": [
        "Augsburg",
        "Bamberg",
        "Berlin"
      ]
    }
  ]
}
```
When `queryApis` is called, it executes the following steps:
- The `fetch` function is called, making an API request to the specified URL.
- The function execution is paused using `await` until the `Promise` returned by `fetch` resolves.
- The resolved `Promise` is handled using the `then` method, where the response body is parsed as JSON.
- The function execution is paused again using `await` until the `Promise` returned by `res.json()` resolves.
- The parsed JSON data is stored in the `posts` variable.
- The `posts` object is logged to the console using `console.log`
If an error occurs during the asynchronous operation, the catch block is executed, logging the error object and a custom error message to the console as shown in the screenshot below: 

![await-async-error](https://github.com/dvirmani/M4C8-ModernJavaScript/blob/main/wiki_images/image-13.png)

This code demonstrates how async and await functions can be used to handle asynchronous operations, such as making API requests, in a more readable and manageable way compared to using traditional callback functions or Promise chains.