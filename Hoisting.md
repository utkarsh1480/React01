
# JavaScript Hoisting

## 1. What is Hoisting?

Hoisting is JavaScript's behavior of processing variable and function declarations before executing the code.

During the creation phase, JavaScript creates bindings for declarations in their respective environments.

Important: Hoisting does not literally move code to the top.

## 2. Memory Creation Phase and Execution Phase

JavaScript execution involves two conceptual phases:

### A. Memory Creation Phase
- JavaScript creates variable and function bindings.
- `var` is initialized with `undefined`.
- `let` and `const` are created but remain uninitialized.
- Function declarations are initialized with their function definitions.

### B. Execution Phase
- JavaScript executes code line by line.
- Variables receive their assigned values.
- Functions are executed when called.

## 3. What are Memory Bindings?

A memory binding is an association between a variable identifier and its value within an environment record.

Example:

```javascript
let name = "Utkarsh";
let age = 24;
```

Here:
- `name` is a binding associated with "Utkarsh".
- `age` is a binding associated with 24.

## 4. Hoisting with var

```javascript
console.log(a);

var a = 10;
```

Output:
```text
undefined
```

Why?

During the creation phase, `var` is initialized with `undefined`.

Conceptually:

```javascript
var a = undefined;
console.log(a);
a = 10;
```

## 5. Hoisting with let and const

```javascript
console.log(a);

let a = 10;
```

Output:
```text
ReferenceError: Cannot access 'a' before initialization
```

Why?

- `let` and `const` are hoisted.
- Their bindings are created during the creation phase.
- But they remain uninitialized until execution reaches their declaration.
- Accessing them before initialization causes a ReferenceError.

## 6. Temporal Dead Zone (TDZ)

TDZ is the period between entering a scope and initializing a `let` or `const` variable.

Example:

```javascript
{
    // TDZ starts
    let a = 10;
    // TDZ ends

    console.log(a); // 10
}
```

Accessing the variable before initialization results in a ReferenceError.

## 7. Why Introduce let and const?

They were introduced to make variable declarations safer and more predictable.

### A. Prevent Accidental Access

With var:

```javascript
console.log(x);
var x = 10;
```

Output: `undefined`

With let:

```javascript
console.log(x);
let x = 10;
```

Output: `ReferenceError`

This helps catch bugs early.

### B. Avoid Confusing Hoisting Behavior

```javascript
var x = 10;

function test() {
    console.log(x);
    var x = 20;
}

test();
```

Output: `undefined`

The local `var x` is hoisted and shadows the outer variable.

With let:

```javascript
let x = 10;

function test() {
    console.log(x);
    let x = 20;
}

test();
```

Output: `ReferenceError`

The inner binding is in the TDZ.

### C. Block Scope

`var` is function-scoped, whereas `let` and `const` are block-scoped.

With var:

```javascript
if (true) {
    var a = 10;
}

console.log(a); // 10
```

With let:

```javascript
if (true) {
    let a = 10;
}

console.log(a); // ReferenceError
```

## 8. var vs let vs const

| Feature | var | let | const |
|---|---|---|---|
| Hoisted | Yes | Yes | Yes |
| Initial state | undefined | Uninitialized | Uninitialized |
| Scope | Function | Block | Block |
| Reassignment | Yes | Yes | No |
| Redeclaration in same scope | Yes | No | No |
| TDZ | No | Yes | Yes |

Note:
- `let x;` is valid and initializes x with undefined when executed.
- `const` must be initialized during declaration.
- `const` prevents reassignment, not mutation of objects.

## 9. Why undefined and not null?

`undefined` represents a variable that has not been assigned a value.

`null` represents an intentional absence of a value.

Example:

```javascript
var a;
console.log(a); // undefined

var b = null;
console.log(b); // null
```

- undefined: Default unassigned state.
- null: Explicitly assigned empty value.

## 10. Function Hoisting

Function declarations are fully hoisted.

```javascript
sayHello();

function sayHello() {
    console.log("Hello!");
}
```

Output:
```text
Hello!
```

But function expressions behave differently:

```javascript
sayHello();

var sayHello = function() {
    console.log("Hello!");
};
```

Output:
```text
TypeError: sayHello is not a function
```

Because `sayHello` is initialized with undefined during creation, not with the function definition.

## 11. Important Interview Points

1. Hoisting does not physically move code.
2. `var` is initialized with undefined during environment setup.
3. `let` and `const` are hoisted but remain uninitialized.
4. TDZ prevents accessing variables before initialization.
5. `var` is function-scoped.
6. `let` and `const` are block-scoped.
7. Function declarations are fully hoisted.
8. Function expressions follow variable hoisting rules.
9. Memory bindings associate identifiers with values.
10. `undefined` and `null` represent different concepts.

## 12. Interview Definition

Hoisting is JavaScript's behavior of creating variable and function bindings before code execution. Variables declared with `var` are initialized with undefined, whereas `let` and `const` remain uninitialized until their declarations are evaluated. Accessing them before initialization results in a ReferenceError due to the Temporal Dead Zone.

---

**Related Concepts to Study:**
- Execution Context
- Call Stack
- Lexical Environment
- Environment Record
- Scope Chain
- Temporal Dead Zone
- Variable Shadowing
