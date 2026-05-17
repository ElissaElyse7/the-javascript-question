# JavaScript Intermediate Test — Complete Answer Guide

> A comprehensive reference covering output questions, coding solutions, and core JavaScript concepts with detailed explanations.


---

## Part 1 — Output Question

---

### Question 1 — Temporal Dead Zone (TDZ)

```js
let a = 10;

function test() {
    console.log(a); // ← accessed before local declaration
    let a = 20;
}

test();
```

**Output:** `ReferenceError: Cannot access 'a' before initialization`

#### Explanation

This error is caused by the **Temporal Dead Zone (TDZ)** — one of the most important and misunderstood behaviours of `let` and `const`.

When JavaScript's engine compiles the `test()` function, it scans the entire function body and registers all variable declarations. It finds `let a = 20` and notes that a local variable `a` exists in this function's scope. This is called **hoisting** — the declaration is lifted to the top of the scope.

However, `let` and `const` are hoisted **without being initialized**. They exist in the scope from the very beginning of the block, but they sit in a "dead zone" — inaccessible — until the engine reaches the actual declaration line during execution.

So when `console.log(a)` runs, the engine sees a local `a` in the TDZ and throws a `ReferenceError` instead of looking up the outer `a = 10`. The outer variable is completely shadowed by the inner one, even though the inner one hasn't been initialized yet.

**Why does `var` behave differently?**

With `var`, hoisting also initializes the variable to `undefined`. So `var a` at the bottom of a function means `a` is `undefined` at the top — no error thrown, just `undefined` logged. This is less safe than `let`/`const`, which force you to declare before using.

**Key rules:**
- `var` — hoisted AND initialized to `undefined`
- `let` / `const` — hoisted but NOT initialized → TDZ until declaration line
- Accessing a variable in the TDZ always throws `ReferenceError`

---

### Question 2 — `const` and Mutation

```js
const arr = [1, 2, 3];
arr.push(4);
console.log(arr);
```

**Output:** `[1, 2, 3, 4]`

#### Explanation

This works because `const` does **not** make a value immutable — it makes the **binding** (the variable-to-value reference) immutable.

In JavaScript, arrays and objects are stored by **reference**. When you write `const arr = [1, 2, 3]`, the variable `arr` holds a memory address pointing to the array — not the array itself. `const` freezes that memory address: you cannot point `arr` at a different array.

But the array living at that address is a mutable object. You are free to:
- `arr.push(4)` — add elements
- `arr.pop()` — remove elements
- `arr[0] = 99` — change values
- `arr.sort()`, `arr.reverse()`, etc.

What you **cannot** do:
```js
arr = [5, 6, 7]; // TypeError: Assignment to constant variable
```

**Real-world analogy:** Think of `const` as a fixed street address written in stone. You cannot erase the address and write a new one. But the house at that address can be redecorated, rooms added, furniture replaced — the address stays the same, the house changes.

**How to truly freeze an array:**
```js
const frozen = Object.freeze([1, 2, 3]);
frozen.push(4); // silently fails in non-strict mode, throws in strict mode
```

`Object.freeze()` prevents adding, removing, or changing properties. Note: it's **shallow** — nested arrays/objects inside are still mutable.

---

### Question 3 — `typeof null`

```js
console.log(typeof null);
```

**Output:** `"object"`

#### Explanation

This is the most famous bug in JavaScript — preserved for nearly 30 years purely for **backwards compatibility**.

When Brendan Eich created JavaScript in 1995, values were stored internally with a **type tag** in their binary representation. The type tag for objects was `000`. When JavaScript represented `null`, it used a **null pointer** — all zeros in memory — which meant its type tag was also `000`. The `typeof` operator read that tag and returned `"object"`.

This was discovered as a bug very early on. A proposal to fix it (making `typeof null === "null"`) was submitted to the ECMAScript committee but **rejected** because fixing it would break millions of websites that had code like:

```js
if (typeof value === "object") { ... }
```

Those code paths often worked correctly because developers checked for `null` separately. Fixing `typeof null` would change existing behaviour and break legacy systems.

**The correct way to check for null:**

```js
// Wrong — typeof won't help
if (typeof value === "object") { ... } // includes null!

// Correct
if (value === null) { ... }

// Check for object but not null
if (value !== null && typeof value === "object") { ... }
```

**Quick `typeof` reference table:**

| Value | `typeof` |
|---|---|
| `"hello"` | `"string"` |
| `42` | `"number"` |
| `true` | `"boolean"` |
| `undefined` | `"undefined"` |
| `null` | `"object"` ← bug |
| `{}` | `"object"` |
| `[]` | `"object"` |
| `function(){}` | `"function"` |
| `Symbol()` | `"symbol"` |
| `42n` | `"bigint"` |

---

### Question 4 — `var` in Closures with `setTimeout`

```js
for (var i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);
    }, 1000);
}
```

**Output (after 1 second):** `3  3  3`

#### Explanation

This is one of the most common JavaScript interview traps. The output surprises most beginners because they expect `0 1 2`.

The root cause is that `var` is **function-scoped** (or globally scoped if outside a function) — it is **not block-scoped**. All three iterations of the loop share the **exact same variable `i`** in memory. There is no separate `i` per iteration.

The three `setTimeout` callbacks are scheduled to run after 1000ms. By the time they execute, the loop has long since finished, and `i` is now `3` (the value that caused the loop condition `i < 3` to fail). All three callbacks read that same `i` and log `3`.

**Fix 1 — Use `let` (block-scoped):**

```js
for (let i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 1000);
}
// Output: 0  1  2
```

`let` creates a **new binding for each iteration** of the loop. Each callback closes over its own unique `i`.

**Fix 2 — IIFE (Immediately Invoked Function Expression):**

```js
for (var i = 0; i < 3; i++) {
    (function(j) {
        setTimeout(() => console.log(j), 1000);
    })(i);
}
// Output: 0  1  2
```

The IIFE creates a new function scope for each iteration. The current value of `i` is passed as argument `j` and captured. Even after the loop finishes, each IIFE's `j` holds the value it received.

**Fix 3 — Pass the value via `setTimeout`'s third argument:**

```js
for (var i = 0; i < 3; i++) {
    setTimeout((j) => console.log(j), 1000, i);
}
```

`setTimeout` accepts extra arguments after the delay that are passed to the callback. This avoids closures entirely.

---

### Question 5 — `this` Context Lost on Detachment

```js
const user = {
    name: "Hamed",
    greet() {
        console.log(this.name);
    }
};

const x = user.greet;
x();
```

**Output:** `undefined` (or `TypeError` in strict mode)

#### Explanation

When you write `const x = user.greet`, you are extracting the function from the object. You copy the **function reference** — the function itself — but not its relationship with `user`. The function has no memory of where it came from.

When you then call `x()` as a standalone function, JavaScript sets `this` based on **how the function is called**, not where it was defined. A plain function call like `x()` sets `this` to:
- The **global object** (`window` in browsers) in non-strict mode
- `undefined` in strict mode (`"use strict"`)

`window.name` in a browser is typically `""` (empty string) or `undefined`, so that's what gets logged.

**How `this` is determined (in order of priority):**

| Call pattern | `this` value |
|---|---|
| `obj.method()` | `obj` |
| `method()` (plain call) | `window` / `undefined` |
| `new Method()` | the new instance |
| `method.call(ctx)` | `ctx` |
| `method.bind(ctx)()` | `ctx` |
| Arrow function | inherited from enclosing scope |

**Fixes:**

```js
// Fix 1 — call with explicit context
x.call(user); // "Hamed"

// Fix 2 — bind permanently
const x = user.greet.bind(user);
x(); // "Hamed"

// Fix 3 — arrow function wrapper
const x = () => user.greet();
x(); // "Hamed"

// Fix 4 — use arrow function in the object (but be careful)
const user = {
    name: "Hamed",
    greet: () => {
        // 'this' here is NOT user — it's the outer scope
        // Arrow functions don't have their own 'this'
        console.log(this.name); // undefined!
    }
};
```

Note: defining methods as arrow functions inside object literals is a trap — arrow functions inherit `this` from where they were **defined**, not where they were called. For object methods, always use regular function syntax.

---

## Part 2 — Coding Questions

---

### Question 6 — Reverse Array Without `.reverse()`

```js
// Solution 1 — new array, iterate backwards
function reverseArray(arr) {
    const result = [];
    for (let i = arr.length - 1; i >= 0; i--) {
        result.push(arr[i]);
    }
    return result;
}

// Solution 2 — two-pointer, in-place (no extra array)
function reverseInPlace(arr) {
    let left = 0;
    let right = arr.length - 1;

    while (left < right) {
        // Swap using destructuring
        [arr[left], arr[right]] = [arr[right], arr[left]];
        left++;
        right--;
    }
    return arr;
}

// Solution 3 — using reduce
function reverseReduce(arr) {
    return arr.reduce((acc, item) => [item, ...acc], []);
}

reverseArray([1, 2, 3]); // [3, 2, 1]
```

#### Explanation

**Solution 1** is the most readable. It starts at the last index (`arr.length - 1`) and decrements down to `0`, pushing each element into a new array. Clean, beginner-friendly, O(n) time, O(n) space.

**Solution 2** uses the classic **two-pointer technique** — a pattern that appears constantly in technical interviews:
- `left` starts at index `0`, `right` starts at the last index
- Each iteration: swap the two values, then move the pointers inward
- Stop when they meet (or cross) in the middle
- This is **O(n) time and O(1) space** — no extra array needed
- Destructuring assignment `[a, b] = [b, a]` swaps cleanly without a temporary variable

**Solution 3** uses `reduce` starting with an empty array and prepending each element — elegant but less efficient due to spread creating new arrays each step.

---

### Question 7 — Count Character Frequency

```js
function countChars(str) {
    const freq = {};

    for (const char of str) {
        freq[char] = (freq[char] || 0) + 1;
    }

    return freq;
}

// Alternative using reduce
function countCharsReduce(str) {
    return [...str].reduce((acc, char) => {
        acc[char] = (acc[char] || 0) + 1;
        return acc;
    }, {});
}

// Alternative using Map (better for non-string keys)
function countCharsMap(str) {
    const map = new Map();
    for (const char of str) {
        map.set(char, (map.get(char) || 0) + 1);
    }
    return map;
}

countChars("hello"); // { h: 1, e: 1, l: 2, o: 1 }
```

#### Explanation

This is a **frequency map** problem — one of the most common patterns in data structures and algorithms.

The key line: `freq[char] = (freq[char] || 0) + 1`

Step by step:
1. `freq[char]` — look up the current count for this character
2. If it's `undefined` (first time seeing it), `|| 0` gives us `0`
3. Add `1` to get either `1` (first occurrence) or `existing count + 1`
4. Assign that back to `freq[char]`

The `for...of` loop on a string iterates character by character — including handling of Unicode correctly (unlike `for` with index, which can split multi-byte characters).

**Practical uses of this pattern:**
- Finding the most frequent element
- Checking if two strings are anagrams: `countChars("listen")` === `countChars("silent")`
- Detecting duplicate characters
- Compressing strings (run-length encoding)

---

### Question 8 — Remove Duplicates

```js
// Method 1 — Set (cleanest, most common)
function removeDup(arr) {
    return [...new Set(arr)];
}

// Method 2 — filter + indexOf
function removeDup2(arr) {
    return arr.filter((val, index) => arr.indexOf(val) === index);
}

// Method 3 — reduce + includes
function removeDup3(arr) {
    return arr.reduce((acc, val) => {
        if (!acc.includes(val)) acc.push(val);
        return acc;
    }, []);
}

// Method 4 — manual loop
function removeDup4(arr) {
    const seen = {};
    const result = [];
    for (const val of arr) {
        if (!seen[val]) {
            seen[val] = true;
            result.push(val);
        }
    }
    return result;
}

removeDup([1, 2, 2, 3, 4, 4]); // [1, 2, 3, 4]
```

#### Explanation

**Method 1 (Set)** is the standard, modern solution. A `Set` is a built-in data structure that automatically enforces uniqueness — no value can appear more than once. Passing the array to `new Set()` removes duplicates instantly. Spread `[...set]` converts it back to an array. This is **O(n) time and O(n) space**.

**Method 2 (filter + indexOf)** keeps an element only if its **first occurrence index** matches the current index. The second `2` in `[1, 2, 2, 3]` is at index `2`, but `indexOf(2)` returns `1` — so it's filtered out. Readable but **O(n²)** because `indexOf` loops the array for each element.

**Method 4 (hash object)** uses a plain object as a lookup table. Checking `seen[val]` is O(1) (hash lookup), so the whole function is O(n) — same efficiency as `Set` but more explicit.

**Which to use?**
- Default to Method 1 (Set) — concise, efficient, clearly communicates intent
- Use Method 4 when you need IE11 compatibility or want to understand the mechanics

---

### Question 9 — Async Function with `Promise` and `async/await`

```js
// Core function — wraps setTimeout in a Promise
function waitTwoSeconds() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve(); // signals: "I'm done, continue"
        }, 2000);
    });
}

// Usage with async/await
async function main() {
    console.log("Waiting...");
    await waitTwoSeconds();
    console.log("Done"); // runs exactly 2 seconds later
}

main();

// Equivalent with .then() chaining (no async/await)
function mainPromise() {
    console.log("Waiting...");
    waitTwoSeconds().then(() => {
        console.log("Done");
    });
}

// Practical version with error handling
async function mainSafe() {
    try {
        await waitTwoSeconds();
        console.log("Done");
    } catch (err) {
        console.error("Something went wrong:", err);
    }
}
```

#### Explanation

**The `Promise` constructor** takes a function with two parameters: `resolve` and `reject`. Call `resolve()` when the async work succeeds; call `reject(error)` when it fails. The Promise transitions from "pending" to "fulfilled" or "rejected".

**`setTimeout`** is JavaScript's built-in way to delay code execution. It doesn't block — it schedules the callback and returns immediately. The event loop picks up the callback after the delay.

**`async/await`** is syntactic sugar over Promises:
- `async` before a function means it automatically returns a Promise
- `await` pauses **only the async function** (not the whole program) until the Promise resolves
- Code after `await` is equivalent to `.then()` — it runs when the Promise resolves
- The JavaScript engine is free to do other work during the `await` pause

**The event loop in action:**
1. `main()` is called — execution enters the async function
2. `await waitTwoSeconds()` is hit — the Promise is created, `setTimeout` is scheduled
3. `main()` is suspended — the call stack is freed
4. 2000ms later — the event loop picks up the `setTimeout` callback
5. `resolve()` is called — the Promise fulfills
6. `main()` resumes — `"Done"` is logged

This is why JavaScript can handle thousands of concurrent requests without blocking — async operations suspend their function and free the thread.

---

### Question 10 — DOM Manipulation on Button Click

```html
<button id="btn">Click</button>
<p id="text"></p>
```

```js
// Solution
const btn = document.getElementById('btn');
const text = document.getElementById('text');

btn.addEventListener('click', function() {
    text.textContent = 'Button clicked';
    text.style.color = 'red';
});

// Arrow function version
btn.addEventListener('click', () => {
    text.textContent = 'Button clicked';
    text.style.color = 'red';
});

// Extended version — toggle behaviour
btn.addEventListener('click', () => {
    const isClicked = text.textContent === 'Button clicked';
    text.textContent = isClicked ? 'Click the button' : 'Button clicked';
    text.style.color = isClicked ? 'black' : 'red';
});
```

#### Explanation

**`document.getElementById(id)`** finds the first element in the DOM with the given `id` attribute. It returns the element object or `null` if not found. Always check for null in production: `if (!btn) return;`

**`addEventListener(event, callback)`** is the modern, recommended way to attach event handlers. Advantages over `onclick=""`:
- Multiple listeners can be added to the same element
- Listeners can be removed with `removeEventListener`
- Separates JavaScript from HTML (separation of concerns)
- Supports event capturing and bubbling options

**`textContent` vs `innerHTML`:**
- `textContent` — sets plain text. Safe from XSS attacks. Faster.
- `innerHTML` — parses HTML. Can inject malicious scripts if user input is used. Use carefully.

**`element.style.color`** applies an **inline style** — the highest specificity in CSS, overriding all external stylesheets. For more maintainable code, prefer toggling CSS classes:

```js
// Better approach — use CSS classes
text.classList.add('highlighted');    // add a class
text.classList.remove('highlighted'); // remove it
text.classList.toggle('highlighted'); // toggle on/off
```

```css
/* In your CSS file */
.highlighted {
    color: red;
    font-weight: bold;
}
```

**Important:** Place your `<script>` at the bottom of `<body>`, or use `DOMContentLoaded` to ensure elements exist before the script runs:

```js
document.addEventListener('DOMContentLoaded', () => {
    // safe to access DOM here
});
```

---

## Part 3 — Intermediate Concepts

---

### Question 11 — `==` vs `===`

```js
// Loose equality (==) — type coercion applied
0 == "0"          // true  (string "0" → number 0)
0 == false        // true  (false → number 0)
"" == false       // true  (both → 0)
null == undefined // true  (special rule)
null == 0         // false (null only equals undefined with ==)
[] == false       // true  ([] → "" → 0 → false)
[] == ![]         // true  (famous quirk)

// Strict equality (===) — no coercion
0 === "0"          // false (number ≠ string)
0 === false        // false (number ≠ boolean)
null === undefined // false (different types)
[] === []          // false (different object references)
```

#### Explanation

**`==` (Abstract Equality)** performs **type coercion** — it converts operands to a common type before comparing. The conversion rules are defined in the ECMAScript specification and are notoriously complex. The general order:
1. If types are the same, compare values directly
2. `null == undefined` is always `true`
3. If one is a number and the other a string, convert string to number
4. If one is boolean, convert it to number (true → 1, false → 0)
5. If one is an object and the other a primitive, convert object to primitive

**`===` (Strict Equality)** never converts types. It checks both **type** and **value**. Two values are strictly equal if and only if they are the same type and the same value. Exception: `NaN === NaN` is `false` (use `Number.isNaN()` instead). Also, `+0 === -0` is `true`.

**Best practice:** Always use `===` unless you have a specific reason for coercion. The only common legitimate use of `==` is checking for both `null` and `undefined` simultaneously:

```js
if (value == null) { ... } // catches both null and undefined
// equivalent to: if (value === null || value === undefined)
```

**Reference equality for objects:**

```js
const a = { x: 1 };
const b = { x: 1 };
a == b   // false — different objects in memory
a === b  // false — same result
a === a  // true  — same reference
```

---

### Question 12 — Closure, Callback, Promise, and Async/Await

#### Closure

```js
// A closure remembers variables from its outer scope
function makeCounter(start = 0) {
    let count = start; // outer variable

    return {
        increment() { count++; },
        decrement() { count--; },
        value()     { return count; }
    };
}

const counter = makeCounter(10);
counter.increment(); // count = 11
counter.increment(); // count = 12
counter.value();     // 12
// 'count' is not accessible from outside — it's private
```

A **closure** is a function that retains access to variables from its **enclosing scope** even after the enclosing function has returned. The inner function "closes over" the outer variables.

Closures are used for:
- **Data privacy** — variables are inaccessible from outside
- **Stateful functions** — remembering state between calls
- **Partial application / currying** — pre-filling some arguments
- **Module pattern** — creating private state in objects

#### Callback

```js
// A callback is a function passed as an argument
function fetchData(url, onSuccess, onError) {
    // simulate async work
    setTimeout(() => {
        if (url) {
            onSuccess({ data: "result" }); // call the success callback
        } else {
            onError(new Error("No URL"));  // call the error callback
        }
    }, 1000);
}

fetchData(
    "https://api.example.com",
    (result) => console.log("Got:", result),
    (err)    => console.error("Failed:", err)
);
```

A **callback** is a function you pass to another function to be called at a later time. They are the original async pattern in JavaScript. The problem: deeply nested callbacks produce "callback hell" — hard to read, hard to debug, hard to handle errors.

#### Promise

```js
// Promises chain instead of nesting
function fetchUser(id) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (id > 0) {
                resolve({ id, name: "Hamed" });
            } else {
                reject(new Error("Invalid ID"));
            }
        }, 500);
    });
}

fetchUser(1)
    .then(user => {
        console.log("User:", user);
        return fetchUser(2); // chain another async operation
    })
    .then(user2 => console.log("User 2:", user2))
    .catch(err => console.error("Error:", err))
    .finally(() => console.log("Done")); // always runs
```

A **Promise** represents a value that will be available in the future. It has three states:
- `pending` — initial state, not yet resolved or rejected
- `fulfilled` — the operation succeeded, `resolve(value)` was called
- `rejected` — the operation failed, `reject(error)` was called

Promises chain horizontally with `.then()` instead of nesting — much more readable than callbacks.

#### Async/Await

```js
// Async/await makes async code look synchronous
async function loadUserProfile(userId) {
    try {
        const user     = await fetchUser(userId);
        const posts    = await fetchPosts(user.id);
        const comments = await fetchComments(posts[0].id);

        return { user, posts, comments };
    } catch (err) {
        console.error("Failed to load profile:", err);
        throw err; // re-throw so callers know it failed
    }
}

// Run multiple async operations in parallel (faster)
async function loadAll(userIds) {
    const promises = userIds.map(id => fetchUser(id));
    const users    = await Promise.all(promises);
    return users;
}
```

`async/await` is syntactic sugar over Promises — it compiles to `.then()` chains under the hood. Benefits:
- Reads like synchronous code — top to bottom
- Error handling with familiar `try/catch`
- Easier to debug (stack traces are clearer)
- Easier to use loops (`for...of` with `await` works naturally)

---

### Question 13 — Event Bubbling and How to Stop It

```js
// HTML structure
// <div id="outer">
//   <div id="middle">
//     <button id="inner">Click me</button>
//   </div>
// </div>

document.getElementById('outer').addEventListener('click', () => {
    console.log('outer clicked');
});
document.getElementById('middle').addEventListener('click', () => {
    console.log('middle clicked');
});
document.getElementById('inner').addEventListener('click', (e) => {
    console.log('inner clicked');
    e.stopPropagation(); // stops bubbling to 'middle' and 'outer'
});

// Without stopPropagation, clicking the button logs:
// "inner clicked"
// "middle clicked"
// "outer clicked"

// With stopPropagation on inner:
// "inner clicked"   ← only this
```

#### Explanation

**Event bubbling** is the process by which an event triggered on a child element propagates upward through the DOM tree, firing on each ancestor in order until it reaches the `document` (and then `window`).

The propagation has three phases:
1. **Capture phase** — event travels down from `window` to the target
2. **Target phase** — event fires on the element it was triggered on
3. **Bubble phase** — event travels back up from target to `window`

By default, `addEventListener` listens in the **bubble phase**. To listen in the capture phase: `element.addEventListener('click', handler, true)`.

**Stopping propagation:**

```js
e.stopPropagation();
// Stops the event from bubbling further up the DOM tree.
// Other listeners on the SAME element still run.

e.stopImmediatePropagation();
// Stops bubbling AND prevents other listeners on the SAME element.

e.preventDefault();
// Does NOT stop bubbling — it only prevents the browser's default action
// (e.g., stops a form from submitting, stops a link from navigating).
// Often combined with stopPropagation.
```

**Event delegation — a practical use of bubbling:**

Instead of attaching listeners to each child, attach one listener to the parent:

```js
document.getElementById('list').addEventListener('click', (e) => {
    if (e.target.tagName === 'LI') {
        console.log('Clicked item:', e.target.textContent);
    }
});
// Works for all <li> items, including ones added later (dynamic elements)
```

This pattern is more performant (one listener vs many) and works with dynamically added elements.

---

### Question 14 — `map`, `filter`, `forEach`, `reduce`

```js
const numbers = [1, 2, 3, 4, 5];

// map — transform each element, returns new array of same length
const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

// filter — keep elements that pass a test, returns new (possibly shorter) array
const evens = numbers.filter(n => n % 2 === 0);
// [2, 4]

// forEach — run a side effect for each element, returns undefined
numbers.forEach(n => console.log(n));
// 1, 2, 3, 4, 5 (no return value)

// reduce — collapse all elements into a single value
const sum = numbers.reduce((accumulator, current) => accumulator + current, 0);
// 15

// reduce to build an object
const grouped = [1, 2, 3, 4, 5].reduce((acc, n) => {
    const key = n % 2 === 0 ? 'even' : 'odd';
    acc[key] = acc[key] || [];
    acc[key].push(n);
    return acc;
}, {});
// { odd: [1, 3, 5], even: [2, 4] }
```

#### Explanation

**`map(callback)`**
- Calls `callback(element, index, array)` for each element
- Returns a **new array** of the same length with transformed values
- Never mutates the original array
- Use when: you want to convert data (numbers → strings, objects → specific fields)
- Returns: array

**`filter(callback)`**
- Calls `callback(element, index, array)` for each element
- Keeps elements where the callback returns **truthy**
- Returns a **new array** — shorter or same length
- Use when: you want a subset (active users, numbers above 10, non-null values)
- Returns: array

**`forEach(callback)`**
- Calls `callback(element, index, array)` for each element
- Always returns `undefined` — you cannot chain it or store its result
- Use when: you want side effects (logging, updating DOM, pushing to external array)
- Cannot be stopped early (no `break`) — use a `for` loop if you need to break

**`reduce(callback, initialValue)`**
- Calls `callback(accumulator, current, index, array)` for each element
- The accumulator carries the running result between iterations
- Returns **a single value** — which can be a number, string, object, array, etc.
- Use when: summing, grouping, flattening, building complex structures from arrays
- The `initialValue` argument is important — without it, the first element becomes the accumulator and iteration starts at index 1

**Mental model — which method to choose:**

| Goal | Method |
|---|---|
| Transform each item | `map` |
| Select some items | `filter` |
| Collapse to one value | `reduce` |
| Side effects only | `forEach` |
| Find one item | `find` |
| Check if any/all pass | `some` / `every` |

---

### Question 15 — Find the Largest Number in an Array

```js
// Method 1 — Math.max with spread (simplest)
function largest(arr) {
    return Math.max(...arr);
}

// Method 2 — reduce (works for any array size)
function largest2(arr) {
    return arr.reduce((max, current) => current > max ? current : max, arr[0]);
}

// Method 3 — manual loop (most explicit)
function largest3(arr) {
    if (arr.length === 0) throw new Error("Array is empty");
    let max = arr[0];
    for (let i = 1; i < arr.length; i++) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    return max;
}

// Method 4 — sort (least efficient — O(n log n))
function largest4(arr) {
    return [...arr].sort((a, b) => b - a)[0];
}

largest([3, 7, 2, 9, 1]); // 9
```

#### Explanation

**Method 1 (Math.max + spread)** is the cleanest. `Math.max(3, 7, 2, 9, 1)` returns the largest number from its arguments. The spread operator `...arr` unpacks the array into individual arguments. However, for very large arrays (100,000+ elements), this can cause a **stack overflow** because JavaScript's call stack has a limited number of arguments it can handle at once.

**Method 2 (reduce)** is the most robust. It starts with the first element as the initial max and walks through the rest. At each step, `current > max ? current : max` returns whichever is larger — the champion is updated if the challenger wins. O(n) time, O(1) space, works for any size array.

**Method 3 (manual loop)** is the most readable and beginner-friendly. It also includes an empty array guard — an important edge case to handle in production code.

**Edge cases to always consider:**
```js
largest([]);          // should throw or return undefined
largest([-5, -1, -3]); // should return -1 (negatives work fine)
largest([42]);         // single element — should return 42
largest([7, 7, 7]);    // duplicates — should return 7
```

---

## Quick Reference Summary

| Topic | Key Point |
|---|---|
| TDZ | `let`/`const` are hoisted but not initialized — accessing them before declaration throws `ReferenceError` |
| `const` mutation | `const` locks the binding, not the value — objects/arrays can still be mutated |
| `typeof null` | Returns `"object"` — a historical bug, use `=== null` to check for null |
| `var` in loops | `var` is function-scoped; use `let` for block-scoped loop variables |
| `this` context | Depends on how a function is called, not where it's defined |
| `==` vs `===` | Always prefer `===`; `==` performs unpredictable type coercion |
| Closure | A function remembering variables from its outer scope |
| Event bubbling | Events propagate upward; stop with `e.stopPropagation()` |
| `map/filter/reduce` | Transform / Select / Collapse — never mutate the original array |
| Async/Await | Syntactic sugar over Promises; makes async code read synchronously |

---

*Study tip: Don't just memorize these answers — run every code snippet in your browser console or Node.js REPL and experiment with variations. JavaScript concepts click when you see them live.*
