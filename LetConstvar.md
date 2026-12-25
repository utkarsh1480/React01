# JavaScript: var, let and const

## 1. Introduction

JavaScript provides three keywords to declare variables:

- `var`
- `let`
- `const`

They differ in scope, redeclaration, reassignment, and hoisting behavior.

## 2. Difference Between var, let and const

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function | Block | Block |
| Redeclaration | Allowed | Not allowed in same scope | Not allowed in same scope |
| Reassignment | Allowed | Allowed | Not allowed |
| Hoisting | Yes | Yes | Yes |
| Initial state | undefined | Uninitialized (TDZ) | Uninitialized (TDZ) |
| Initialization required | No | No | Yes |

## 3. Scope

**Function Scope (`var`)**

A variable declared with `var` inside a function is accessible throughout that function.

```javascript
function test() {
    if (true) {
        var a = 10;
    }

    console.log(a); // 10
}
test();
```

**Block Scope (`let` and `const`)**

Variables declared with `let` and `const` are accessible only inside their block.

```javascript
{
    let a = 10;
    const b = 20;
}

console.log(a); // ReferenceError
console.log(b); // ReferenceError
```

## 4. Redeclaration vs Reassignment

- **Redeclaration:** Declaring the same variable name again in the same scope.
- **Reassignment:** Assigning a new value to an existing variable.

```javascript
var x = 10;
var x = 20; // Allowed

let y = 10;
y = 20; // Allowed

const z = 10;
z = 20; // TypeError
```

`let` and `const` do not allow redeclaration in the same scope.

## 5. Hoisting and TDZ

- `var` is initialized with `undefined` during declaration instantiation.
- `let` and `const` bindings are created but remain uninitialized until their declarations execute.
- Accessing `let` or `const` before initialization throws a `ReferenceError`.

```javascript
console.log(a); // undefined
var a = 10;

console.log(b); // ReferenceError
let b = 20;
```

The period before a lexical binding is initialized is called the **Temporal Dead Zone (TDZ)**.

## 6. Important: const and Objects

`const` prevents reassignment of the variable binding, not modification of an object's properties.

```javascript
const user = {
    name: "Utkarsh"
};

user.name = "Rahul"; // Allowed

user = {}; // TypeError
```

To prevent object modifications, `Object.freeze()` can be used for shallow freezing.

## 7. Global Scope Behavior

In browser classic scripts:

```javascript
var a = 10;
let b = 20;
const c = 30;

console.log(window.a); // 10
console.log(window.b); // undefined
console.log(window.c); // undefined
```

Top-level `var` can become a property of the global object, whereas top-level `let` and `const` create global lexical bindings.

## 8. Best Practices

- Prefer `const` by default.
- Use `let` when reassignment is required.
- Avoid `var` in modern JavaScript unless there is a specific reason.

## 9. Interview-Ready Answer

"`var`, `let`, and `const` are used to declare variables in JavaScript. They differ mainly in scope, redeclaration, reassignment, and hoisting.

`var` is function-scoped and allows redeclaration and reassignment. `let` and `const` are block-scoped and do not allow redeclaration in the same scope. However, `let` allows reassignment, whereas `const` does not.

All three are hoisted, but `let` and `const` remain uninitialized in the Temporal Dead Zone until their declarations execute.

One important point is that `const` prevents reassignment of a binding, but it does not make objects immutable."

## Quick Revision

| Concept | Remember |
|---|---|
| var | Function-scoped |
| let | Block-scoped, reassignment allowed |
| const | Block-scoped, reassignment not allowed |
| Redeclaration | Same variable declared again |
| Reassignment | Existing variable gets a new value |
| Hoisting | Declaration instantiation before execution |
| TDZ | Period before lexical binding initialization |
| Object with const | Properties can still be modified |

**Next Topic:** Scope & Lexical Environment.
