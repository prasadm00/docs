# JavaScript Interview Revision — Questions and Answers

This answer bank follows the JavaScript interview question list, from fundamentals through asynchronous behavior, modules, timers, memory, and coding practice. The answers are short enough to rehearse aloud; add your own examples when answering an interviewer.

> **Interview habit:** Give the direct answer first, then a small example, then mention a limitation or trade-off if relevant.

---

## 1. High-priority questions

### 1. What is the difference between `var`, `let`, and `const`?

`var` is function-scoped and can be redeclared; it is initialized to `undefined` during its declaration phase. `let` and `const` are block-scoped and are in the temporal dead zone until their declaration is evaluated. `let` can be reassigned; `const` cannot be reassigned. A `const` object’s properties can still be mutated unless you separately prevent mutation.

### 2. What is hoisting? How does it differ for `var`, `let`, and `const`?

Hoisting is shorthand for declarations being processed before normal statement execution in a scope. A `var` binding is initialized as `undefined`, so reading it before its assignment returns `undefined`. `let` and `const` bindings exist but cannot be accessed before their declaration is evaluated; accessing them throws `ReferenceError`.

### 3. What is the temporal dead zone?

The temporal dead zone (TDZ) is the period from entering a scope until a `let` or `const` declaration is initialized. Accessing that binding during this period throws a `ReferenceError`.

### 4. What are scope and the scope chain?

Scope determines where a variable can be accessed. When JavaScript looks up a variable, it checks the current scope and then outer lexical scopes until it finds the binding or reaches the global scope. This lookup path is the scope chain.

### 5. What is a closure? Give a practical example.

A closure is a function together with access to variables from its surrounding lexical scope, even after that outer function has returned. Closures are useful for private state, callbacks, and function factories.

```js
function makeCounter() {
  let count = 0;
  return () => ++count;
}
const next = makeCounter();
next(); // 1
next(); // 2
```

### 6. Function declaration vs function expression?

A function declaration defines a named function as a declaration and is available according to declaration-hoisting rules. A function expression creates a function value as part of an expression, often assigned to a variable; the variable’s initialization rules determine when it can be used.

### 7. How are arrow functions different from regular functions?

Arrow functions have lexical `this`: they use `this` from the surrounding scope and do not create their own `this`, `arguments`, or constructor behavior. Regular functions get `this` from how they are called and can be constructors. Use arrows for callbacks when lexical `this` is wanted; use regular methods/functions when dynamic `this` or constructor behavior is needed.

### 8. How does `this` behave in regular and arrow functions?

For a regular function, `this` is generally determined by the call site: `obj.method()` uses `obj`; a standalone call has `undefined` in strict mode (or the global object in non-strict scripts); `call`, `apply`, and `bind` can set it. An arrow function captures `this` lexically and cannot have it rebound with `call`, `apply`, or `bind`.

### 9. What is the difference between `==` and `===`?

`===` compares without type coercion. `==` may convert operands before comparing, which can produce surprising results. Prefer `===`; use `==` only when intentionally relying on its coercion rules, such as `value == null` to check both `null` and `undefined`.

### 10. What are JavaScript’s falsy values? Is `"false"` falsy?

Common falsy values are `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. The string `"false"` is truthy because it is a nonempty string. Empty arrays and objects are truthy too.

### 11. What is type coercion?

Type coercion is converting a value from one type to another. Explicit coercion is requested by code, such as `Number("5")`; implicit coercion happens as part of an operation, such as `"5" - 2` producing `3`.

### 12. Why is `NaN !== NaN`? How should you check for `NaN`?

`NaN` represents an invalid numeric result and is defined to compare unequal to every value, including itself. Use `Number.isNaN(value)` to check whether a value is actually `NaN`; unlike global `isNaN`, it does not coerce first.

### 13. How are objects and arrays compared?

By identity/reference, not by contents. Two separately created empty objects are not equal: `{} === {}` is false. If two variables refer to the same object, comparing them with `===` is true.

### 14. Difference between `map`, `filter`, and `reduce`?

`map` transforms each element and returns a same-length array. `filter` selects original elements that pass a condition. `reduce` accumulates values into a final result such as a number, object, or array. Supply an initial accumulator when appropriate, especially for possibly empty arrays.

### 15. Which array methods mutate the original array?

Common mutating methods include `sort`, `reverse`, `splice`, `push`, `pop`, `shift`, and `unshift`. Methods such as `map`, `filter`, `slice`, and `concat` return new arrays. Check individual method behavior rather than assuming all array methods are immutable.

### 16. What is a shallow copy? Why can spread still share nested objects?

A shallow copy duplicates only the outer container. Nested objects remain shared references. For example, `[...users]` creates another array, but both arrays still contain the same user objects. Copy nested structures as needed or use a deliberate deep-copy strategy; `structuredClone` supports many common data types but has limitations and is not suitable for every value.

### 17. What is a Promise? What are its states?

A Promise represents the eventual result of an asynchronous operation. It is pending, then settles as fulfilled with a value or rejected with a reason. A settled Promise does not transition again.

### 18. How does `async/await` work with Promise rejections?

An `async` function always returns a Promise. `await` pauses that async function until the Promise settles; if it rejects, `await` throws the rejection reason at that point, so a surrounding `try/catch` can handle it.

### 19. Why might `try/catch` fail to catch a Promise rejection?

If code creates a Promise but does not `await` it or return it into a handled Promise chain, the rejection occurs later and is not thrown synchronously within the `try` block. Use `await` inside `try/catch`, return the Promise for the caller to catch, or attach `.catch()`.

### 20. What is the JavaScript event loop?

The event loop coordinates execution of the current call stack with queued asynchronous callbacks. After synchronous work finishes, the host environment runs queued jobs according to its scheduling rules. JavaScript engines and hosts such as browsers and Node.js provide related but not identical event-loop details.

### 21. Difference between a microtask and a timer task?

Promise reactions such as `.then()` callbacks are microtasks. Timer callbacks are scheduled as tasks by the host. After the current stack completes, microtasks are processed before the next timer task in common browser and Node.js cases. Exact host phases have additional details.

### 22. Why doesn’t `setTimeout(fn, 0)` run immediately?

It schedules a callback for later; it cannot interrupt the current synchronous call stack. It runs after the stack clears and microtasks are processed, subject to host scheduling and timer clamping.

### 23. Difference between debounce and throttle?

Debounce runs after calls stop for a specified delay, commonly keeping only the latest call. Throttle limits a function to at most a configured frequency, commonly allowing one call per interval. Debounce suits search-as-you-type; throttle suits high-frequency scroll or resize handlers.

### 24. Difference between CommonJS and ES Modules?

CommonJS uses `require()` and `module.exports`/`exports`. ES Modules use `import` and `export`. ESM is the JavaScript standard module format; Node.js supports both, with file extension and package configuration determining module interpretation.

### 25. What causes a JavaScript memory leak if garbage collection is automatic?

Garbage collection removes unreachable objects. A leak occurs when code unintentionally keeps objects reachable—through an unbounded cache, a global reference, a closure, an uncleared timer, or an event listener that was never removed.

---

## 2. JavaScript fundamentals and scope

### 26. What are JavaScript’s primitive types?

`string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, and `null`. Functions and arrays are objects for `typeof` purposes except that `typeof function () {}` returns `"function"`.

### 27. What does `typeof null` return, and why?

It returns `"object"`, a longstanding historical quirk. `null` is still a primitive value; do not infer that it is an object from `typeof`.

### 28. Difference between `undefined` and `null`?

`undefined` commonly indicates a missing/uninitialized value, such as an absent property. `null` is an explicit “no value” marker. The distinction is useful in APIs and update semantics, but should be documented consistently.

### 29. What does “JavaScript is dynamically typed” mean?

A variable is not permanently bound to one declared type; values have types and a variable can later refer to a value of another type. Runtime operations determine behavior, and invalid operations may fail at runtime.

### 30. Difference between global, function, and block scope?

Global scope is accessible broadly in a script/module’s environment; function scope is created by functions and applies to `var`; block scope is created by blocks such as `{}` and applies to `let` and `const`. Modules also have their own scope.

### 31. What happens when a variable is accessed before initialization?

For a `var` declaration, the binding exists and is initialized to `undefined`, so a read before assignment may return `undefined`. For `let`/`const`, a read before initialization throws `ReferenceError` because of the TDZ. Accessing a completely undeclared identifier also throws `ReferenceError`.

### 32. What is strict mode?

Strict mode enables stricter parsing and runtime behavior that helps catch certain mistakes, such as accidental assignment to undeclared variables. ES modules are automatically strict. In modern code, modules and class bodies are strict by default.

### 33. Difference between a primitive value and object reference?

Primitives behave as immutable values: assigning one variable to another copies the value. Objects are accessed through references; assigning an object variable to another copies the reference, so both can observe mutations to the same object.

### 34. How do `call`, `apply`, and `bind` differ?

All can set `this` for a regular function. `call(thisArg, a, b)` invokes immediately with individual arguments. `apply(thisArg, [a, b])` invokes immediately with an argument array-like value. `bind(thisArg, a)` returns a new function with `this` and optionally leading arguments fixed.

### 35. What are first-class functions and higher-order functions?

Functions are first-class values because they can be assigned, passed as arguments, and returned. A higher-order function accepts a function, returns one, or both. `map` and `filter` are common examples.

### 36. What is lexical scope?

Lexical scope means variable access is determined by where code is written, not by where a function is later called. A closure uses this lexical environment to access outer bindings.

---

## 3. Coercion, equality, and operators

### 37. Difference between implicit and explicit coercion?

Explicit coercion is written directly, such as `String(10)` or `Number("10")`. Implicit coercion is performed by JavaScript in an operation or comparison, such as `"10" * 2` becoming `20`.

### 38. What do `Number("")`, `Number(null)`, and `Number(undefined)` return?

`Number("")` is `0`; `Number(null)` is `0`; `Number(undefined)` is `NaN`. For API parsing, treat empty input intentionally instead of assuming it should mean zero.

### 39. Why does `Boolean("false")` return `true`?

Because any nonempty string is truthy. To parse a query-string boolean, compare accepted string values explicitly, such as `"true"` and `"false"`.

### 40. How does `Object.is` differ from `===`?

For most values they behave similarly. `Object.is(NaN, NaN)` is true, while `NaN === NaN` is false. `Object.is(+0, -0)` is false, while `+0 === -0` is true.

### 41. Why can `[] == false` be true while `Boolean([])` is true?

They use different conversion rules. In boolean context, an array is truthy. In loose equality, `false` becomes `0`; the array converts to an empty string, which then converts to `0`, yielding `0 == 0`.

### 42. What do `||`, `&&`, and `??` return?

They return operand values, not necessarily booleans. `||` returns the first truthy operand or the last operand. `&&` returns the first falsy operand or the last operand. `??` returns the right operand only when the left is `null` or `undefined`.

### 43. When use `??` instead of `||`?

Use `??` when values such as `0`, `false`, or `""` are valid and should not trigger a fallback. Use `||` when any falsy value should select the fallback.

### 44. What does `+` do when one operand is a string?

It can concatenate strings: `"5" + 2` becomes `"52"`. Other arithmetic operators such as `-`, `*`, and `/` generally coerce operands numerically, so `"5" - 2` becomes `3`.

### 45. How do `parseInt("123px")` and `Number("123px")` differ?

`parseInt("123px")` parses the leading integer and returns `123`. `Number("123px")` requires the whole string to represent a number and returns `NaN`. Use `Number` when the entire input should be numeric.

---

## 4. Functions, objects, and arrays

### 46. What does it mean that functions are objects in JavaScript?

Functions are callable objects: they can be stored in variables, passed around, and have properties. They also have function-specific internal behavior, so “functions are objects” does not mean every object is callable.

### 47. What is a prototype?

A prototype is an object from which another object can inherit properties. JavaScript property lookup checks the object itself, then its prototype chain.

### 48. How does prototypal inheritance work?

If a property is not found directly on an object, JavaScript looks up its prototype, then that prototype’s prototype, until it finds the property or reaches `null`. This chain enables shared methods and inheritance behavior.

### 49. How do JavaScript classes relate to prototypes?

`class` syntax is a clearer syntax over JavaScript’s prototype-based object model. Instance methods are typically stored on the class prototype; the constructor initializes instance state. Classes do not change the language into classical inheritance semantics internally.

### 50. What is destructuring? How are rest and spread different?

Destructuring extracts values into variables, such as `const { id } = device`. Spread expands iterable/object properties into another expression, such as `[...items]` or `{ ...user }`. Rest collects remaining values, such as `function f(...args)` or `const { id, ...rest } = obj`.

### 51. What is optional chaining?

`?.` safely stops property access when the value before it is `null` or `undefined`, returning `undefined` instead of throwing. It does not validate that the final value has the expected type.

### 52. How would you group an array of objects by a property?

Use `reduce` to build an object or `Map`, creating an array for each key and pushing each item into it.

```js
function groupBy(items, key) {
  return items.reduce((groups, item) => {
    const group = item[key];
    (groups[group] ??= []).push(item);
    return groups;
  }, {});
}
```

For untrusted or special keys, a `Map` can avoid object-key edge cases.

### 53. How would you remove duplicate objects by ID?

Track seen IDs in a `Set` and filter, preserving the first occurrence:

```js
function uniqueById(items) {
  const seen = new Set();
  return items.filter((item) => {
    if (seen.has(item.id)) return false;
    seen.add(item.id);
    return true;
  });
}
```

### 54. Why does default `Array.sort()` produce unexpected numeric ordering?

By default, `sort()` converts elements to strings and compares lexicographically. Use a numeric comparator such as `(a, b) => a - b` for ascending numeric order.

### 55. How do you sort without changing the original?

Copy first, then sort: `const sorted = [...items].sort(compare)`. `sort()` itself mutates the array on which it is called.

### 56. When use `Map` instead of a plain object?

Use `Map` for key-value storage with arbitrary key types, explicit `get/set/has` methods, predictable iteration, and a `size` property. Use a plain object for simple records with string keys and JSON-shaped data. Be mindful of prototype-related keys when using objects as dictionaries.

### 57. What are `Set`, `WeakMap`, and `WeakSet` used for?

`Set` stores unique values strongly and is iterable. `WeakMap` stores object keys weakly and associates metadata with objects without keeping those keys alive by itself; it is not iterable and has no `size`. `WeakSet` weakly tracks objects, also without iteration or size. Weak collections are not general replacements for normal collections.

---

## 5. Asynchronous JavaScript

### 58. What problem do Promises solve?

Promises represent completion or failure of asynchronous work, allowing chaining and centralized error propagation instead of deeply nested callbacks. They do not make CPU-heavy synchronous code non-blocking.

### 59. How do errors propagate through a Promise chain?

A rejection skips fulfillment handlers until a rejection handler is found. A throw inside `.then()` turns that chain into a rejection, which can be handled by a later `.catch()`. A `.catch()` can itself throw or return a rejected Promise.

### 60. What happens when a Promise executor throws?

The Promise constructor runs its executor synchronously and converts a thrown exception into a rejected Promise.

### 61. What happens when a `.then()` callback throws?

The Promise returned by `.then()` rejects with that thrown error, and a later `.catch()` in the chain can handle it.

### 62. Difference between `Promise.all`, `allSettled`, `race`, and `any`?

- `Promise.all`: fulfills when all fulfill; rejects as soon as one rejects.
- `Promise.allSettled`: waits for all to settle and returns each outcome.
- `Promise.race`: settles with the first Promise to settle, fulfillment or rejection.
- `Promise.any`: fulfills with the first fulfillment; rejects with `AggregateError` if all reject.

They do not automatically cancel the other operations when one result settles.

### 63. What does `await` do when a Promise rejects?

It throws the rejection reason at the `await` expression inside the async function. A nearby `try/catch` can handle it; otherwise the async function’s returned Promise rejects.

### 64. What if you call an async function without awaiting or catching it?

The caller receives a Promise. If it rejects and no handler is attached, it may become an unhandled rejection. Attach `.catch()`, await it within a handled context, or return the Promise to a caller that handles it.

### 65. Why doesn’t outer `try/catch` catch a later `setTimeout` error?

The callback runs after the current call stack and after the `try/catch` has completed. Put a `try/catch` inside the callback or represent the async operation as a Promise and reject it on failure.

### 66. How can you convert a callback API to a Promise API?

Wrap the callback API in a Promise and call `resolve` on success and `reject` on failure. In Node.js, `util.promisify` can adapt many error-first callback functions.

```js
function wait(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}
```

### 67. Difference between concurrency and parallelism in JavaScript?

Concurrency means multiple tasks make progress over overlapping time, often through asynchronous I/O. Parallelism means tasks execute at the same instant on different execution resources. A single JavaScript thread can coordinate concurrent I/O without running JavaScript statements in parallel; worker threads or other runtimes can enable parallel CPU work.

---

## 6. Errors and reliability

### 68. Common JavaScript error types?

`TypeError` means an operation was used with an incompatible value; `ReferenceError` means an identifier is unavailable; `SyntaxError` means parsing failed; `RangeError` means a value is outside an allowed range. These are common built-in error classes, not an exhaustive list.

### 69. Why throw an `Error` object instead of a string?

An `Error` provides standardized fields such as `name`, `message`, and usually a stack trace, making logging and debugging clearer. Custom error classes can add stable codes and metadata.

### 70. What does `finally` do?

A `finally` block runs after `try`/`catch` whether the operation succeeded or threw, commonly for cleanup. It normally does not handle the error; the error continues after cleanup unless control flow inside `finally` changes it.

### 71. Why can returning from `finally` be dangerous?

A `return` in `finally` overrides a prior `return` and can suppress a thrown error. Use `finally` for cleanup, not for changing the function’s result.

### 72. What is `Error.cause` useful for?

It preserves the lower-level error when wrapping it with higher-level context, such as converting a database timeout into “failed to create device record” while retaining the original cause for diagnosis. Runtime support depends on the JavaScript environment/version.

### 73. When create a custom error class?

When callers need to classify failures reliably—such as validation, not found, conflict, or external-service errors—and handle them differently. Use stable codes/classes rather than comparing human-readable messages.

### 74. Operational error vs programmer error?

An operational error is an expected failure in a correctly functioning system, such as a timeout or invalid input. A programmer error is a bug or incorrect assumption. Operational errors need deliberate handling; programmer errors need fixing and may justify stopping/restarting a process rather than hiding the failure.

### 75. Unhandled rejection vs uncaught exception?

An unhandled rejection is a rejected Promise without a rejection handler attached in time. An uncaught exception is a thrown error that escapes the synchronous call stack without a catch. In Node.js, process-level listeners are last-resort monitoring/cleanup mechanisms, not normal business error handling; exact process behavior depends on Node.js version and configuration.

---

## 7. Modules

### 76. What is a JavaScript module, and why use modules?

A module is a unit of code with its own scope that can export selected values for other modules to use. Modules organize responsibilities, support reuse, and reduce global namespace pollution.

### 77. Difference between `module.exports` and `exports`?

`module.exports` is the value CommonJS `require()` returns. `exports` initially references `module.exports` as a shortcut. Adding properties to `exports` works while that reference remains; replacing `module.exports` changes the exported value.

### 78. Why does assigning directly to `exports` often fail?

`exports = someValue` only reassigns the local shortcut variable; it does not replace `module.exports`. Use `module.exports = someValue` to export a single function/object, or add properties to `exports`/`module.exports` for named members.

### 79. What is module scope?

Top-level declarations in a module are local to that module unless exported. They are not automatically global variables.

### 80. What is CommonJS module caching?

After a CommonJS module is loaded and evaluated, Node caches it by resolved filename. Requiring the same resolved module again normally returns its cached exports rather than rerunning its top-level code. Mutable state in the module is therefore shared among importers in that process.

### 81. What is a circular dependency?

A circular dependency occurs when module A loads B and B loads A, directly or indirectly. One module may be observed before it has finished initializing, producing partial exports or fragile initialization order. Refactor shared logic or use dependency injection when practical.

### 82. Named exports vs default exports?

Named exports expose values by name and are imported using braces, with names matching or aliased. A module can have multiple named exports. A default export represents a primary value and is imported without braces; the importer chooses its local name.

### 83. What is dynamic `import()`?

`import()` loads a module dynamically and returns a Promise for its module namespace object. It is useful for conditional loading, lazy loading, and plugin systems. It uses the ESM loader; interoperability details depend on Node’s module mode.

### 84. What are `__dirname` and `__filename`?

In CommonJS, `__dirname` is the current module’s directory and `__filename` is its full file path. They are not provided as built-in variables in ESM; ESM code commonly derives paths from `import.meta.url`.

---

## 8. Timers, memory, and practical reasoning

### 85. How do `setTimeout` and `setInterval` differ?

`setTimeout` schedules a callback once after a minimum delay. `setInterval` schedules repeated callbacks until cleared. Neither guarantees exact timing; execution waits for the event loop and an available call stack.

### 86. How do `clearTimeout` and `clearInterval` work?

They cancel work scheduled by the matching timer function using the timer identifier returned when scheduling. Use the ID returned by `setTimeout` with `clearTimeout`, and the ID returned by `setInterval` with `clearInterval`.

### 87. Why can a timer run later than its requested delay?

The delay is a minimum, not a deadline. A busy call stack, CPU-heavy synchronous code, other event-loop work, or host scheduling can postpone callback execution.

### 88. Why can `var` in a timer loop print the same value repeatedly while `let` prints different values?

`var` creates one function-scoped binding shared by all callbacks; the callbacks execute after the loop and observe its final value. A `let` declaration in a `for` loop creates a per-iteration binding, so each callback closes over that iteration’s value.

### 89. How can a closure keep data in memory?

A reachable function retains access to variables from its lexical environment. If that closure references a large object, the object remains reachable while the closure remains reachable, so the garbage collector cannot reclaim it.

### 90. How can intervals or event listeners cause memory leaks?

The timer or event emitter keeps a reference to its callback. If that callback closes over objects, those objects remain reachable. Clear intervals/timeouts and remove listeners when their work is no longer needed.

### 91. What does garbage collection use to decide whether an object can be collected?

Reachability. The collector starts from roots such as globals and active execution state, follows references, and can reclaim objects that are unreachable. The exact algorithms are engine-specific.

### 92. How can an unbounded in-memory cache cause a backend problem?

The cache retains every stored key/value, so memory grows with traffic and old data remains reachable. Add eviction, TTL, size limits, or an external cache with a controlled retention policy.

### 93. How would you investigate steadily increasing Node.js memory usage?

Check whether the growth is heap, external memory, or buffers using `process.memoryUsage()`. Reproduce under representative load, compare snapshots or heap profiles, inspect retained objects and references, and look for unbounded collections, timers, listeners, closures, module-level state, or request data retained globally. Fix the owning reference and verify memory behavior under load.

---

## 9. Coding-practice questions with sample answers

### 94. Predict a `var`/`let` timer loop

```js
for (var i = 1; i <= 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```

**Answer:** `4`, `4`, `4`. All callbacks close over one `var` binding, and the loop ends with `i === 4` before callbacks run.

With `let i`, output is `1`, `2`, `3` because each iteration has its own binding.

### 95. Predict coercion output

```js
console.log("5" + 2);
console.log("5" - 2);
console.log(Boolean("false"));
console.log([] == false);
```

**Answer:**

```text
52
3
true
true
```

`+` concatenates when string conversion applies; `-` converts numerically; nonempty strings and arrays are truthy; loose equality applies coercion.

### 96. Implement `groupBy`

```js
function groupBy(items, key) {
  return items.reduce((groups, item) => {
    const groupKey = item[key];
    if (!Object.hasOwn(groups, groupKey)) groups[groupKey] = [];
    groups[groupKey].push(item);
    return groups;
  }, Object.create(null));
}
```

`Object.create(null)` avoids inheriting object-prototype keys for a dictionary. If keys are not strings or you want Map semantics, return a `Map` instead.

### 97. Implement `countBy`

```js
function countBy(items, key) {
  const counts = new Map();
  for (const item of items) {
    const value = item[key];
    counts.set(value, (counts.get(value) ?? 0) + 1);
  }
  return counts;
}
```

### 98. Remove duplicate objects by ID

```js
function uniqueById(items) {
  const seen = new Set();
  return items.filter((item) => {
    if (seen.has(item.id)) return false;
    seen.add(item.id);
    return true;
  });
}
```

This keeps the first item for each ID. If later duplicates should replace earlier values, use a `Map` and define that rule explicitly.

### 99. Flatten a nested array

Built-in:

```js
const flattened = nested.flat(Infinity);
```

Recursive interview implementation:

```js
function flatten(items) {
  const result = [];
  for (const item of items) {
    if (Array.isArray(item)) result.push(...flatten(item));
    else result.push(item);
  }
  return result;
}
```

For very deeply nested arrays, recursion depth may be a limitation; an explicit stack can avoid call-stack overflow.

### 100. Sort without mutating

```js
const sorted = [...numbers].sort((a, b) => a - b);
```

For descending numeric order, use `(a, b) => b - a`. For strings, use `localeCompare` when locale-aware ordering is desired.

### 101. Implement debounce preserving `this` and arguments

```js
function debounce(fn, delay) {
  let timerId;
  return function (...args) {
    const context = this;
    clearTimeout(timerId);
    timerId = setTimeout(() => fn.apply(context, args), delay);
  };
}
```

The closure retains `timerId`; each call cancels the previous timer, so only the final call runs after the quiet period.

### 102. Implement a basic leading throttle

```js
function throttle(fn, delay) {
  let lastCall = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastCall < delay) return;
    lastCall = now;
    return fn.apply(this, args);
  };
}
```

This allows a call immediately when the delay has elapsed. Other throttle contracts may include a trailing call; clarify behavior before implementing.

### 103. Handle a rejected Promise with `async/await`

```js
async function loadDevice(id) {
  try {
    return await getDevice(id);
  } catch (error) {
    logger.error({ error, id });
    throw error;
  }
}
```

If the caller should handle the error, rethrow it or return a deliberate result. Do not silently swallow errors.

### 104. Find and fix a missed rejection

Problem:

```js
async function run() {
  try {
    getDevice("d1");
  } catch (error) {
    console.error(error);
  }
}
```

Fix:

```js
async function run() {
  try {
    await getDevice("d1");
  } catch (error) {
    console.error(error);
  }
}
```

Without `await`, the `try` only covers Promise creation, not its later rejection.

### 105. Find a memory leak

Problem:

```js
const requests = [];
function handleRequest(req) {
  requests.push(req);
}
```

**Answer:** The global array retains every request object and everything reachable from it. Store only necessary fields, use bounded retention, and remove entries when no longer needed.

---

## 10. How to revise this bank

1. First answer questions 1–25 aloud without notes.
2. Mark each as **Confident**, **Needs practice**, or **Revisit**.
3. For every missed question, explain the correct answer in your own words and write a tiny code example.
4. Practise the Promise/event-loop questions separately from synchronous coercion questions.
5. Solve coding questions 96–105 without copying, then compare behavior and edge cases.
6. Repeat missed questions after 1 day, 3 days, 7 days, 14 days, and 30 days.

**Interview-ready standard:** You can state the rule, demonstrate it with a short example, explain a common failure mode, and connect it to backend code where appropriate.
