# JavaScript Scope & Lexical Environment

## 1. What is Scope?

Scope determines where variables and functions can be accessed in JavaScript.

In simple words, **Scope defines the accessibility of variables and functions in different parts of the code.**

```js
const name = "Utkarsh";

function greet() {
    const message = "Hello";
    console.log(name); // Accessible
    console.log(message); // Accessible
}

greet();

console.log(name); // Accessible
console.log(message); // ReferenceError
```

The `name` variable is globally accessible, while `message` is accessible only inside the `greet()` function.

---

## 2. Types of Scope in JavaScript

### A. Global Scope

Variables declared outside functions and blocks are generally available throughout their relevant script or module environment.

```js
const username = "Utkarsh";

function display() {
    console.log(username);
}

display(); // Utkarsh
```

### B. Function Scope

Variables declared inside a function are accessible only within that function and its nested scopes.

```js
function test() {
    var age = 24;
    let name = "Utkarsh";

    console.log(age);
    console.log(name);
}

test();

console.log(age); // ReferenceError
```

### C. Block Scope

A block is code enclosed within `{}`.

Variables declared using `let` and `const` are block-scoped.

```js
{
    let a = 10;
    const b = 20;
    var c = 30;
}

console.log(a); // ReferenceError
console.log(b); // ReferenceError
console.log(c); // 30
```

Remember:
- `let` → Block scoped
- `const` → Block scoped
- `var` → Function scoped, not block scoped

### D. Module Scope

In JavaScript ES Modules, each module has its own scope.

Variables declared inside a module are not automatically accessible in other modules. We use `export` and `import` to share them.

**user.js**

```js
const username = "Utkarsh";

function greet() {
    console.log("Hello " + username);
}

export { greet };
```

**app.js**

```js
import { greet } from "./user.js";

greet(); // Hello Utkarsh
```

Without exporting and importing, `greet` cannot be directly accessed from `app.js`.

---

## 3. What is Lexical Scope?

Lexical Scope means the accessibility of variables is determined by where a function is defined in the source code, not where it is called.

```js
const name = "Global";

function outer() {
    const age = 24;

    function inner() {
        console.log(name);
        console.log(age);
    }

    inner();
}

outer();
```

Output:

```text
Global
24
```

The `inner()` function can access variables from its own scope, its outer function scope, and the global scope.

**Important:** JavaScript follows lexical scoping, not dynamic scoping.

### Lexical Scope Example

```js
const name = "Global";

function printName() {
    console.log(name);
}

function user() {
    const name = "Utkarsh";
    printName();
}

user();
```

Output:

```text
Global
```

Why?

Because `printName()` was defined in the global scope. Its lexical environment is connected to the global environment, not the environment of the function that calls it.

---

## 4. What is a Lexical Environment?

A Lexical Environment is a specification concept JavaScript uses to represent the association between identifiers and their values, along with a reference to an outer environment.

Conceptually, it has two important parts:

1. **Environment Record:** Stores the bindings (variables and functions) belonging to that environment.
2. **Outer Environment Reference:** Refers to the enclosing lexical environment.

Example:

```js
const a = 10;

function outer() {
    const b = 20;

    function inner() {
        const c = 30;

        console.log(a, b, c);
    }

    inner();
}

outer();
```

Conceptually, the environment structure looks like this:

```text
Global Environment
    a = 10
        |
        v
outer() Environment
    b = 20
        |
        v
inner() Environment
    c = 30
```

Each inner environment has a reference to its outer environment.

---

## 5. What is the Scope Chain?

The Scope Chain is the mechanism used to resolve variable references by searching the current lexical environment and then its outer environments.

Example:

```js
const a = 10;

function outer() {
    const b = 20;

    function inner() {
        const c = 30;

        console.log(a);
        console.log(b);
        console.log(c);
    }

    inner();
}

outer();
```

Output:

```text
10
20
30
```

How does JavaScript find these variables?

When `inner()` accesses `a`:

1. JavaScript searches for `a` in the inner environment.
2. It does not find it.
3. It follows the outer environment reference.
4. It searches the `outer()` environment.
5. It still does not find it.
6. It searches the global environment.
7. It finds `a = 10`.

If an identifier cannot be resolved in any accessible environment, reading it throws a `ReferenceError`.

---

## 6. Variable Shadowing

Variable Shadowing occurs when a variable declared in an inner scope has the same name as a variable in an outer scope.

The inner variable takes precedence when accessed from that inner scope.

```js
const name = "Global";

function outer() {
    const name = "Outer";

    function inner() {
        const name = "Inner";

        console.log(name);
    }

    inner();
}

outer();
```

Output:

```text
Inner
```

Why?

JavaScript searches the current scope first. It finds `name = "Inner"` and does not need to search the outer scopes.

The outer variables remain unchanged.

---

## 7. Illegal Shadowing

Illegal Shadowing occurs when a declaration using `var` conflicts with an existing lexical declaration in the same relevant scope.

Example:

```js
let a = 10;

{
    var a = 20;
}
```

Output:

```text
SyntaxError: Identifier 'a' has already been declared
```

Why?

- `let` is block-scoped.
- `var` is not block-scoped.
- The `var a` declaration attempts to declare `a` in the enclosing variable scope.
- This conflicts with the existing lexical declaration.

### Valid Example

```js
var a = 10;

{
    let a = 20;
    console.log(a);
}

console.log(a);
```

Output:

```text
20
10
```

This is valid because the `let` variable is restricted to its own block.

---

## 8. Difference Between Scope Chain and Call Stack

| Call Stack | Scope Chain |
|---|---|
| Manages function execution. | Resolves variable references. |
| Follows LIFO (Last In, First Out). | Searches current and outer lexical environments. |
| Tracks active execution contexts. | Follows outer environment references. |
| Related to function execution. | Related to lexical scope and variable accessibility. |

### Example

```js
let a = 10;

function outer() {
    let b = 20;

    function inner() {
        console.log(a, b);
    }

    inner();
}

outer();
```

- Call Stack determines which function is currently executing.
- Scope Chain helps `inner()` find `a` and `b`.

**Interview Answer:**

"The Call Stack manages function execution and keeps track of active execution contexts using the LIFO principle. The Scope Chain is used to resolve variable references by searching the current lexical environment and then its outer environments."

---

## 9. Important Interview Questions

### Q1. What is Scope in JavaScript?

Scope defines where variables and functions can be accessed in a program.

### Q2. What is Lexical Scope?

Lexical Scope means variable accessibility is determined by where a function is defined, rather than where it is invoked.

### Q3. What is a Lexical Environment?

A Lexical Environment is a specification concept that associates identifiers with their values and maintains a reference to the outer environment.

### Q4. What is a Scope Chain?

The Scope Chain is the process of resolving variables by searching the current environment and then its outer environments.

### Q5. Does JavaScript follow lexical or dynamic scoping?

JavaScript follows lexical scoping.

### Q6. What is Variable Shadowing?

Variable Shadowing happens when an inner scope declares a variable with the same name as a variable in an outer scope.

### Q7. What is Illegal Shadowing?

Illegal Shadowing occurs when a declaration, such as `var`, conflicts with an existing lexical declaration in the relevant scope.

### Q8. What is the difference between Function Scope and Block Scope?

Function Scope limits a variable to a function, whereas Block Scope limits a variable to a specific block.

### Q9. Can an inner function access variables from its outer function?

Yes. An inner function can access variables from its outer lexical environment through the scope chain.

### Q10. What happens if JavaScript cannot find a variable?

Reading an unresolved identifier generally results in a `ReferenceError`.

---

## 10. Quick Revision

| Concept | Meaning |
|---|---|
| Scope | Defines variable accessibility |
| Global Scope | Accessible throughout the relevant global environment |
| Function Scope | Accessible within a function |
| Block Scope | Accessible within a block |
| Module Scope | Variables are scoped to their module by default |
| Lexical Scope | Scope determined by where code is written |
| Lexical Environment | Stores bindings and an outer environment reference |
| Scope Chain | Searches current and outer environments |
| Shadowing | Inner variable takes precedence over outer variable |
| Illegal Shadowing | Conflicting declarations causing SyntaxError |

---

## Final Takeaway

Remember these three points:

1. **Scope** tells us where a variable can be accessed.
2. **Lexical Environment** maintains variable bindings and the connection to the outer environment.
3. **Scope Chain** helps JavaScript find variables in the current and outer environments.

These concepts are also the foundation for understanding **Closures** in JavaScript.
