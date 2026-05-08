# JavaScript Pro — 20 Advanced Questions & Answers

> Expert-level JavaScript concepts covering engine internals, design patterns, performance, and modern language features. Each question is the kind you'd encounter in senior engineer interviews or deep technical discussions.

---

## Question 1 — How does the JavaScript Event Loop actually work?

### Question
Explain the full execution model: call stack, heap, task queue, microtask queue, and how they interact. What is the output of this code and why?

```js
console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve().then(() => console.log("3"));

queueMicrotask(() => console.log("4"));

console.log("5");
```

### Answer

**Output:** `1  5  3  4  2`

#### The JavaScript Execution Model

JavaScript is **single-threaded** — only one thing runs at a time. The engine uses an event loop to manage concurrency without multiple threads.

**Key components:**

- **Call Stack** — where function calls are executed, LIFO (last in, first out). Synchronous code runs here.
- **Heap** — unstructured memory region where objects are allocated.
- **Task Queue (Macrotask Queue)** — holds callbacks from `setTimeout`, `setInterval`, I/O events, UI rendering. Processed **one per event loop tick**.
- **Microtask Queue** — holds `.then()` / `.catch()` Promise callbacks and `queueMicrotask()`. **Entire queue is drained before the next task starts**.

#### Event Loop Algorithm (simplified):

```
1. Execute all synchronous code (drain the call stack)
2. Drain the ENTIRE microtask queue (including any new microtasks added during draining)
3. Pick ONE task from the task queue and execute it
4. Repeat from step 2
```

#### Why `1 5 3 4 2`:

| Step | What runs | Why |
|---|---|---|
| `console.log("1")` | Synchronous | Direct execution |
| `setTimeout(fn, 0)` | Schedules `"2"` | Goes to task queue |
| `Promise.resolve().then(fn)` | Schedules `"3"` | Goes to microtask queue |
| `queueMicrotask(fn)` | Schedules `"4"` | Goes to microtask queue |
| `console.log("5")` | Synchronous | Direct execution |
| Microtask queue drained | `"3"` then `"4"` | Microtasks before tasks |
| Task queue | `"2"` | Finally the setTimeout |

**Critical rule:** The microtask queue is **always fully drained** before the event loop picks up the next macrotask. This means if a `.then()` callback schedules another `.then()`, that new microtask also runs before any `setTimeout`.

```js
// Infinite microtask loop — BLOCKS the event loop
function infiniteMicrotasks() {
    Promise.resolve().then(infiniteMicrotasks);
}
infiniteMicrotasks(); // setTimeout callbacks never run
```

---

## Question 2 — What is the Prototype Chain and how does `Object.create` work?

### Question
Explain JavaScript's prototype system. What is the difference between `__proto__`, `prototype`, and `Object.getPrototypeOf()`? How does property lookup work?

```js
function Animal(name) {
    this.name = name;
}
Animal.prototype.speak = function() {
    return `${this.name} makes a sound.`;
};

function Dog(name) {
    Animal.call(this, name);
}
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.bark = function() {
    return `${this.name} barks.`;
};

const d = new Dog("Rex");
console.log(d.speak());
console.log(d instanceof Dog);
console.log(d instanceof Animal);
```

### Answer

**Output:**
```
Rex makes a sound.
true
true
```

#### The Prototype Chain

Every JavaScript object has an internal `[[Prototype]]` slot — a reference to another object (or `null`). When you access a property on an object and it doesn't exist directly on that object, the engine **walks up the chain** to the prototype, then the prototype's prototype, and so on until it reaches `null`.

```
d → Dog.prototype → Animal.prototype → Object.prototype → null
```

#### Three ways to access/set the prototype:

```js
// 1. __proto__ (deprecated, but still works — avoid in production)
d.__proto__ === Dog.prototype; // true

// 2. Object.getPrototypeOf (modern, read-only access)
Object.getPrototypeOf(d) === Dog.prototype; // true

// 3. Object.create(proto) — creates an object with a specified prototype
const obj = Object.create(Animal.prototype);
// obj's [[Prototype]] is Animal.prototype
```

#### `prototype` vs `__proto__`:

- `Function.prototype` — a property on **functions**, it's the object that becomes the `[[Prototype]]` of instances created with `new`.
- `object.__proto__` — a property on **instances**, it points to the constructor's `.prototype`.

```js
Dog.prototype           // the object shared by all Dog instances
d.__proto__             // same as Dog.prototype
d.__proto__.__proto__   // Animal.prototype
```

#### Why `Object.create(Animal.prototype)`:

```js
// Wrong — calls Animal constructor with no args
Dog.prototype = new Animal();

// Correct — creates an object that inherits from Animal.prototype
// without calling the Animal constructor
Dog.prototype = Object.create(Animal.prototype);
```

#### Modern class syntax (syntactic sugar over the same prototype system):

```js
class Animal {
    constructor(name) { this.name = name; }
    speak() { return `${this.name} makes a sound.`; }
}

class Dog extends Animal {
    bark() { return `${this.name} barks.`; }
}
// Under the hood: identical prototype chain
```

---

## Question 3 — What are Generators and how do they differ from async/await?

### Question
Explain generator functions (`function*`), the `yield` keyword, and the iterator protocol. Show how generators can implement lazy sequences and how async/await is built on generators.

### Answer

A **generator function** is a function that can pause its execution and resume later, yielding values one at a time. It returns a **Generator object** that implements both the **Iterator** and **Iterable** protocols.

```js
function* counter(start = 0, step = 1) {
    let current = start;
    while (true) {
        const reset = yield current; // pauses here, returns current
        if (reset) {
            current = start;
        } else {
            current += step;
        }
    }
}

const gen = counter(0, 5);
gen.next();        // { value: 0,  done: false }
gen.next();        // { value: 5,  done: false }
gen.next();        // { value: 10, done: false }
gen.next(true);    // { value: 0,  done: false } — reset!
gen.next();        // { value: 5,  done: false }
```

#### How generators work internally:

Each `yield` suspends the function and returns `{ value, done: false }`. Calling `.next(arg)` resumes from after the last `yield`, and `arg` becomes the **result of the yield expression**. Returning from the function produces `{ value: returnValue, done: true }`.

#### Lazy infinite sequences:

```js
function* fibonacci() {
    let [a, b] = [0, 1];
    while (true) {
        yield a;
        [a, b] = [b, a + b];
    }
}

function take(n, iterable) {
    const result = [];
    for (const val of iterable) {
        result.push(val);
        if (result.length >= n) break;
    }
    return result;
}

take(8, fibonacci()); // [0, 1, 1, 2, 3, 5, 8, 13]
```

The Fibonacci sequence is infinite but only computed on demand — memory efficient.

#### Generator-based async control flow:

Before `async/await` was added to JavaScript (ES2017), libraries like `co` used generators to write async code synchronously:

```js
// This is essentially what async/await compiles to
function co(generatorFn) {
    return new Promise((resolve, reject) => {
        const gen = generatorFn();

        function step(nextFn) {
            let result;
            try { result = nextFn(); } catch (e) { return reject(e); }
            if (result.done) return resolve(result.value);
            Promise.resolve(result.value).then(
                val => step(() => gen.next(val)),
                err => step(() => gen.throw(err))
            );
        }

        step(() => gen.next());
    });
}

// Usage — reads like sync code, but is async
co(function* () {
    const user  = yield fetchUser(1);
    const posts = yield fetchPosts(user.id);
    return posts;
});
```

`async/await` is this pattern built into the language. The engine uses generator-like resumption internally.

---

## Question 4 — Explain WeakMap and WeakSet. When and why would you use them?

### Question
What is the difference between `Map`/`Set` and `WeakMap`/`WeakSet`? What does "weak reference" mean? Give a practical use case.

### Answer

**Weak references** mean the referenced object is not prevented from being garbage collected. If an object is only referenced from a `WeakMap` key, the garbage collector can reclaim it. Regular `Map` keys are strong references — the object lives as long as the Map exists.

#### Key differences:

| Feature | Map / Set | WeakMap / WeakSet |
|---|---|---|
| Key types | Any value | Objects only (no primitives) |
| Garbage collection | Prevents GC | Allows GC |
| Iterable | Yes (`for...of`, `.size`) | No — not enumerable |
| `.size` property | Yes | No |
| Use case | General data structures | Metadata / caching tied to object lifetime |

```js
// Map — holds strong reference, prevents GC
let map = new Map();
let key = { id: 1 };
map.set(key, "data");
key = null; // key object is NOT garbage collected — map still holds it

// WeakMap — holds weak reference, allows GC
let weakMap = new WeakMap();
let obj = { id: 1 };
weakMap.set(obj, "data");
obj = null; // obj CAN be garbage collected — weakMap won't prevent it
// weakMap.get(obj) now returns undefined (after GC)
```

#### Practical Use Case 1 — Private instance data:

```js
const _private = new WeakMap();

class BankAccount {
    constructor(balance) {
        _private.set(this, { balance, transactions: [] });
    }

    deposit(amount) {
        const data = _private.get(this);
        data.balance += amount;
        data.transactions.push({ type: 'deposit', amount });
    }

    get balance() {
        return _private.get(this).balance;
    }
}

const account = new BankAccount(1000);
account.deposit(500);
account.balance; // 1500
// _private data is inaccessible from outside — truly private
// When account is garbage collected, _private data is too
```

#### Practical Use Case 2 — DOM element metadata without memory leaks:

```js
const elementMeta = new WeakMap();

function attachTooltip(element, text) {
    elementMeta.set(element, { tooltip: text, shown: false });
}

function showTooltip(element) {
    const meta = elementMeta.get(element);
    if (meta) meta.shown = true;
}

// When the DOM element is removed and GC'd,
// its entry in elementMeta is automatically cleaned up.
// With a regular Map, you'd have to manually delete the entry — a memory leak risk.
```

---

## Question 5 — What is Currying and Partial Application?

### Question
Explain currying and partial application. Implement a generic `curry` function that works for any arity. How does this relate to function composition?

### Answer

**Currying** transforms a function of multiple arguments into a sequence of functions each taking one argument: `f(a, b, c)` → `f(a)(b)(c)`.

**Partial application** pre-fills some arguments of a function, returning a new function that takes the remaining ones.

```js
// Curried add
const add = a => b => c => a + b + c;
add(1)(2)(3); // 6
const add5 = add(5);      // partial application — pre-fills a=5
add5(3)(2);   // 10

// Generic curry implementation
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            // enough arguments — call the original function
            return fn.apply(this, args);
        }
        // not enough — return a function collecting more args
        return function(...moreArgs) {
            return curried.apply(this, args.concat(moreArgs));
        };
    };
}

// Usage
const multiply = curry((a, b, c) => a * b * c);
multiply(2)(3)(4);    // 24
multiply(2, 3)(4);    // 24 — also works with multiple args at once
multiply(2)(3, 4);    // 24
multiply(2, 3, 4);    // 24

const double = multiply(2);  // partial application
const triple = multiply(3);
double(5)(1); // 10
triple(4)(1); // 12
```

#### Function Composition:

```js
// compose: applies functions right to left
const compose = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x);

// pipe: applies functions left to right (more readable)
const pipe = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);

const trim    = str => str.trim();
const toLower = str => str.toLowerCase();
const split   = str => str.split(" ");
const filter  = arr => arr.filter(w => w.length > 3);

const processText = pipe(trim, toLower, split, filter);

processText("  The Quick Brown Fox  ");
// ["quick", "brown"]
```

Currying enables point-free style and makes functions composable building blocks.

---

## Question 6 — How does `this` binding work with all four rules?

### Question
Describe every rule that determines `this` in JavaScript. What is the binding priority order? Explain what happens with arrow functions, class fields, and `bind`.

### Answer

JavaScript determines `this` based on **how a function is called**, following four rules in priority order:

#### Rule 1 — `new` binding (highest priority)

```js
function Person(name) {
    this.name = name; // 'this' is the newly created object
}
const p = new Person("Alice");
p.name; // "Alice"
```

`new` creates a fresh object, sets its `[[Prototype]]`, binds `this` to it, then returns it.

#### Rule 2 — Explicit binding (`call`, `apply`, `bind`)

```js
function greet() { return `Hello, ${this.name}`; }
const user = { name: "Bob" };

greet.call(user);          // "Hello, Bob" — this = user
greet.apply(user);         // "Hello, Bob" — same, but args as array
const boundGreet = greet.bind(user);
boundGreet();              // "Hello, Bob" — permanently bound
```

`bind` returns a **new function** permanently bound to `this`. It cannot be overridden by `call`/`apply` or `new` (well, `new` can override `bind`).

#### Rule 3 — Implicit binding

```js
const obj = {
    name: "Carol",
    greet() { return `Hello, ${this.name}`; }
};
obj.greet(); // "Hello, Carol" — this = obj (the object left of the dot)

// Context loss — common bug
const fn = obj.greet;
fn(); // "Hello, undefined" — no object left of the dot
```

#### Rule 4 — Default binding (lowest priority)

```js
function show() { console.log(this); }
show(); // window (browser) or global (Node) in sloppy mode
        // undefined in strict mode
```

#### Arrow functions — lexical `this`

Arrow functions do **not** have their own `this`. They inherit `this` from the **enclosing lexical scope** at the time they are defined — not called.

```js
class Timer {
    constructor() {
        this.seconds = 0;
    }

    start() {
        // Arrow function — 'this' inherited from start()'s scope = the instance
        setInterval(() => {
            this.seconds++; // works correctly
        }, 1000);
    }

    startBroken() {
        // Regular function — 'this' depends on how it's called (by setInterval = global)
        setInterval(function() {
            this.seconds++; // 'this' is window — broken
        }, 1000);
    }
}
```

#### Class field syntax (arrow method):

```js
class Button {
    // Class field arrow function — 'this' is always the instance
    // Even when passed as callback
    handleClick = () => {
        console.log(this); // always the Button instance
    };
}

const btn = new Button();
document.addEventListener('click', btn.handleClick); // works correctly
```

#### Priority order:
`new` > `bind/call/apply` > implicit (object method) > default (global/undefined)

---

## Question 7 — What is a Memory Leak in JavaScript and how do you detect/prevent one?

### Question
Describe common sources of memory leaks in JavaScript applications and how to diagnose and fix them.

### Answer

A **memory leak** occurs when memory that is no longer needed cannot be released by the garbage collector because there are still live references to it.

#### Common sources:

**1. Forgotten timers and intervals:**
```js
// LEAK — interval holds reference to 'data' forever
function startPolling() {
    const data = fetchHeavyData();
    setInterval(() => {
        process(data); // 'data' cannot be GC'd while interval lives
    }, 1000);
}

// FIX — store the ID and clear it when done
let intervalId;
function startPolling() {
    const data = fetchHeavyData();
    intervalId = setInterval(() => process(data), 1000);
}
function stopPolling() {
    clearInterval(intervalId);
}
```

**2. Detached DOM nodes:**
```js
// LEAK — 'button' removed from DOM but still referenced in JS
let detachedButton = document.getElementById('btn');
document.body.removeChild(detachedButton);
// 'detachedButton' variable still holds the element — it can't be GC'd

// FIX
detachedButton = null; // release the reference
```

**3. Closures accidentally capturing large objects:**
```js
// LEAK — the closure captures the entire 'heavyData'
function process(heavyData) {
    const id = heavyData.id; // only need the id
    return function() {
        return id; // but closure traps 'heavyData' in scope
    };
}

// FIX — extract only what you need
function process(heavyData) {
    const id = heavyData.id;
    heavyData = null; // allow GC
    return function() { return id; };
}
```

**4. Listeners not removed:**
```js
// LEAK — listeners pile up each time component mounts
function init() {
    window.addEventListener('resize', handleResize);
}

// FIX — always pair add with remove
function init() {
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
}
```

**5. Global variables:**
```js
// LEAK — accidental global (missing 'let'/'const'/'var')
function fn() {
    leaked = "this is global now"; // goes on window object
}
```

#### Detection tools:

- **Chrome DevTools → Memory tab** — take heap snapshots before/after an action; compare to find growing retained objects
- **Performance Monitor** — watch JS Heap Size over time; it should drop after GC cycles
- **`performance.memory`** (Chrome only) — `usedJSHeapSize`, `totalJSHeapSize`
- **Node.js** — `process.memoryUsage()`, `--inspect` flag with Chrome DevTools

---

## Question 8 — Explain Proxy and Reflect. Build a reactive system.

### Question
What are `Proxy` and `Reflect`? Implement a simple reactive/observable object that automatically runs effects when properties change (like Vue 3's reactivity system).

### Answer

**`Proxy`** wraps an object and intercepts fundamental operations: property access (`get`), assignment (`set`), deletion (`deleteProperty`), function calls (`apply`), and more.

**`Reflect`** provides the default implementation of all proxy-interceptable operations — use it inside handlers to preserve normal behaviour.

```js
// Simple reactive system
const effects = new Map(); // property → Set of effect functions
let activeEffect = null;

function reactive(target) {
    return new Proxy(target, {
        get(obj, key) {
            // Track: register the currently-running effect as a dependency
            if (activeEffect) {
                if (!effects.has(key)) effects.set(key, new Set());
                effects.get(key).add(activeEffect);
            }
            return Reflect.get(obj, key);
        },

        set(obj, key, value) {
            const result = Reflect.set(obj, key, value);
            // Trigger: run all effects that depend on this property
            if (effects.has(key)) {
                effects.get(key).forEach(effect => effect());
            }
            return result;
        }
    });
}

function watchEffect(fn) {
    activeEffect = fn;
    fn(); // run immediately to collect dependencies
    activeEffect = null;
}

// Usage
const state = reactive({ count: 0, name: "Hamed" });

watchEffect(() => {
    console.log(`Count is: ${state.count}`);
});
// logs "Count is: 0" immediately

state.count = 1; // logs "Count is: 1" automatically
state.count = 2; // logs "Count is: 2" automatically
state.name = "Ali"; // no log — name has no watchers
```

#### Other powerful Proxy use cases:

```js
// Validation proxy
function validated(target, schema) {
    return new Proxy(target, {
        set(obj, key, value) {
            if (schema[key] && !schema[key](value)) {
                throw new TypeError(`Invalid value for ${key}: ${value}`);
            }
            return Reflect.set(obj, key, value);
        }
    });
}

const user = validated({}, {
    age: v => typeof v === 'number' && v >= 0 && v <= 150,
    name: v => typeof v === 'string' && v.length > 0
});

user.name = "Alice"; // OK
user.age = 25;       // OK
user.age = -5;       // TypeError: Invalid value for age: -5
```

---

## Question 9 — What is the Execution Context and Scope Chain?

### Question
Explain what an Execution Context is, what it contains, and how the scope chain is formed. How does JavaScript resolve variable names?

### Answer

An **Execution Context (EC)** is the environment in which JavaScript code is evaluated and executed. Every time a function is called, a new EC is created and pushed onto the call stack.

#### Every Execution Context contains:

1. **Variable Environment** — stores `var` declarations, function declarations (hoisted)
2. **Lexical Environment** — stores `let`, `const`, inner function declarations; includes reference to outer environment
3. **`this` binding** — determined by how the function was called

#### The Global Execution Context:

Created when the script first runs. Contains all global variables and functions. `this` = `window` (browser) or `global` (Node.js).

#### Scope Chain formation:

```js
const global = "G";

function outer() {
    const x = "X";

    function middle() {
        const y = "Y";

        function inner() {
            const z = "Z";
            console.log(z);      // found in inner's own scope
            console.log(y);      // found in middle's scope
            console.log(x);      // found in outer's scope
            console.log(global); // found in global scope
            console.log(w);      // ReferenceError — not in chain
        }

        inner();
    }

    middle();
}

outer();
```

The scope chain for `inner` is: `inner → middle → outer → global → null`

Variable resolution walks **outward** — never inward. A function can see its ancestors' variables but not its siblings' or children's.

#### Lexical scoping — defined at write time, not call time:

```js
const x = "global";

function a() {
    const x = "a";
    b(); // calls b — but b's scope chain goes to global, not to a
}

function b() {
    console.log(x); // "global" — not "a"
    // b's outer scope is global (where it was defined),
    // not a's scope (where it was called from)
}

a();
```

This is called **lexical (static) scoping** — the scope chain is determined by the source code structure, not the call stack.

---

## Question 10 — What are Symbols and how are they used for metaprogramming?

### Question
Explain `Symbol`, well-known symbols (`Symbol.iterator`, `Symbol.toPrimitive`, etc.), and how they enable metaprogramming in JavaScript.

### Answer

A **Symbol** is a guaranteed-unique, immutable primitive value. No two Symbols are ever equal, even with the same description.

```js
const s1 = Symbol("id");
const s2 = Symbol("id");
s1 === s2; // false — always unique

// Global symbol registry (shared across realms)
const g1 = Symbol.for("shared");
const g2 = Symbol.for("shared");
g1 === g2; // true
```

#### Symbols as non-colliding property keys:

```js
// Libraries can add metadata without risk of name collision
const META = Symbol("metadata");

class EventEmitter {
    constructor() {
        this[META] = { listeners: {} }; // hidden from for...in, JSON.stringify
    }

    on(event, fn) {
        const meta = this[META];
        meta.listeners[event] = meta.listeners[event] || [];
        meta.listeners[event].push(fn);
    }
}
```

Symbol keys are **not enumerable** — they won't show up in `for...in` loops or `Object.keys()`. Use `Object.getOwnPropertySymbols()` to find them.

#### Well-Known Symbols — metaprogramming hooks:

**`Symbol.iterator`** — make any object iterable:

```js
class Range {
    constructor(start, end) {
        this.start = start;
        this.end   = end;
    }

    [Symbol.iterator]() {
        let current = this.start;
        const end   = this.end;
        return {
            next() {
                if (current <= end) {
                    return { value: current++, done: false };
                }
                return { value: undefined, done: true };
            }
        };
    }
}

const range = new Range(1, 5);
[...range];              // [1, 2, 3, 4, 5]
for (const n of range)  // works in for...of
Array.from(range);       // [1, 2, 3, 4, 5]
```

**`Symbol.toPrimitive`** — control type coercion:

```js
class Money {
    constructor(amount, currency) {
        this.amount   = amount;
        this.currency = currency;
    }

    [Symbol.toPrimitive](hint) {
        if (hint === "number") return this.amount;
        if (hint === "string") return `${this.amount} ${this.currency}`;
        return this.amount; // "default"
    }
}

const price = new Money(42, "USD");
`Price: ${price}`;  // "Price: 42 USD" (string hint)
price * 2;          // 84  (number hint)
price + 0;          // 42  (default hint)
```

**Other well-known symbols:** `Symbol.hasInstance` (control `instanceof`), `Symbol.species` (subclass construction), `Symbol.asyncIterator` (async iteration), `Symbol.toStringTag` (control `Object.prototype.toString`).

---

## Question 11 — Implement `Promise.all`, `Promise.race`, `Promise.allSettled` from scratch.

### Question
Implement these three Promise combinators without using the built-in versions.

### Answer

```js
// Promise.all — resolves when ALL resolve, rejects on first rejection
function promiseAll(promises) {
    return new Promise((resolve, reject) => {
        if (promises.length === 0) return resolve([]);

        const results = new Array(promises.length);
        let remaining = promises.length;

        promises.forEach((promise, index) => {
            Promise.resolve(promise).then(value => {
                results[index] = value;  // preserve order
                remaining--;
                if (remaining === 0) resolve(results);
            }).catch(reject);           // first rejection wins
        });
    });
}

// Promise.race — settles with the first promise to settle (resolve OR reject)
function promiseRace(promises) {
    return new Promise((resolve, reject) => {
        promises.forEach(promise => {
            Promise.resolve(promise).then(resolve).catch(reject);
        });
    });
}

// Promise.allSettled — waits for ALL, never rejects, returns status objects
function promiseAllSettled(promises) {
    return new Promise(resolve => {
        if (promises.length === 0) return resolve([]);

        const results = new Array(promises.length);
        let remaining = promises.length;

        promises.forEach((promise, index) => {
            Promise.resolve(promise)
                .then(value => {
                    results[index] = { status: "fulfilled", value };
                })
                .catch(reason => {
                    results[index] = { status: "rejected", reason };
                })
                .finally(() => {
                    remaining--;
                    if (remaining === 0) resolve(results);
                });
        });
    });
}

// Promise.any — resolves on first fulfillment, rejects if ALL reject
function promiseAny(promises) {
    return new Promise((resolve, reject) => {
        if (promises.length === 0) return reject(new AggregateError([], "All promises were rejected"));

        const errors = new Array(promises.length);
        let rejectedCount = 0;

        promises.forEach((promise, index) => {
            Promise.resolve(promise).then(resolve).catch(reason => {
                errors[index] = reason;
                rejectedCount++;
                if (rejectedCount === promises.length) {
                    reject(new AggregateError(errors, "All promises were rejected"));
                }
            });
        });
    });
}
```

#### Key observations:

- `Promise.all` preserves **order** of results (use index, not push)
- `Promise.race` doesn't "cancel" losers — they still run but their results are ignored
- `Promise.allSettled` never rejects — always useful when you need all results regardless of failure
- Wrapping with `Promise.resolve(promise)` handles non-Promise values gracefully

---

## Question 12 — What is Structural Sharing and Immutability in JavaScript?

### Question
Why is immutability important in modern JavaScript applications? What is structural sharing and how do libraries like Immer implement efficient immutable updates?

### Answer

**Immutability** means never modifying data in place — instead, create new data with the changes applied. This is foundational to React's rendering model, Redux, and functional programming.

#### Why immutability matters:

```js
// Mutable (problematic)
const state = { count: 0, items: [1, 2, 3] };
const newState = state;
newState.count = 1;
state === newState; // true — same reference!
// React can't detect the change — no re-render

// Immutable (correct)
const state = { count: 0, items: [1, 2, 3] };
const newState = { ...state, count: 1 };
state === newState; // false — new reference
// React detects the change — re-renders
```

#### The problem: naive immutability is expensive:

```js
// Deep clone — O(n) every update, loses sharing
const newState = JSON.parse(JSON.stringify(state));
```

#### Structural sharing — only copy what changed:

```js
const state = {
    user: { name: "Alice", age: 30 },
    settings: { theme: "dark", lang: "en" },
    items: [1, 2, 3]
};

// Only the user object is new — settings and items are SHARED (same reference)
const newState = {
    ...state,
    user: { ...state.user, age: 31 }
};

newState.settings === state.settings; // true — same reference (not copied)
newState.items    === state.items;    // true — same reference
newState.user     === state.user;     // false — new object
```

This is O(depth) instead of O(total nodes).

#### How Immer works internally:

```js
import produce from "immer";

// You write mutating code — Immer makes it immutable
const nextState = produce(state, draft => {
    draft.user.age = 31; // looks like mutation
    draft.items.push(4);
});

// Immer uses Proxy to intercept all mutations on 'draft'
// It records which paths were changed
// Then it structurally rebuilds only the modified branches
// Unchanged branches are shared from the original
```

#### Implementing a simple version:

```js
function update(obj, path, value) {
    if (path.length === 0) return value;
    const [head, ...tail] = path;
    return {
        ...obj,
        [head]: update(obj[head], tail, value)
    };
}

const state = { a: { b: { c: 1 } }, x: 99 };
const next  = update(state, ['a', 'b', 'c'], 42);

next.a.b.c; // 42
next.x;     // 99
next.x === state.x; // true — shared
next.a === state.a; // false — new branch
```

---

## Question 13 — How does JavaScript's Garbage Collector work?

### Question
Explain the mark-and-sweep algorithm. What is generational garbage collection? How does V8 manage memory?

### Answer

JavaScript engines use **automatic memory management** — the programmer allocates memory and the GC reclaims it when no longer needed.

#### Mark-and-Sweep algorithm:

**Phase 1 — Mark:** Starting from "roots" (global object, call stack variables, CPU registers), the GC traverses every reachable object reference and marks it as alive.

**Phase 2 — Sweep:** Any object NOT marked is considered unreachable and its memory is reclaimed.

```
Roots: [global, stack variables]
  ↓
Object A (marked) → Object B (marked) → Object D (marked)
                  → Object C (marked)

Object E — not reachable from any root → SWEPT (freed)
```

#### Generational Hypothesis:

Most objects die young — they're created, used briefly, and become garbage quickly. V8 exploits this:

**Young Generation (Nursery):** New objects allocated here. GC runs frequently (Minor GC / Scavenge). Very fast — only live objects are copied, dead ones simply discarded. Two semi-spaces: objects are copied between them on each GC cycle.

**Old Generation:** Objects that survive multiple Minor GCs are "promoted" here. GC runs infrequently (Major GC / Full Mark-Compact). Uses mark-and-sweep-and-compact.

#### V8-specific optimizations:

- **Incremental Marking** — instead of stopping the world for the full mark phase, V8 marks in small increments between JS execution slices. Reduces pause times.
- **Concurrent Marking** — marking runs on background threads while JS continues on the main thread (V8 since 2017).
- **Lazy Sweeping** — freed pages are swept lazily when memory is needed, not immediately.
- **Hidden Classes (Shapes)** — V8 creates internal "hidden classes" for objects with the same property layout. Adding properties in the same order across instances means they share a hidden class → faster property access.

```js
// Same hidden class (efficient)
function Point(x, y) {
    this.x = x; // always x first
    this.y = y; // always y second
}

// Different hidden classes (inefficient — triggers deoptimization)
const p1 = { x: 1, y: 2 };
const p2 = { y: 2, x: 1 }; // different property order
```

---

## Question 14 — What are Tagged Template Literals?

### Question
Explain tagged template literals. Implement a `sql` tag that sanitizes inputs and an `html` tag that prevents XSS.

### Answer

A **tagged template literal** lets you process a template literal with a function. The tag function receives the string parts and interpolated values as separate arguments.

```js
function tag(strings, ...values) {
    // strings: array of string parts
    // values:  array of interpolated expressions
    console.log(strings); // ["Hello, ", "! You are ", " years old."]
    console.log(values);  // ["Alice", 30]
    return strings.reduce((result, str, i) => {
        return result + str + (values[i] !== undefined ? values[i] : "");
    }, "");
}

const name = "Alice";
const age  = 30;
tag`Hello, ${name}! You are ${age} years old.`;
```

#### HTML sanitization tag (XSS prevention):

```js
function escapeHtml(str) {
    return String(str)
        .replace(/&/g,  "&amp;")
        .replace(/</g,  "&lt;")
        .replace(/>/g,  "&gt;")
        .replace(/"/g,  "&quot;")
        .replace(/'/g,  "&#39;");
}

function html(strings, ...values) {
    return strings.reduce((result, str, i) => {
        const value = values[i - 1];
        // Escape interpolated values — leave string parts raw
        return result + escapeHtml(value) + str;
    });
}

const userInput = '<script>alert("xss")</script>';
const username  = "O'Brien <hacker>";

const safe = html`<p>Welcome, ${username}!</p><div>${userInput}</div>`;
// <p>Welcome, O&#39;Brien &lt;hacker&gt;!</p><div>&lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;</div>
```

#### SQL parameterized query tag:

```js
function sql(strings, ...values) {
    const query  = strings.reduce((q, str, i) => q + `$${i}` + str);
    const params = values;
    return { query, params };
}

const userId = 42;
const status = "active";

sql`SELECT * FROM users WHERE id = ${userId} AND status = ${status}`;
// {
//   query: "SELECT * FROM users WHERE id = $1 AND status = $2",
//   params: [42, "active"]
// }
// Values are never concatenated into the query string — SQL injection impossible
```

#### Other uses: styled-components, GraphQL queries, i18n, logging

---

## Question 15 — Explain `async` Iterators and `for await...of`

### Question
What is the async iteration protocol? Implement an async generator that pages through an API endpoint lazily.

### Answer

The **async iteration protocol** extends the regular iterator protocol for values that arrive asynchronously. An async iterable implements `[Symbol.asyncIterator]()` which returns an object with a `next()` method that returns a **Promise** resolving to `{ value, done }`.

```js
// Async generator — the easiest way to create an async iterable
async function* paginate(baseUrl, pageSize = 10) {
    let page = 1;
    let hasMore = true;

    while (hasMore) {
        const response = await fetch(`${baseUrl}?page=${page}&limit=${pageSize}`);
        const data     = await response.json();

        yield data.items; // yield a page of results

        hasMore = data.hasNextPage;
        page++;
    }
}

// Consume with for await...of
async function processAllUsers() {
    for await (const page of paginate("/api/users", 50)) {
        for (const user of page) {
            await processUser(user); // async processing per user
        }
    }
    console.log("All users processed");
}
```

#### Implementing the protocol manually:

```js
class WebSocketStream {
    constructor(url) {
        this.socket  = new WebSocket(url);
        this.queue   = [];
        this.resolve = null;
        this.done    = false;

        this.socket.onmessage = (e) => {
            if (this.resolve) {
                this.resolve({ value: e.data, done: false });
                this.resolve = null;
            } else {
                this.queue.push(e.data);
            }
        };

        this.socket.onclose = () => {
            this.done = true;
            if (this.resolve) this.resolve({ value: undefined, done: true });
        };
    }

    [Symbol.asyncIterator]() {
        return {
            next: () => {
                if (this.queue.length > 0) {
                    return Promise.resolve({ value: this.queue.shift(), done: false });
                }
                if (this.done) {
                    return Promise.resolve({ value: undefined, done: true });
                }
                return new Promise(resolve => { this.resolve = resolve; });
            }
        };
    }
}

// Usage
async function listen() {
    const stream = new WebSocketStream("wss://example.com/feed");
    for await (const message of stream) {
        console.log("Received:", message);
    }
}
```

#### Pipeline of async generators:

```js
async function* map(iterable, fn) {
    for await (const item of iterable) {
        yield fn(item);
    }
}

async function* filter(iterable, predicate) {
    for await (const item of iterable) {
        if (predicate(item)) yield item;
    }
}

async function* take(iterable, n) {
    let count = 0;
    for await (const item of iterable) {
        if (count++ >= n) break;
        yield item;
    }
}

// Compose lazily
const pipeline = take(
    filter(
        map(paginate("/api/logs"), log => log.message),
        msg => msg.includes("ERROR")
    ),
    100 // first 100 error messages
);

for await (const msg of pipeline) {
    console.log(msg);
}
```

---

## Question 16 — What is the Module System and how does Tree Shaking work?

### Question
Compare CommonJS and ES Modules. Explain static vs dynamic imports. How does tree shaking eliminate dead code?

### Answer

#### CommonJS (CJS) — Node.js traditional:

```js
// require is synchronous, dynamic, runtime
const path = require('path');
const { join } = require('path'); // destructure after loading everything

// Conditional require is possible — resolved at runtime
if (condition) {
    const extra = require('./extra');
}

module.exports = { fn1, fn2 };
```

#### ES Modules (ESM) — modern standard:

```js
// import is static, parsed at compile time
import path from 'path';
import { join, resolve } from 'path'; // engine knows EXACTLY what's used

// Dynamic import — returns a Promise (lazy loading)
const module = await import('./heavy-module.js');

export { fn1, fn2 };
export default mainFn;
```

#### Key differences:

| Feature | CommonJS | ES Modules |
|---|---|---|
| Loading | Synchronous, runtime | Asynchronous, compile-time |
| Binding | Value copy | Live binding (values update) |
| Circular deps | Partial values | Better handled |
| Tree shaking | Not possible | Possible |
| Top-level await | No | Yes |
| Browser native | No (needs bundler) | Yes (type="module") |

#### Live bindings:

```js
// counter.mjs
export let count = 0;
export function increment() { count++; }

// main.mjs
import { count, increment } from './counter.mjs';
console.log(count); // 0
increment();
console.log(count); // 1 — live binding, sees updated value
// With CJS, you'd see 0 — you imported a copy
```

#### How Tree Shaking works:

Bundlers (Rollup, webpack, esbuild) perform **static analysis** of ESM import/export statements. Because imports are static (not computed at runtime), the bundler can build a complete graph of what's used.

```js
// utils.js
export function usedFn()   { return "I am used"; }
export function unusedFn() { return "I am never imported"; }
export const unusedConst = "also dropped";

// main.js
import { usedFn } from './utils.js';
usedFn();
// After tree shaking: unusedFn and unusedConst are gone from the bundle
```

**Conditions for tree shaking to work:**
- Must use ES Modules (not CJS)
- Code must be **side-effect free** — pure functions and pure exports
- Package must declare `"sideEffects": false` in `package.json` (or list files with side effects)
- Bundler must be in production mode

---

## Question 17 — Implement a Debounce and Throttle function from scratch.

### Question
Implement `debounce` and `throttle`. Explain when to use each and add support for `leading` and `trailing` options.

### Answer

#### Debounce — delays execution until activity stops:

```js
function debounce(fn, delay, { leading = false, trailing = true } = {}) {
    let timerId = null;
    let lastArgs = null;
    let leadingCalled = false;

    return function(...args) {
        const context = this;
        lastArgs = args;

        // Leading edge call
        if (leading && !timerId) {
            fn.apply(context, args);
            leadingCalled = true;
        }

        clearTimeout(timerId);

        timerId = setTimeout(() => {
            timerId = null;

            // Trailing edge call — but skip if leading already called with same invocation
            if (trailing && !(leading && leadingCalled)) {
                fn.apply(context, lastArgs);
            }
            leadingCalled = false;
        }, delay);
    };
}

// Usage
const search = debounce(query => {
    console.log("Searching:", query);
}, 300);

// User typing fast — only fires 300ms after they stop
input.addEventListener('input', e => search(e.target.value));
```

#### Throttle — limits to at most once per interval:

```js
function throttle(fn, interval, { leading = true, trailing = true } = {}) {
    let lastTime  = 0;
    let timerId   = null;
    let lastArgs  = null;

    return function(...args) {
        const context = this;
        const now     = Date.now();
        const elapsed = now - lastTime;

        lastArgs = args;

        if (elapsed >= interval && leading) {
            lastTime = now;
            fn.apply(context, args);
        } else if (trailing) {
            clearTimeout(timerId);
            timerId = setTimeout(() => {
                lastTime = leading ? Date.now() : 0;
                timerId  = null;
                fn.apply(context, lastArgs);
            }, interval - elapsed);
        }
    };
}

// Usage
const handleScroll = throttle(() => {
    console.log("Scroll position:", window.scrollY);
}, 100);

window.addEventListener('scroll', handleScroll);
```

#### When to use which:

| Scenario | Pattern | Reason |
|---|---|---|
| Search-as-you-type | Debounce | Wait until user stops typing |
| Form validation on input | Debounce | Avoid validating every keystroke |
| Window resize handler | Debounce | Run once after resize ends |
| Scroll event (analytics) | Throttle | Sample at steady rate |
| Button click (prevent double) | Debounce leading | Fire immediately, ignore repeats |
| Rate limiting API calls | Throttle | Max N calls per second |
| Game input handler | Throttle | Consistent frame rate |

---

## Question 18 — What are Design Patterns in JavaScript?

### Question
Explain and implement: Observer, Singleton, Factory, and Strategy patterns in modern JavaScript.

### Answer

#### Observer Pattern:

```js
class EventEmitter {
    #listeners = new Map();

    on(event, listener) {
        if (!this.#listeners.has(event)) {
            this.#listeners.set(event, new Set());
        }
        this.#listeners.get(event).add(listener);
        return () => this.off(event, listener); // returns unsubscribe fn
    }

    off(event, listener) {
        this.#listeners.get(event)?.delete(listener);
    }

    emit(event, ...args) {
        this.#listeners.get(event)?.forEach(listener => listener(...args));
    }

    once(event, listener) {
        const unsubscribe = this.on(event, (...args) => {
            listener(...args);
            unsubscribe();
        });
    }
}

const emitter = new EventEmitter();
const unsub = emitter.on('data', (d) => console.log("Received:", d));
emitter.emit('data', { id: 1 }); // Received: { id: 1 }
unsub(); // remove listener
```

#### Singleton Pattern:

```js
class Config {
    static #instance = null;
    #settings = {};

    constructor() {
        if (Config.#instance) return Config.#instance;
        Config.#instance = this;
    }

    set(key, value) { this.#settings[key] = value; return this; }
    get(key)        { return this.#settings[key]; }
}

const c1 = new Config();
const c2 = new Config();
c1 === c2; // true — same instance
c1.set('theme', 'dark');
c2.get('theme'); // 'dark'
```

#### Factory Pattern:

```js
class UserFactory {
    static create(type, data) {
        const types = {
            admin:   (d) => ({ ...d, role: 'admin',   permissions: ['read','write','delete'] }),
            editor:  (d) => ({ ...d, role: 'editor',  permissions: ['read','write'] }),
            viewer:  (d) => ({ ...d, role: 'viewer',  permissions: ['read'] }),
        };

        if (!types[type]) throw new Error(`Unknown user type: ${type}`);
        return types[type](data);
    }
}

UserFactory.create('admin',  { name: 'Alice' });
UserFactory.create('viewer', { name: 'Bob' });
```

#### Strategy Pattern:

```js
// Sort strategy — swap algorithms at runtime
const sortStrategies = {
    bubble: (arr) => { /* bubble sort impl */ },
    quick:  (arr) => { /* quicksort impl  */ },
    merge:  (arr) => { /* mergesort impl  */ },
};

class Sorter {
    constructor(strategy = 'quick') {
        this.strategy = sortStrategies[strategy];
    }

    setStrategy(strategy) {
        this.strategy = sortStrategies[strategy];
    }

    sort(arr) {
        return this.strategy([...arr]);
    }
}

const sorter = new Sorter('merge');
sorter.sort([3, 1, 4, 1, 5, 9]);
sorter.setStrategy('quick');
sorter.sort([3, 1, 4, 1, 5, 9]);
```

---

## Question 19 — How do you write performant JavaScript?

### Question
Describe key JavaScript performance techniques: hidden classes, inline caches, avoiding deoptimization, layout thrashing, and efficient DOM updates.

### Answer

#### 1. Consistent object shapes (hidden classes):

```js
// Good — same property order, same hidden class
function createPoint(x, y) { return { x, y }; }
const points = Array.from({ length: 10000 }, (_, i) => createPoint(i, i));

// Bad — different shapes, engine can't optimize
const p1 = { x: 1, y: 2 };
const p2 = { y: 2, x: 1 };    // different order — different hidden class
const p3 = { x: 1, y: 2, z: 3 }; // extra property — different hidden class
```

#### 2. Avoid deoptimization triggers:

```js
// Polymorphic function — handles multiple types, harder for engine to optimize
function process(val) {
    if (typeof val === 'number') return val * 2;
    if (typeof val === 'string') return val.repeat(2);
}

// Monomorphic — one type, highly optimized by JIT
function double(n) { return n * 2; }
```

#### 3. Avoid layout thrashing:

```js
// Bad — read/write/read/write forces multiple reflows
elements.forEach(el => {
    const height = el.offsetHeight;  // READ — forces layout
    el.style.height = height + 10 + 'px'; // WRITE — invalidates layout
    const width = el.offsetWidth;    // READ — forces layout again
    el.style.width = width + 10 + 'px';  // WRITE
});

// Good — batch reads, then batch writes
const measurements = elements.map(el => ({
    height: el.offsetHeight, // READ phase
    width:  el.offsetWidth,
}));
elements.forEach((el, i) => {
    el.style.height = measurements[i].height + 10 + 'px'; // WRITE phase
    el.style.width  = measurements[i].width  + 10 + 'px';
});
```

#### 4. Use DocumentFragment for bulk DOM insertion:

```js
// Bad — triggers reflow for each append
const list = document.getElementById('list');
for (let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    list.appendChild(li); // 1000 reflows!
}

// Good — one reflow at the end
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    fragment.appendChild(li);
}
list.appendChild(fragment); // 1 reflow
```

#### 5. `requestAnimationFrame` for animations:

```js
// Bad — fires regardless of screen refresh rate
setInterval(animate, 16);

// Good — synced to display refresh, pauses when tab is hidden
function animate(timestamp) {
    updatePosition(timestamp);
    requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

#### 6. Web Workers for CPU-intensive work:

```js
// Main thread — stays responsive
const worker = new Worker('heavy-task.js');
worker.postMessage({ data: largeDataset });
worker.onmessage = (e) => console.log("Result:", e.data);

// heavy-task.js (runs in separate thread)
self.onmessage = (e) => {
    const result = processHeavyData(e.data);
    self.postMessage(result);
};
```

---

## Question 20 — What is the Difference Between Compilation and Interpretation? How does V8 JIT work?

### Question
Explain how modern JavaScript engines turn source code into machine code. What are parsing, AST, bytecode, JIT compilation, and optimization/deoptimization?

### Answer

JavaScript is neither purely interpreted nor purely compiled — modern engines like V8 use **Just-In-Time (JIT) compilation**, a hybrid that compiles code during execution.

#### Full pipeline in V8:

```
Source Code (text)
      ↓
[Parser / Scanner]
      ↓
AST (Abstract Syntax Tree)
      ↓
[Ignition — Bytecode Interpreter]
      ↓
Bytecode (runs immediately, gathers profiling data)
      ↓
[TurboFan — Optimizing JIT Compiler]  ← triggered on "hot" code
      ↓
Optimized Machine Code (runs fast)
      ↓ (if assumptions break)
[Deoptimization] → back to Bytecode
```

#### Step 1 — Parsing:

The parser tokenizes source code and builds an **Abstract Syntax Tree (AST)** — a tree representation of the program's structure.

```js
// Source
const x = 1 + 2;

// AST (simplified)
{
  type: "VariableDeclaration",
  kind: "const",
  declarations: [{
    type: "VariableDeclarator",
    id: { type: "Identifier", name: "x" },
    init: {
      type: "BinaryExpression",
      operator: "+",
      left:  { type: "Literal", value: 1 },
      right: { type: "Literal", value: 2 }
    }
  }]
}
```

#### Step 2 — Ignition (Interpreter):

The AST is compiled to **bytecode** — a compact, cross-platform instruction set. Ignition runs the bytecode immediately and collects **profiling data**: which functions run frequently ("hot"), what types are passed to functions.

#### Step 3 — TurboFan (Optimizing Compiler):

Hot functions are passed to TurboFan with type feedback. TurboFan makes **speculative optimizations** based on observed types:

```js
function add(a, b) { return a + b; }

// After seeing 1000 calls with numbers:
// TurboFan generates machine code assuming a and b are always integers
// int_add instruction instead of polymorphic add — 10-100x faster
add(1, 2);   // fast — integer path
add("a", 2); // DEOPTIMIZE — string appeared, assumptions broke
             // Back to Ignition bytecode, recompile with new type profile
```

#### Deoptimization triggers:

- Changing an object's shape (adding properties)
- Calling a function with different argument types
- Using `arguments` object
- `try/catch` around hot code
- `eval()` — cannot be analyzed statically

#### Practical performance tips from knowing V8 internals:

```js
// Initialize all object properties in the constructor
// Good — stable shape
class Opt {
    constructor() {
        this.x = 0;
        this.y = 0;
        this.z = 0; // all props declared upfront
    }
}

// Bad — shape changes, triggers deopt cascade
const obj = {};
obj.x = 1;
obj.y = 2;
obj.z = 3; // each assignment changes the hidden class

// Keep array types consistent
const good = [1, 2, 3, 4];    // PACKED_SMI_ELEMENTS (fastest)
good.push(3.14);               // → PACKED_DOUBLE_ELEMENTS
good.push("str");              // → PACKED_ELEMENTS (slowest, generic)
// Arrays only downgrade, never upgrade — be careful with types
```

---

## Summary Reference

| # | Topic | Core Concept |
|---|---|---|
| 1 | Event Loop | Microtasks drain before macrotasks; call stack → microtask queue → task queue |
| 2 | Prototype Chain | Property lookup walks up `[[Prototype]]` links; `class` is syntax sugar |
| 3 | Generators | Pausable functions with `yield`; foundation of async/await |
| 4 | WeakMap/WeakSet | Weak references allow GC; perfect for private data and DOM metadata |
| 5 | Currying | Transform `f(a,b,c)` → `f(a)(b)(c)`; enables composition |
| 6 | `this` binding | Priority: `new` > explicit > implicit > default; arrow = lexical |
| 7 | Memory Leaks | Forgotten timers, detached DOM, uncleaned listeners — use DevTools heap snapshot |
| 8 | Proxy / Reflect | Intercept fundamental operations; power reactive systems |
| 9 | Execution Context | EC = variable env + lexical env + `this`; scope chain = lexical nesting |
| 10 | Symbols | Unique keys; well-known symbols hook into language mechanics |
| 11 | Promise Internals | Implement `all`, `race`, `allSettled` to understand Promise mechanics |
| 12 | Immutability | Structural sharing: copy only changed branches; Immer uses Proxy |
| 13 | Garbage Collector | Mark-and-sweep; generational GC; V8 uses concurrent incremental marking |
| 14 | Tagged Templates | Tag fn receives `(strings, ...values)`; enables XSS-safe HTML, SQL params |
| 15 | Async Iterators | `Symbol.asyncIterator` + `for await...of` for streaming async data |
| 16 | Modules + Tree Shaking | ESM static analysis enables dead code elimination; live bindings |
| 17 | Debounce / Throttle | Debounce: fires after inactivity; Throttle: fires at steady rate |
| 18 | Design Patterns | Observer, Singleton, Factory, Strategy — fundamental reusable solutions |
| 19 | Performance | Hidden classes, batch DOM, avoid thrashing, Web Workers, rAF |
| 20 | V8 / JIT | Parse → AST → Bytecode → Optimized Machine Code → Deopt if assumptions fail |

---

*These topics represent the depth expected of senior JavaScript engineers. Mastering them means understanding not just what JavaScript does, but why and how at the engine level.*
