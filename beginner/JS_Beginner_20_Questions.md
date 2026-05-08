# JavaScript Beginner — 20 Questions & Answers

> A friendly, thorough guide for anyone just starting out with JavaScript. Every question is explained clearly with real examples, analogies, and practical tips.

---

## Question 1 — What is JavaScript and what is it used for?

### Question
What is JavaScript? How is it different from HTML and CSS? Where does it run?

### Answer

**JavaScript** is a programming language that makes web pages interactive and dynamic. It is the only programming language that runs natively in web browsers, which makes it uniquely powerful for building websites and web applications.

Think of a website like a house:
- **HTML** is the structure — the walls, floors, doors, and windows.
- **CSS** is the decoration — the paint, furniture, curtains, and lighting.
- **JavaScript** is the electricity — it makes things work: the lights turn on, the doors open, the TV plays.

Without JavaScript, a web page is static — it just sits there and displays content. With JavaScript, you can:
- Respond to button clicks and keyboard input
- Fetch data from a server without reloading the page
- Animate elements on screen
- Validate a form before it's submitted
- Build complete applications like Gmail, Google Maps, or Netflix

#### Where does JavaScript run?

**In the browser:** Every major browser (Chrome, Firefox, Safari, Edge) has a built-in JavaScript engine. Chrome uses **V8**, Firefox uses **SpiderMonkey**. The browser downloads your JavaScript file and executes it.

**On the server (Node.js):** In 2009, Node.js was created, allowing JavaScript to run on servers — outside of a browser. This means you can use the same language for both the front-end (what users see) and the back-end (databases, logic, APIs).

```html
<!-- A simple example of all three working together -->
<!DOCTYPE html>
<html>
  <head>
    <style>
      /* CSS — decoration */
      button { background: blue; color: white; padding: 10px; }
    </style>
  </head>
  <body>
    <!-- HTML — structure -->
    <button id="btn">Click me</button>
    <p id="message"></p>

    <script>
      // JavaScript — behaviour
      document.getElementById('btn').addEventListener('click', function() {
        document.getElementById('message').textContent = 'Hello, World!';
      });
    </script>
  </body>
</html>
```

---

## Question 2 — What are Variables? What is the difference between `var`, `let`, and `const`?

### Question
What is a variable? When should you use `var`, `let`, or `const`?

### Answer

A **variable** is a named container that stores a value. Think of it like a labelled box — you put something inside, and you can refer to it later by the label.

```js
let name = "Alice"; // the box is labelled 'name', it holds "Alice"
console.log(name);  // Alice
```

JavaScript has three ways to declare variables:

#### `var` — the old way (avoid it)

```js
var age = 25;
var age = 30; // re-declaring is allowed — confusing!
console.log(age); // 30
```

`var` is **function-scoped** and **hoisted** (moved to the top of its scope with value `undefined`). It allows re-declaration and has other quirky behaviours that cause bugs. Avoid it in modern code.

#### `let` — for values that will change

```js
let score = 0;
score = 10;  // reassignment — OK
score = 20;  // OK again
// let score = 30; // ERROR — cannot re-declare in same scope
```

`let` is **block-scoped** — it only exists within the `{}` block where it was declared. Use `let` when the value will change over time (a counter, a user's input, etc.).

#### `const` — for values that won't change

```js
const PI = 3.14159;
// PI = 3; // ERROR — cannot reassign a const

const user = { name: "Bob" };
user.name = "Alice"; // OK — you can modify the object's contents
// user = {};        // ERROR — cannot reassign the variable itself
```

`const` is also **block-scoped**. It prevents **reassignment** of the variable, but does NOT make objects or arrays immutable — you can still change their contents.

#### Simple rule:
- Default to `const` for everything
- Use `let` only when you know the value will be reassigned
- Never use `var`

---

## Question 3 — What are Data Types in JavaScript?

### Question
What types of data can JavaScript store? What is the difference between primitive and non-primitive types?

### Answer

JavaScript has **8 data types** — 7 primitive and 1 non-primitive.

#### Primitive types (stored by value):

```js
// 1. String — text in quotes
let name = "Alice";
let greeting = 'Hello';
let template = `Hi, ${name}`; // template literal

// 2. Number — integers and decimals (one type for both)
let age   = 25;
let price = 9.99;
let big   = 1e6; // 1,000,000

// 3. Boolean — true or false only
let isLoggedIn = true;
let hasError   = false;

// 4. Undefined — variable declared but not assigned
let x;
console.log(x); // undefined

// 5. Null — intentional absence of value
let selectedUser = null; // "nothing selected"

// 6. BigInt — very large integers (beyond Number's safe range)
let huge = 9007199254740991n;

// 7. Symbol — unique identifier (advanced, covered later)
let id = Symbol("id");
```

#### Non-primitive type:

```js
// Object — a collection of key-value pairs
let person = {
    name: "Bob",
    age: 30,
    isStudent: false
};

// Arrays are also objects
let colours = ["red", "green", "blue"];

// Functions are also objects
function greet() { return "Hello!"; }
```

#### Primitive vs Non-primitive — the key difference:

```js
// Primitives are copied by VALUE
let a = 10;
let b = a;
b = 20;
console.log(a); // 10 — unchanged, b got its own copy

// Objects are copied by REFERENCE
let obj1 = { x: 10 };
let obj2 = obj1;   // obj2 points to the SAME object
obj2.x = 20;
console.log(obj1.x); // 20 — obj1 also changed!
```

#### Checking types:

```js
typeof "hello"    // "string"
typeof 42         // "number"
typeof true       // "boolean"
typeof undefined  // "undefined"
typeof null       // "object" ← famous bug in JS
typeof {}         // "object"
typeof []         // "object"
typeof function(){} // "function"
```

---

## Question 4 — How do Operators work in JavaScript?

### Question
What are the main operators in JavaScript? Explain arithmetic, comparison, logical, and assignment operators.

### Answer

Operators are symbols that perform operations on values (called operands).

#### Arithmetic operators:

```js
let a = 10, b = 3;

a + b;  // 13 — addition
a - b;  // 7  — subtraction
a * b;  // 30 — multiplication
a / b;  // 3.333... — division
a % b;  // 1  — modulo (remainder after division)
a ** b; // 1000 — exponentiation (10 to the power of 3)

// Increment and decrement
let x = 5;
x++;    // x becomes 6 (post-increment: returns 5, then adds 1)
++x;    // x becomes 7 (pre-increment: adds 1 first, then returns 7)
x--;    // x becomes 6
```

#### Assignment operators:

```js
let n = 10;
n += 5;  // n = n + 5 → 15
n -= 3;  // n = n - 3 → 12
n *= 2;  // n = n * 2 → 24
n /= 4;  // n = n / 4 → 6
n %= 4;  // n = n % 4 → 2
n **= 3; // n = n ** 3 → 8
```

#### Comparison operators (return true or false):

```js
5 == "5"   // true  — loose equality (ignores type)
5 === "5"  // false — strict equality (checks type too)
5 != "5"   // false — loose not-equal
5 !== "5"  // true  — strict not-equal
5 > 3      // true
5 < 3      // false
5 >= 5     // true
5 <= 4     // false

// Always prefer === and !== to avoid type coercion surprises
```

#### Logical operators:

```js
// AND (&&) — true only if BOTH sides are true
true  && true  // true
true  && false // false
false && true  // false

// OR (||) — true if AT LEAST ONE side is true
true  || false // true
false || false // false

// NOT (!) — flips true to false, false to true
!true  // false
!false // true

// Short-circuit evaluation
let user = null;
let name = user && user.name; // if user is null, stop — name = null
let displayName = name || "Guest"; // if name is falsy, use "Guest"
```

#### Nullish coalescing (`??`) — only falls back on null/undefined:

```js
let value = null ?? "default";    // "default"
let value2 = 0 ?? "default";     // 0   (0 is not null/undefined)
let value3 = "" ?? "default";    // ""  (empty string is not null/undefined)
// Compare to || which falls back on ANY falsy:
let value4 = 0 || "default";     // "default" (0 is falsy)
```

---

## Question 5 — How do `if`, `else`, and `switch` statements work?

### Question
How do you make decisions in JavaScript? Explain conditional statements with examples.

### Answer

Conditional statements let your program make decisions and run different code depending on whether a condition is true or false.

#### `if` / `else if` / `else`:

```js
let score = 75;

if (score >= 90) {
    console.log("A — Excellent!");
} else if (score >= 80) {
    console.log("B — Good");
} else if (score >= 70) {
    console.log("C — Average");
} else if (score >= 60) {
    console.log("D — Below average");
} else {
    console.log("F — Fail");
}
// Output: "C — Average"
```

JavaScript evaluates conditions from top to bottom and runs the **first** block whose condition is true. All remaining blocks are skipped.

#### Ternary operator — a compact `if/else`:

```js
let age = 20;

// Syntax: condition ? valueIfTrue : valueIfFalse
let status = age >= 18 ? "adult" : "minor";
console.log(status); // "adult"

// Can be nested (but keep it readable)
let grade = score >= 90 ? "A" : score >= 80 ? "B" : score >= 70 ? "C" : "F";
```

#### `switch` — for multiple specific values:

```js
let day = "Monday";

switch (day) {
    case "Monday":
    case "Tuesday":
    case "Wednesday":
    case "Thursday":
    case "Friday":
        console.log("Weekday — time to work!");
        break; // IMPORTANT — without break, it "falls through" to the next case
    case "Saturday":
    case "Sunday":
        console.log("Weekend — time to rest!");
        break;
    default:
        console.log("Invalid day");
}
```

**Important:** Always include `break` at the end of each case unless you intentionally want fall-through. Without `break`, JavaScript continues executing the next case's code even if it doesn't match.

#### Truthy and Falsy values:

In JavaScript, any value can be used as a condition. These values are **falsy** (treated as `false`):
- `false`, `0`, `""` (empty string), `null`, `undefined`, `NaN`

Everything else is **truthy** (treated as `true`):

```js
if ("hello") console.log("truthy"); // runs — non-empty string is truthy
if (0)       console.log("truthy"); // does NOT run — 0 is falsy
if ([])      console.log("truthy"); // runs — empty array is truthy!
if ({})      console.log("truthy"); // runs — empty object is truthy!
```

---

## Question 6 — How do Loops work in JavaScript?

### Question
Explain `for`, `while`, `do...while`, `for...of`, and `for...in` loops with examples.

### Answer

Loops let you repeat a block of code multiple times without writing it over and over.

#### `for` loop — when you know how many times:

```js
// Basic structure: for (initialise; condition; update)
for (let i = 0; i < 5; i++) {
    console.log(i); // 0, 1, 2, 3, 4
}

// Looping through an array by index
const fruits = ["apple", "banana", "cherry"];
for (let i = 0; i < fruits.length; i++) {
    console.log(i, fruits[i]); // 0 apple, 1 banana, 2 cherry
}
```

#### `while` loop — when you don't know how many times:

```js
let attempts = 0;

while (attempts < 3) {
    console.log("Attempt:", attempts + 1);
    attempts++;
}
// Attempt: 1, Attempt: 2, Attempt: 3

// Common use: reading input until valid
let input = "";
while (input === "") {
    input = prompt("Enter your name:"); // keeps asking until answered
}
```

#### `do...while` — always runs at least once:

```js
let count = 10;

do {
    console.log("Count:", count);
    count++;
} while (count < 5);
// Output: "Count: 10" (runs once even though 10 < 5 is false)
```

#### `for...of` — loop over values of an iterable (arrays, strings):

```js
const colours = ["red", "green", "blue"];

for (const colour of colours) {
    console.log(colour); // red, green, blue
}

// Works on strings too
for (const char of "hello") {
    console.log(char); // h, e, l, l, o
}
```

#### `for...in` — loop over keys of an object:

```js
const person = { name: "Alice", age: 30, city: "London" };

for (const key in person) {
    console.log(key, ":", person[key]);
    // name : Alice
    // age  : 30
    // city : London
}
```

#### `break` and `continue`:

```js
// break — exit the loop entirely
for (let i = 0; i < 10; i++) {
    if (i === 5) break;
    console.log(i); // 0, 1, 2, 3, 4
}

// continue — skip this iteration, move to the next
for (let i = 0; i < 5; i++) {
    if (i === 2) continue;
    console.log(i); // 0, 1, 3, 4
}
```

---

## Question 7 — How do Functions work?

### Question
What is a function? What are parameters and return values? What is the difference between a function declaration, function expression, and arrow function?

### Answer

A **function** is a reusable block of code that performs a specific task. Instead of writing the same code multiple times, you write it once in a function and call it whenever you need it.

#### Function Declaration:

```js
function greet(name) {          // 'name' is a parameter
    return "Hello, " + name + "!"; // return sends a value back
}

let message = greet("Alice");   // "Alice" is the argument
console.log(message);           // "Hello, Alice!"

// Function declarations are hoisted — you can call them before they're defined
sayHi(); // works!
function sayHi() { console.log("Hi!"); }
```

#### Function Expression:

```js
const greet = function(name) {
    return "Hello, " + name + "!";
};

greet("Bob"); // "Hello, Bob!"

// Function expressions are NOT hoisted
// sayHello(); // ERROR — cannot call before definition
const sayHello = function() { console.log("Hello!"); };
```

#### Arrow Function (ES6+):

```js
// Standard form
const greet = (name) => {
    return "Hello, " + name + "!";
};

// Shorthand — single parameter, no parentheses needed
const greet = name => "Hello, " + name + "!";

// No parameters — empty parentheses required
const sayHi = () => "Hi!";

// Multiple parameters — parentheses required
const add = (a, b) => a + b;
add(3, 4); // 7
```

#### Default parameters:

```js
function greet(name = "stranger", greeting = "Hello") {
    return `${greeting}, ${name}!`;
}

greet();               // "Hello, stranger!"
greet("Alice");        // "Hello, Alice!"
greet("Bob", "Hi");    // "Hi, Bob!"
```

#### Rest parameters — collect multiple arguments:

```js
function sum(...numbers) { // ...numbers is an array of all arguments
    return numbers.reduce((total, n) => total + n, 0);
}

sum(1, 2, 3);       // 6
sum(1, 2, 3, 4, 5); // 15
```

#### Functions returning functions (higher-order functions):

```js
function multiplier(factor) {
    return function(number) {
        return number * factor;
    };
}

const double = multiplier(2);
const triple = multiplier(3);

double(5); // 10
triple(5); // 15
```

---

## Question 8 — What are Arrays and how do you use them?

### Question
What is an array? How do you create, access, modify, and iterate over arrays? What are the most useful array methods?

### Answer

An **array** is an ordered list of values. Think of it like a numbered shelf — each item has a position (index) starting from 0.

#### Creating and accessing arrays:

```js
const fruits = ["apple", "banana", "cherry", "date"];

fruits[0];  // "apple"   — first item (index 0)
fruits[2];  // "cherry"  — third item
fruits[-1]; // undefined — negative indices don't work in JS
fruits[fruits.length - 1]; // "date" — last item

fruits.length; // 4
```

#### Adding and removing items:

```js
const arr = [1, 2, 3];

arr.push(4);      // add to END    → [1, 2, 3, 4]
arr.pop();        // remove END    → [1, 2, 3]    returns 4
arr.unshift(0);   // add to START  → [0, 1, 2, 3]
arr.shift();      // remove START  → [1, 2, 3]    returns 0

// splice — add/remove at any position
arr.splice(1, 0, 99);   // at index 1, remove 0, insert 99 → [1, 99, 2, 3]
arr.splice(1, 1);       // at index 1, remove 1 item       → [1, 2, 3]
arr.splice(1, 1, 55);   // at index 1, remove 1, insert 55 → [1, 55, 3]
```

#### Essential array methods:

```js
const numbers = [1, 2, 3, 4, 5];

// map — transform each item, returns new array
numbers.map(n => n * 2);        // [2, 4, 6, 8, 10]

// filter — keep items that pass a test
numbers.filter(n => n % 2 === 0); // [2, 4]

// find — find first matching item
numbers.find(n => n > 3);        // 4

// findIndex — find index of first match
numbers.findIndex(n => n > 3);   // 3

// includes — check if a value exists
numbers.includes(3);             // true
numbers.includes(99);            // false

// indexOf — find position (returns -1 if not found)
numbers.indexOf(3);              // 2

// reduce — collapse to single value
numbers.reduce((sum, n) => sum + n, 0); // 15

// some — true if ANY item passes
numbers.some(n => n > 4);    // true

// every — true if ALL items pass
numbers.every(n => n > 0);   // true
numbers.every(n => n > 3);   // false

// flat — flatten nested arrays
[1, [2, [3, [4]]]].flat();      // [1, 2, [3, [4]]]
[1, [2, [3, [4]]]].flat(Infinity); // [1, 2, 3, 4]

// join — convert array to string
["a", "b", "c"].join("-"); // "a-b-c"

// slice — extract part of array (does not modify original)
numbers.slice(1, 3); // [2, 3] — from index 1 up to (not including) 3
```

#### Spreading and combining:

```js
const a = [1, 2, 3];
const b = [4, 5, 6];

const combined = [...a, ...b]; // [1, 2, 3, 4, 5, 6]
const copy     = [...a];       // [1, 2, 3] — shallow copy
```

---

## Question 9 — What are Objects and how do you use them?

### Question
What is a JavaScript object? How do you create, access, and modify objects? What is destructuring?

### Answer

An **object** is a collection of related data and behaviour stored as **key-value pairs**. Think of it like a contact card — name, phone number, email are all stored together under one label.

#### Creating and accessing objects:

```js
const person = {
    name: "Alice",
    age: 30,
    city: "London",
    isStudent: false
};

// Dot notation (preferred when key name is known)
person.name; // "Alice"
person.age;  // 30

// Bracket notation (use when key is dynamic or has special characters)
person["city"]; // "London"
const key = "age";
person[key]; // 30
```

#### Modifying objects:

```js
const car = { brand: "Toyota", year: 2020 };

car.colour = "red";    // add new property
car.year = 2022;       // update existing property
delete car.colour;     // remove a property

console.log(car); // { brand: "Toyota", year: 2022 }
```

#### Shorthand and methods:

```js
const name = "Alice";
const age  = 30;

// Shorthand: if key and variable have the same name
const person = { name, age }; // same as { name: name, age: age }

// Methods inside objects
const user = {
    name: "Bob",
    greet() {
        return `Hi, I'm ${this.name}`;
    }
};

user.greet(); // "Hi, I'm Bob"
```

#### Destructuring — extract values into variables:

```js
const person = { name: "Carol", age: 25, city: "Paris" };

// Without destructuring
const name = person.name;
const age  = person.age;

// With destructuring (cleaner)
const { name, age } = person;
console.log(name); // "Carol"
console.log(age);  // 25

// Rename while destructuring
const { name: fullName, age: years } = person;
console.log(fullName); // "Carol"
console.log(years);    // 25

// Default values
const { city = "Unknown", country = "Unknown" } = person;
console.log(city);    // "Paris" (exists in object)
console.log(country); // "Unknown" (not in object, uses default)
```

#### Array destructuring:

```js
const colours = ["red", "green", "blue"];

const [first, second, third] = colours;
console.log(first);  // "red"
console.log(second); // "green"

// Skip items with commas
const [, , last] = colours;
console.log(last); // "blue"

// Swap two variables
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a, b); // 2 1
```

#### Spread and Rest with objects:

```js
const defaults = { theme: "light", lang: "en", fontSize: 14 };
const userPrefs = { theme: "dark", fontSize: 16 };

// Merge objects — later properties override earlier ones
const settings = { ...defaults, ...userPrefs };
// { theme: "dark", lang: "en", fontSize: 16 }

// Copy an object
const copy = { ...defaults };
```

---

## Question 10 — What are Template Literals?

### Question
What are template literals? How do they differ from regular strings? What are their features?

### Answer

**Template literals** are strings enclosed in **backticks** (`` ` ``) instead of quotes. They solve common string problems cleanly and are one of the most useful modern JavaScript features.

#### String interpolation — embed expressions directly:

```js
const name = "Alice";
const age  = 30;

// Old way — messy concatenation
const old = "Hello, my name is " + name + " and I am " + age + " years old.";

// New way — template literal
const modern = `Hello, my name is ${name} and I am ${age} years old.`;

// Any expression works inside ${}
const a = 5, b = 3;
console.log(`${a} + ${b} = ${a + b}`);          // "5 + 3 = 8"
console.log(`${age >= 18 ? "adult" : "minor"}`); // "adult"
console.log(`PI is approximately ${Math.PI.toFixed(2)}`); // "PI is approximately 3.14"
```

#### Multi-line strings:

```js
// Old way — need \n for new lines
const old = "Line 1\nLine 2\nLine 3";

// New way — actual new lines in the string
const modern = `Line 1
Line 2
Line 3`;

// Very useful for HTML templates
const card = `
  <div class="card">
    <h2>${name}</h2>
    <p>Age: ${age}</p>
  </div>
`;
```

#### Expressions and function calls:

```js
const items = ["apple", "banana", "cherry"];

const list = `
  You have ${items.length} item${items.length !== 1 ? "s" : ""}:
  ${items.map(item => `- ${item}`).join("\n  ")}
`;

console.log(list);
// You have 3 items:
// - apple
// - banana
// - cherry
```

#### Nesting template literals:

```js
const isLoggedIn = true;
const username   = "Alice";

const header = `Welcome, ${isLoggedIn ? `${username}!` : "Guest"}`;
// "Welcome, Alice!"
```

---

## Question 11 — What is Scope in JavaScript?

### Question
What is scope? Explain global scope, local scope, and block scope with examples.

### Answer

**Scope** determines where in your code a variable can be accessed. If a variable is out of scope, it is invisible — accessing it will throw a `ReferenceError`.

#### Global Scope — accessible everywhere:

```js
const globalVar = "I am global";

function showGlobal() {
    console.log(globalVar); // accessible inside functions
}

showGlobal();            // "I am global"
console.log(globalVar);  // "I am global"
```

Variables declared outside any function or block are in the **global scope**. Avoid creating too many global variables — they can clash with other scripts and are hard to track.

#### Function (Local) Scope — only inside the function:

```js
function makeCounter() {
    let count = 0; // local to makeCounter
    count++;
    console.log(count);
}

makeCounter(); // 1
makeCounter(); // 1 (count starts fresh each call)

// console.log(count); // ReferenceError — count doesn't exist here
```

Each function call creates a **new scope**. Variables inside don't leak out.

#### Block Scope — only inside `{}` with `let`/`const`:

```js
if (true) {
    let blockScoped = "I live here";
    const alsoBlock = "Me too";
    var notBlock    = "I escape!"; // var ignores block scope
}

// console.log(blockScoped); // ReferenceError
// console.log(alsoBlock);   // ReferenceError
console.log(notBlock);        // "I escape!" — var leaks out of blocks!
```

This is why `var` causes bugs and `let`/`const` don't — they respect block boundaries.

#### Nested scopes — inner can see outer, outer cannot see inner:

```js
const outer = "I am outer";

function middle() {
    const mid = "I am middle";

    function inner() {
        const inside = "I am inner";
        console.log(outer); // ✓ can see outer
        console.log(mid);   // ✓ can see middle
        console.log(inside); // ✓ can see own
    }

    inner();
    // console.log(inside); // ✗ ReferenceError
}

middle();
// console.log(mid); // ✗ ReferenceError
```

#### Scope in loops:

```js
// var — shares one variable across all iterations
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100);
}
// Logs: 3, 3, 3 (i is shared, loop finishes before setTimeout runs)

// let — creates a new variable per iteration
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 100);
}
// Logs: 0, 1, 2 (each closure has its own i)
```

---

## Question 12 — What is a Closure?

### Question
What is a closure in JavaScript? Why is it useful? Give a practical example.

### Answer

A **closure** is a function that remembers and can access variables from its outer (enclosing) scope even after the outer function has finished running.

Think of it like a backpack — when a function is created inside another function, it packs all the surrounding variables into its backpack and carries them wherever it goes.

```js
function makeGreeter(greeting) {
    // 'greeting' is in makeGreeter's scope

    return function(name) {
        // This inner function "closes over" greeting
        // It remembers greeting even after makeGreeter returns
        return `${greeting}, ${name}!`;
    };
}

const sayHello = makeGreeter("Hello");
const sayHi    = makeGreeter("Hi");

sayHello("Alice"); // "Hello, Alice!"
sayHi("Bob");      // "Hi, Bob!"
// makeGreeter has returned, but 'greeting' is still alive inside each closure
```

#### Practical use — private counter:

```js
function createCounter() {
    let count = 0; // private — cannot be accessed from outside

    return {
        increment() { count++; },
        decrement() { count--; },
        reset()     { count = 0; },
        value()     { return count; }
    };
}

const counter = createCounter();
counter.increment();
counter.increment();
counter.increment();
counter.decrement();
counter.value(); // 2

// count is not accessible directly — it's private
// counter.count → undefined
```

#### Practical use — function factory:

```js
function multiplier(factor) {
    return number => number * factor; // closes over 'factor'
}

const double = multiplier(2);
const triple = multiplier(3);
const times10 = multiplier(10);

double(5);   // 10
triple(4);   // 12
times10(7);  // 70
```

#### Closures in event listeners:

```js
function addClickLogger(buttonId, label) {
    let clickCount = 0; // private to each call

    document.getElementById(buttonId).addEventListener('click', function() {
        clickCount++; // closure remembers clickCount
        console.log(`${label} clicked ${clickCount} times`);
    });
}

addClickLogger("btn1", "Button One");
addClickLogger("btn2", "Button Two");
// Each button has its own private clickCount
```

---

## Question 13 — What is the DOM and how do you manipulate it?

### Question
What is the DOM? How do you select elements, change content, modify styles, and create new elements?

### Answer

The **DOM (Document Object Model)** is a tree-like representation of your HTML that JavaScript can read and modify. When the browser loads an HTML page, it builds the DOM — a live structure of objects. JavaScript can change any part of it, and the changes appear on screen instantly.

#### Selecting elements:

```js
// By ID — returns one element (or null)
const btn = document.getElementById("myButton");

// By CSS selector — returns first match
const title = document.querySelector("h1");
const firstBtn = document.querySelector(".btn");

// By CSS selector — returns all matches (NodeList)
const allBtns = document.querySelectorAll(".btn");
const allLis  = document.querySelectorAll("ul li");

// Iterate over NodeList
allBtns.forEach(btn => console.log(btn.textContent));
```

#### Reading and changing content:

```js
const para = document.querySelector("p");

// Read content
para.textContent; // plain text (safe)
para.innerHTML;   // HTML content (can include tags)

// Change content
para.textContent = "New text here";
para.innerHTML   = "<strong>Bold text</strong>"; // parses HTML
```

#### Changing styles:

```js
const box = document.querySelector(".box");

// Inline styles
box.style.color           = "red";
box.style.backgroundColor = "lightblue"; // camelCase, not kebab-case
box.style.fontSize        = "20px";
box.style.display         = "none"; // hide element

// CSS classes (better approach)
box.classList.add("active");
box.classList.remove("hidden");
box.classList.toggle("selected");   // adds if absent, removes if present
box.classList.contains("active");   // true or false
box.classList.replace("old", "new");
```

#### Changing attributes:

```js
const img = document.querySelector("img");

img.getAttribute("src");           // read attribute
img.setAttribute("src", "new.jpg"); // set attribute
img.removeAttribute("alt");        // remove attribute

// Some attributes are properties
const input = document.querySelector("input");
input.value;          // current value of the input
input.placeholder;    // placeholder text
input.disabled = true; // disable the input
```

#### Creating and inserting elements:

```js
// Create a new element
const newPara = document.createElement("p");
newPara.textContent = "I was created by JavaScript!";
newPara.classList.add("highlight");

// Insert into the DOM
document.body.appendChild(newPara);              // at the end of body
document.body.prepend(newPara);                  // at the start
document.querySelector(".container").append(newPara); // inside .container

// insertAdjacentHTML — fast way to insert HTML
document.querySelector("ul").insertAdjacentHTML(
    "beforeend",
    "<li>New list item</li>"
);

// Remove an element
const old = document.getElementById("old-element");
old.remove();
```

---

## Question 14 — What are Events and Event Listeners?

### Question
What is an event? How do you add event listeners? What is the event object?

### Answer

An **event** is anything that happens in the browser — a click, a key press, a form submission, the page finishing loading, the mouse moving. JavaScript lets you "listen" for these events and run code when they occur.

#### Adding event listeners:

```js
const button = document.getElementById("btn");

// addEventListener(eventType, callback)
button.addEventListener("click", function() {
    console.log("Button was clicked!");
});

// Arrow function version
button.addEventListener("click", () => {
    console.log("Clicked!");
});

// Named function (easier to remove later)
function handleClick() {
    console.log("Clicked!");
}
button.addEventListener("click", handleClick);
button.removeEventListener("click", handleClick); // remove it
```

#### The Event Object — information about what happened:

```js
button.addEventListener("click", function(event) {
    console.log(event.type);          // "click"
    console.log(event.target);        // the element that was clicked
    console.log(event.target.id);     // its id
    console.log(event.clientX, event.clientY); // mouse position
    console.log(event.timeStamp);     // when it happened

    event.preventDefault();   // stop default behaviour (e.g. link navigation)
    event.stopPropagation();  // stop event from bubbling up
});
```

#### Common event types:

```js
// Mouse events
element.addEventListener("click",      handler); // single click
element.addEventListener("dblclick",   handler); // double click
element.addEventListener("mouseenter", handler); // mouse enters element
element.addEventListener("mouseleave", handler); // mouse leaves element
element.addEventListener("mousemove",  handler); // mouse moves over element

// Keyboard events
document.addEventListener("keydown", (e) => {
    console.log(e.key);    // "a", "Enter", "ArrowUp", etc.
    console.log(e.code);   // "KeyA", "Enter", "ArrowUp"
    console.log(e.ctrlKey); // true if Ctrl was held
});

// Form events
const form = document.querySelector("form");
form.addEventListener("submit", (e) => {
    e.preventDefault(); // stop page reload
    console.log("Form submitted!");
});

const input = document.querySelector("input");
input.addEventListener("input",  (e) => console.log("Typing:", e.target.value));
input.addEventListener("focus",  () => console.log("Input focused"));
input.addEventListener("blur",   () => console.log("Input lost focus"));

// Page events
window.addEventListener("load",             () => console.log("Page fully loaded"));
document.addEventListener("DOMContentLoaded", () => console.log("DOM ready"));
window.addEventListener("resize",           () => console.log("Window resized"));
window.addEventListener("scroll",           () => console.log("Scrolled"));
```

#### Event delegation — one listener for many elements:

```js
// Instead of adding a listener to each button:
document.getElementById("container").addEventListener("click", (e) => {
    if (e.target.matches("button")) {
        console.log("Button clicked:", e.target.textContent);
    }
});
// Works even for buttons added to the DOM later!
```

---

## Question 15 — What is `null` vs `undefined`?

### Question
What is the difference between `null` and `undefined`? When does each appear and how should you use them?

### Answer

Both `null` and `undefined` represent "no value" — but they have different origins and meanings.

#### `undefined` — JavaScript's "I don't know":

JavaScript sets a variable to `undefined` automatically in these situations:

```js
// 1. Declared but not assigned
let x;
console.log(x); // undefined

// 2. Accessing a property that doesn't exist
const obj = { name: "Alice" };
console.log(obj.age); // undefined

// 3. Function returns nothing
function doSomething() {
    // no return statement
}
console.log(doSomething()); // undefined

// 4. Missing function argument
function greet(name) {
    console.log(name); // undefined if not passed
}
greet(); // undefined

// 5. Array element that doesn't exist
const arr = [1, 2, 3];
console.log(arr[10]); // undefined
```

`undefined` means: **this was not given a value — JavaScript left it blank.**

#### `null` — intentional "nothing":

`null` is something you **set deliberately** to signal that a value is intentionally empty:

```js
let selectedUser = null;    // "no user selected yet"
let currentError = null;    // "no error right now"

// After user selection:
selectedUser = { id: 1, name: "Alice" };

// After an error:
currentError = new Error("Something went wrong");
```

`null` means: **I am explicitly saying this has no value right now.**

#### How to check for each:

```js
let a = undefined;
let b = null;

// Checking
a === undefined; // true
b === null;      // true

// Both are falsy
if (!a) console.log("a is falsy"); // runs
if (!b) console.log("b is falsy"); // runs

// Loose equality — they equal each other
null == undefined;  // true
null === undefined; // false (different types)

// Safe check for "either null or undefined"
function process(value) {
    if (value == null) {  // catches both null and undefined
        return "No value provided";
    }
    return value;
}
```

#### `typeof` difference:

```js
typeof undefined; // "undefined"
typeof null;      // "object" ← JS bug (use === null instead)
```

#### Practical guideline:
- Use `null` when **you** are intentionally clearing or initialising a variable to "no value"
- `undefined` appears on its own — don't set variables to `undefined` manually

---

## Question 16 — What is `NaN` and how do you handle it?

### Question
What is `NaN`? How does it occur, and how do you check for it?

### Answer

**`NaN`** stands for **Not a Number**. It is a special numeric value that represents the result of an invalid or undefined mathematical operation. Paradoxically, `typeof NaN === "number"`.

#### How `NaN` appears:

```js
// 1. Invalid arithmetic
parseInt("hello"); // NaN — "hello" is not a number
Number("abc");     // NaN
"abc" - 1;         // NaN
0 / 0;             // NaN
Math.sqrt(-1);     // NaN (no real solution)
undefined + 1;     // NaN
undefined * 2;     // NaN

// 2. Operations that produce NaN spread it
NaN + 1;    // NaN
NaN * 100;  // NaN
NaN === NaN; // false ← NaN is the ONLY value not equal to itself!
```

#### Checking for NaN:

```js
// Wrong — NaN !== NaN, so this never works
if (value === NaN) { ... } // NEVER true

// Method 1 — isNaN() — converts to number first (unreliable)
isNaN("hello"); // true (converts "hello" to NaN first)
isNaN(true);    // false (converts true to 1)

// Method 2 — Number.isNaN() — correct, no conversion
Number.isNaN(NaN);     // true
Number.isNaN("hello"); // false — it's a string, not NaN
Number.isNaN(undefined); // false

// Method 3 — NaN is the only value where value !== value
function isNaN(value) {
    return value !== value;
}
```

#### Safe number parsing:

```js
function safeParseInt(str, fallback = 0) {
    const result = parseInt(str, 10);
    return Number.isNaN(result) ? fallback : result;
}

safeParseInt("42px"); // 42
safeParseInt("abc");  // 0 (fallback)
safeParseInt("abc", -1); // -1

// Always use radix 10 with parseInt
parseInt("010");    // could be 8 (octal) in old browsers
parseInt("010", 10); // always 10
```

#### Related special values:

```js
Infinity;          // result of dividing by zero
-Infinity;         // negative infinity
1 / 0;             // Infinity
-1 / 0;            // -Infinity
isFinite(Infinity); // false
isFinite(42);       // true

Number.MAX_SAFE_INTEGER; // 9007199254740991
Number.MIN_SAFE_INTEGER; // -9007199254740991
Number.isInteger(42);    // true
Number.isInteger(42.5);  // false
```

---

## Question 17 — What is the difference between `==` and `===`?

### Question
When does JavaScript convert types automatically? Explain type coercion and why `===` is safer.

### Answer

JavaScript sometimes converts values from one type to another automatically — this is called **type coercion**. The `==` operator triggers coercion; `===` does not.

#### `==` loose equality — coerces types first:

```js
// Number vs String
0   == "0"   // true  — "0" converted to number 0
1   == "1"   // true
0   == ""    // true  — "" converted to number 0
0   == false // true  — false converted to number 0
1   == true  // true  — true converted to number 1

// null and undefined
null == undefined  // true  — special rule
null == false      // false — null only equals undefined
null == 0          // false

// Weird coercion
"" == false  // true
[] == false  // true  — [] converts to "" then to 0
[] == 0      // true
[] == ""     // true
[] == []     // false — different references (both are objects)
```

#### `===` strict equality — no coercion:

```js
0   === "0"   // false — number ≠ string
0   === false // false — number ≠ boolean
1   === true  // false
null === undefined // false — different types
[]  === []    // false — different references
```

#### Why you should always use `===`:

```js
// Bug caused by ==
function isAdmin(user) {
    if (user.role == 1) { // passes for role = 1, "1", true
        return true;
    }
    return false;
}

// Safe version
function isAdmin(user) {
    if (user.role === 1) { // ONLY passes for role = 1 (number)
        return true;
    }
    return false;
}
```

#### Type conversion functions (explicit — always better than implicit):

```js
// To number
Number("42");      // 42
Number("42px");    // NaN
Number(true);      // 1
Number(false);     // 0
Number(null);      // 0
Number(undefined); // NaN
parseInt("42px", 10); // 42 — stops at first non-numeric char
parseFloat("3.14em"); // 3.14

// To string
String(42);    // "42"
String(true);  // "true"
String(null);  // "null"
(42).toString(); // "42"

// To boolean
Boolean(0);         // false
Boolean("");        // false
Boolean(null);      // false
Boolean(undefined); // false
Boolean(NaN);       // false
Boolean("hello");   // true
Boolean(1);         // true
Boolean([]);        // true  — empty array is truthy!
Boolean({});        // true  — empty object is truthy!
```

---

## Question 18 — What is `setTimeout` and `setInterval`?

### Question
How do you run code after a delay or repeatedly? What is the difference between `setTimeout` and `setInterval`? How do you stop them?

### Answer

JavaScript provides two built-in functions for running code asynchronously with timing.

#### `setTimeout` — run once after a delay:

```js
// setTimeout(callback, delayInMilliseconds, ...args)
const timerId = setTimeout(() => {
    console.log("This runs after 2 seconds");
}, 2000);

// With arguments passed to the callback
setTimeout((name, age) => {
    console.log(`Hello ${name}, you are ${age}`);
}, 1000, "Alice", 30);

// Cancel before it runs
clearTimeout(timerId); // callback never runs

// Delay of 0 — still async (runs after current code finishes)
setTimeout(() => console.log("B"), 0);
console.log("A");
// Output: A then B
```

#### `setInterval` — run repeatedly:

```js
let count = 0;

const intervalId = setInterval(() => {
    count++;
    console.log("Count:", count);

    if (count >= 5) {
        clearInterval(intervalId); // stop after 5 runs
    }
}, 1000); // runs every 1 second

// Simple clock example
setInterval(() => {
    const now = new Date();
    document.getElementById("clock").textContent =
        now.toLocaleTimeString();
}, 1000);
```

#### Practical patterns:

```js
// Debounce pattern — run only after activity stops
let debounceTimer;
input.addEventListener("input", () => {
    clearTimeout(debounceTimer);
    debounceTimer = setTimeout(() => {
        console.log("User stopped typing:", input.value);
        // good place to call an API
    }, 300);
});

// Countdown timer
function startCountdown(seconds) {
    let remaining = seconds;
    const display = document.getElementById("timer");

    const id = setInterval(() => {
        display.textContent = remaining;
        remaining--;

        if (remaining < 0) {
            clearInterval(id);
            display.textContent = "Time's up!";
        }
    }, 1000);
}

startCountdown(10);
```

#### Important: `setTimeout` and `setInterval` are not exactly precise:

```js
// The delay is a MINIMUM, not a guarantee
// If the call stack is busy, the callback waits
console.log("Start");
setTimeout(() => console.log("Timeout"), 100);
// If synchronous code runs for 500ms, timeout runs at ~500ms, not 100ms
```

---

## Question 19 — What are `try`, `catch`, and `throw`?

### Question
How do you handle errors in JavaScript? Explain `try/catch/finally` and how to create custom errors.

### Answer

Errors are inevitable in programming. JavaScript provides `try/catch` to handle errors gracefully — so your program doesn't crash when something goes wrong.

#### Basic `try/catch`:

```js
try {
    // Code that might throw an error
    const result = JSON.parse("not valid json");
    console.log(result);
} catch (error) {
    // Runs if an error occurs in try block
    console.log("Something went wrong:", error.message);
}

// Without try/catch, the error crashes the program
// With try/catch, the program keeps running
console.log("Program continues after the catch");
```

#### The Error object:

```js
try {
    null.toString(); // TypeError
} catch (error) {
    console.log(error.name);    // "TypeError"
    console.log(error.message); // "Cannot read properties of null"
    console.log(error.stack);   // full stack trace
}
```

#### `finally` — always runs:

```js
function fetchData() {
    let connection;

    try {
        connection = openConnection();
        const data = connection.getData();
        return data;
    } catch (error) {
        console.error("Fetch failed:", error.message);
        return null;
    } finally {
        // This runs whether try succeeded or catch ran
        if (connection) connection.close(); // always clean up!
    }
}
```

#### `throw` — create your own errors:

```js
function divide(a, b) {
    if (typeof a !== "number" || typeof b !== "number") {
        throw new TypeError("Both arguments must be numbers");
    }
    if (b === 0) {
        throw new Error("Division by zero is not allowed");
    }
    return a / b;
}

try {
    divide(10, 0);
} catch (error) {
    console.log(error.message); // "Division by zero is not allowed"
}
```

#### Custom error classes:

```js
class ValidationError extends Error {
    constructor(field, message) {
        super(message);
        this.name    = "ValidationError";
        this.field   = field;
    }
}

class NetworkError extends Error {
    constructor(statusCode, message) {
        super(message);
        this.name       = "NetworkError";
        this.statusCode = statusCode;
    }
}

// Usage
function validateAge(age) {
    if (typeof age !== "number") {
        throw new ValidationError("age", "Age must be a number");
    }
    if (age < 0 || age > 150) {
        throw new ValidationError("age", "Age must be between 0 and 150");
    }
}

try {
    validateAge(-5);
} catch (error) {
    if (error instanceof ValidationError) {
        console.log(`Validation failed on field '${error.field}': ${error.message}`);
    } else {
        throw error; // re-throw unexpected errors
    }
}
```

---

## Question 20 — What are `map`, `filter`, and `reduce` and how do you use them?

### Question
Explain the three most important array methods for processing data. Show real-world examples of each.

### Answer

`map`, `filter`, and `reduce` are the foundation of data processing in JavaScript. They replace manual `for` loops and make your code more readable and composable.

#### `map` — transform every item:

```js
// Syntax: array.map(item => newItem)
// Returns a NEW array of the same length

const prices = [10, 25, 8, 50, 15];

// Add tax to every price
const withTax = prices.map(price => price * 1.2);
// [12, 30, 9.6, 60, 18]

// Real-world: format API data for display
const users = [
    { id: 1, firstName: "Alice", lastName: "Smith" },
    { id: 2, firstName: "Bob",   lastName: "Jones" },
];

const displayNames = users.map(user => ({
    id: user.id,
    fullName: `${user.firstName} ${user.lastName}`
}));
// [{ id: 1, fullName: "Alice Smith" }, { id: 2, fullName: "Bob Jones" }]

// Map over strings
const words = ["hello", "world"];
const upper = words.map(w => w.toUpperCase()); // ["HELLO", "WORLD"]
```

#### `filter` — keep only matching items:

```js
// Syntax: array.filter(item => condition)
// Returns a NEW array with items where condition is true

const products = [
    { name: "Laptop",  price: 999,  inStock: true },
    { name: "Phone",   price: 699,  inStock: false },
    { name: "Tablet",  price: 399,  inStock: true },
    { name: "Monitor", price: 299,  inStock: true },
    { name: "Headset", price: 149,  inStock: false },
];

// In-stock items only
const available = products.filter(p => p.inStock);
// [Laptop, Tablet, Monitor]

// Affordable and in stock
const affordable = products.filter(p => p.inStock && p.price < 500);
// [Tablet, Monitor]

// Remove falsy values from an array
const mixed = [0, 1, "", "hello", null, undefined, false, true, NaN];
const truthy = mixed.filter(Boolean); // [1, "hello", true]
```

#### `reduce` — collapse everything into one value:

```js
// Syntax: array.reduce((accumulator, current) => newAccumulator, initialValue)
// Returns a SINGLE value (can be a number, string, object, or array)

const numbers = [1, 2, 3, 4, 5];

// Sum
const sum = numbers.reduce((total, n) => total + n, 0); // 15

// Max value
const max = numbers.reduce((max, n) => n > max ? n : max, numbers[0]); // 5

// Count occurrences
const votes = ["yes", "no", "yes", "yes", "no", "yes"];
const tally = votes.reduce((acc, vote) => {
    acc[vote] = (acc[vote] || 0) + 1;
    return acc;
}, {});
// { yes: 4, no: 2 }

// Group items
const people = [
    { name: "Alice", dept: "Engineering" },
    { name: "Bob",   dept: "Marketing" },
    { name: "Carol", dept: "Engineering" },
    { name: "Dave",  dept: "Marketing" },
];

const byDept = people.reduce((groups, person) => {
    const dept = person.dept;
    groups[dept] = groups[dept] || [];
    groups[dept].push(person.name);
    return groups;
}, {});
// { Engineering: ["Alice", "Carol"], Marketing: ["Bob", "Dave"] }
```

#### Chaining them together — the real power:

```js
const orders = [
    { product: "Laptop",  price: 999, quantity: 1, status: "delivered" },
    { product: "Phone",   price: 699, quantity: 2, status: "pending" },
    { product: "Tablet",  price: 399, quantity: 1, status: "delivered" },
    { product: "Monitor", price: 299, quantity: 3, status: "cancelled" },
];

// Total revenue from delivered orders
const deliveredRevenue = orders
    .filter(order => order.status === "delivered")     // keep delivered only
    .map(order => order.price * order.quantity)        // calculate line total
    .reduce((sum, total) => sum + total, 0);           // add them up

// Laptop: 999 * 1 = 999, Tablet: 399 * 1 = 399
// deliveredRevenue = 1398
```

---

## Quick Reference Summary

| # | Topic | Remember |
|---|---|---|
| 1 | What is JS | Makes web pages interactive; runs in browser and Node.js |
| 2 | Variables | Use `const` by default, `let` to reassign, never `var` |
| 3 | Data Types | 7 primitives + object; primitives copy by value, objects by reference |
| 4 | Operators | Always use `===`; `??` for null/undefined defaults, `\|\|` for all falsy |
| 5 | Conditionals | `if/else if/else`; ternary for simple choices; `switch` for many cases |
| 6 | Loops | `for` when you know count; `while` when you don't; `for...of` for arrays |
| 7 | Functions | Prefer `const fn = () => {}`; use default params; rest `...args` for variadic |
| 8 | Arrays | `push/pop` ends; `shift/unshift` start; `map/filter/reduce` for processing |
| 9 | Objects | Dot notation preferred; destructuring saves lines; spread for copying/merging |
| 10 | Template Literals | Backticks; `${}` for expressions; natural multi-line support |
| 11 | Scope | `const`/`let` are block-scoped; inner can see outer, not vice versa |
| 12 | Closures | Functions remember their outer variables; used for private state |
| 13 | DOM | `querySelector` to find; `textContent`/`innerHTML` to change; `classList` for CSS |
| 14 | Events | `addEventListener`; event object has `target`, `preventDefault`, `stopPropagation` |
| 15 | null vs undefined | `null` = intentional empty; `undefined` = not yet assigned |
| 16 | NaN | Not a Number; use `Number.isNaN()` to check; NaN !== NaN |
| 17 | == vs === | Always use `===`; `==` does type coercion and causes bugs |
| 18 | setTimeout/Interval | Delay once or repeat; always save ID and clear when done |
| 19 | Error Handling | `try/catch/finally`; `throw` custom errors; extend `Error` for custom classes |
| 20 | map/filter/reduce | Transform / Select / Collapse; chain them for powerful data pipelines |

---

*Take it one topic at a time. Type every example into your browser console — seeing it live makes concepts click far faster than reading alone.*
