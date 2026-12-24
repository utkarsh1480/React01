# Core JavaScript Interview Revision
## Topics 1–4: Execution Context, Call Stack, Memory Creation & Execution Phase, Hoisting & TDZ

> **Goal:** Understand JavaScript internals, revise concepts before interviews, and learn how to explain technical answers confidently.

---

# How to Use This README

For every topic, focus on these five things:

1. Understand the concept.
2. Understand its internal working.
3. Practise code examples and predict outputs.
4. Prepare interview-ready answers.
5. Practise follow-up and tricky questions.

### Interview Answer Strategy

Whenever an interviewer asks a question, structure your answer like this:

1. **Definition:** What is it?
2. **Internal Working:** How does it work internally?
3. **Example:** Explain using code.
4. **Practical Understanding:** Where and why is it useful?
5. **Follow-up:** Clarify common misunderstandings.

---

# 1. JavaScript Execution Context

## 1.1 What is an Execution Context?

An Execution Context is the environment in which JavaScript code is evaluated and executed.

It maintains the information required to execute code, including:

- Variable bindings.
- Function declarations.
- Scope-related information.
- The current execution state.
- The `this` binding.

Think of an execution context as a workspace where JavaScript manages everything required to execute a particular piece of code.

JavaScript does not simply execute the entire program without maintaining any state. It establishes execution contexts to manage the execution of scripts and function calls.

## 1.2 Types of Execution Context

There are three commonly discussed types.

### A. Global Execution Context (GEC)

- Created when JavaScript starts evaluating a script.
- Handles top-level code.
- Provides the global environment.
- Exists while the script is executing.

In browser classic scripts, top-level `var` declarations can become properties of the global object (`window`).

However, top-level `let` and `const` do not become properties of `window`.

In JavaScript modules, top-level declarations are module-scoped.

### B. Function Execution Context (FEC)

- Created whenever a function is invoked.
- Every function invocation gets its own execution context.
- Maintains function parameters and local variables.
- When the function completes, its context is removed from the active call stack.

### C. Eval Execution Context

Created when JavaScript evaluates code using `eval()`.

It is rarely used in normal application development.

## 1.3 What Does an Execution Context Contain?

For interview purposes, understand these concepts:

**1. Environment Records**

They maintain bindings for identifiers such as variables, parameters, and functions.

**2. Outer Environment Reference**

It connects the current lexical environment to its enclosing environment.

This is important for understanding:

- Scope Chain
- Lexical Environment
- Closures

**3. This Binding**

The value of `this` depends on how a function is called and the execution rules applicable to it.

## 1.4 Example: Global and Function Execution Context

```javascript
var name = "Utkarsh";

function greet() {
    var message = "Hello " + name;
    console.log(message);
}

greet();

console.log("Program finished");
```

### What Happens Internally?

1. JavaScript establishes the Global Execution Context.
2. Global declarations are processed.
3. The variable `name` receives `"Utkarsh"`.
4. JavaScript reaches `greet()`.
5. A new Function Execution Context is created.
6. The function executes.
7. The message is printed.
8. The function completes and its execution context is popped from the Call Stack.
9. Global execution continues.

**Output:**

```text
Hello Utkarsh
Program finished
```

## 1.5 Interview-Ready Answer

**Question: What is an Execution Context in JavaScript?**

An execution context is the environment in which JavaScript code is evaluated and executed. It maintains the information required for execution, such as variable bindings, function declarations, scope information, and the execution state.

JavaScript establishes a Global Execution Context when a script starts. Whenever a function is invoked, a new Function Execution Context is created.

Each execution context is set up before its code executes, and the JavaScript runtime manages active function execution contexts through the Call Stack.

### Short Interview Answer

An execution context is the environment in which JavaScript executes code. The Global Execution Context is established when a script starts, and a new Function Execution Context is created whenever a function is called.

## 1.6 Important Follow-Up Questions

**Q1. Is Execution Context the same as Call Stack?**

No.

Execution Context represents the environment and state required to execute code.

Call Stack is a stack-based mechanism that tracks active function calls and their execution contexts.

**Q2. Is a new Execution Context created every time a function is called?**

Yes. Each function invocation gets a new execution context, even when the same function is called multiple times.

**Q3. Does declaring a function create its Function Execution Context?**

No. Declaring a function establishes a function binding. Its Function Execution Context is created only when the function is invoked.

**Q4. What is the Outer Environment Reference?**

It connects the current lexical environment to its enclosing environment. If JavaScript cannot find a variable in the current environment, it searches the outer environment.

**Q5. What is the difference between GEC and FEC?**

GEC handles top-level script execution, whereas FEC handles an individual function invocation and maintains its local environment.

---

# 2. Call Stack

## 2.1 What is a Call Stack?

The Call Stack is a stack-based mechanism used by JavaScript to manage active function calls and their execution contexts.

It follows the LIFO principle.

**LIFO = Last In, First Out**

This means the last function pushed onto the stack will be the first one removed.

Whenever a function is invoked:

1. A new Function Execution Context is created.
2. It is pushed onto the Call Stack.
3. Its code executes.
4. When it completes, its context is popped from the stack.

## 2.2 Example: Nested Function Calls

```javascript
function first() {
    console.log("First started");
    second();
    console.log("First ended");
}

function second() {
    console.log("Second started");
    third();
    console.log("Second ended");
}

function third() {
    console.log("Third started");
}

first();
```

**Output:**

```text
First started
Second started
Third started
Second ended
First ended
```

## 2.3 How Does the Call Stack Work?

Initially, the Global Execution Context is on the Call Stack.

When `first()` is called:

```text
| first() |
| Global  |
```

When `second()` is called:

```text
| second() |
| first()  |
| Global   |
```

When `third()` is called:

```text
| third()  |
| second() |
| first()  |
| Global   |
```

When `third()` completes:

```text
| second() |
| first()  |
| Global   |
```

When `second()` completes:

```text
| first() |
| Global  |
```

When `first()` completes:

```text
| Global |
```

### Important Concept

When one function calls another function, the caller does not disappear.

Its execution is paused at the function call, and its execution context remains underneath the called function.

When the called function completes, execution resumes in the caller.

## 2.4 What is Stack Overflow?

Stack Overflow happens when the Call Stack exceeds its available capacity.

A common reason is infinite recursion.

```javascript
function greet() {
    greet();
}

greet();
```

Here, the function continuously calls itself.

Every call adds another execution context to the Call Stack.

Eventually, JavaScript throws an error:

```text
RangeError: Maximum call stack size exceeded
```

### Correct Recursive Example

```javascript
function countdown(num) {

    if (num === 0) {
        return;
    }

    console.log(num);

    countdown(num - 1);
}

countdown(3);
```

Output:

```text
3
2
1
```

The base condition stops recursion.

## 2.5 Call Stack and Asynchronous Operations

This is an important interview topic.

Consider:

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timer callback");
}, 0);

console.log("End");
```

Output:

```text
Start
End
Timer callback
```

### Why?

1. JavaScript executes `console.log("Start")`.
2. `setTimeout()` registers a timer with the runtime environment.
3. JavaScript continues executing.
4. `console.log("End")` executes.
5. When the timer becomes eligible, its callback is scheduled.
6. The callback executes when the current JavaScript work finishes and the event loop processes it.

**Important:** The Call Stack does not fetch API data. Browser and Node.js runtime facilities handle asynchronous operations.

### What About Fetch API?

```javascript
console.log("Start");

fetch("/api/users")
    .then(response => response.json())
    .then(data => {
        console.log(data);
    });

console.log("End");
```

The network request is handled by the host environment.

When the Promise settles, its `.then()` reaction is scheduled as a microtask.

The microtask executes when the current synchronous JavaScript execution finishes and the runtime performs its microtask checkpoint.

## 2.6 Interview-Ready Answer

**Question: What is the Call Stack in JavaScript?**

The Call Stack is a LIFO-based data structure used by JavaScript to manage active function calls and their execution contexts.

Whenever a function is invoked, its execution context is pushed onto the Call Stack. If that function calls another function, the new execution context is pushed on top of the existing one.

The caller remains paused underneath the called function.

Once the called function completes, its execution context is popped from the stack, and execution resumes in the caller.

### Short Interview Answer

The Call Stack manages function execution using the LIFO principle. When a function is called, its execution context is pushed onto the stack, and when it completes, the context is popped.

## 2.7 Important Follow-Up Questions

**Q1. What is LIFO?**

Last In, First Out. The last item added to the stack is removed first.

**Q2. What happens when one function calls another?**

A new execution context is created and pushed onto the Call Stack. The caller remains paused until the called function completes.

**Q3. What is Stack Overflow?**

It occurs when the Call Stack exceeds its available capacity, usually due to excessive recursion.

**Q4. Is JavaScript single-threaded?**

JavaScript execution on a given main thread generally executes one stack frame at a time. However, the browser and Node.js runtime can perform other work using their own facilities and threads.

**Q5. Does setTimeout execute immediately if delay is zero?**

No. A zero delay does not mean immediate execution. The callback must wait until it becomes eligible and the event loop can process it.

**Q6. Is Call Stack responsible for API calls?**

No. The Call Stack manages JavaScript execution. Network operations are handled by the runtime environment, and their callbacks or Promise reactions are scheduled for execution later.

---

# 3. Memory Creation Phase & Execution Phase

## 3.1 Understanding the Two Phases

When explaining JavaScript Execution Context, we commonly use two conceptual phases:

1. Memory Creation Phase
2. Code Execution Phase

More precisely, JavaScript performs declaration instantiation and evaluates code according to ECMAScript rules.

The two-phase model is a simplified way to understand the observable behaviour.

## 3.2 Phase 1: Memory Creation Phase

During environment setup, JavaScript establishes bindings for declarations in the relevant scope.

Consider:

```javascript
var a = 10;
var b = 20;

function add(x, y) {
    var result = x + y;
    return result;
}

var answer = add(a, b);

console.log(answer);
```

Conceptually, the global environment has:

| Identifier | Initial State |
|---|---|
| a | undefined |
| b | undefined |
| add | Function object |
| answer | undefined |

### Why?

**var variables:**

They are initialized with `undefined` during declaration instantiation.

**Function declarations:**

They are initialized with their function objects.

**Important:** The function body is not executed just because the function is declared.

## 3.3 Phase 2: Code Execution Phase

Now JavaScript executes statements in order.

```javascript
var a = 10;
var b = 20;
```

The values are assigned.

Then:

```javascript
var answer = add(a, b);
```

JavaScript invokes `add()`.

A new Function Execution Context is created.

Inside that function:

| Identifier | Value |
|---|---|
| x | 10 |
| y | 20 |
| result | Initially undefined, then 30 |

The function returns `30`.

The global variable `answer` receives `30`.

**Output:**

```text
30
```

## 3.4 Another Practical Example

```javascript
var total = 100;

function calculate() {

    var total = 20;
    var tax = 5;

    console.log(total + tax);
}

calculate();

console.log(total);
```

Output:

```text
25
100
```

Why?

The function has its own local `total` variable.

It shadows the global `total` variable.

The local variable does not modify the global variable.

## 3.5 Declaration vs Initialization vs Assignment

This distinction is important in interviews.

### Declaration

Introducing a variable binding.

```javascript
var score;
```

### Initialization

Giving a binding its initial value.

For `var`, initialization to `undefined` happens during declaration instantiation.

For `let`, initialization occurs when execution reaches the declaration.

```javascript
let score;
```

At this point, `score` is initialized with `undefined`.

### Assignment

Giving or changing the value of an already initialized binding.

```javascript
score = 100;
```

### Const Example

```javascript
const limit = 5;
```

A `const` declaration must be initialized at declaration time.

## 3.6 Interview-Ready Answer

**Question: Explain Memory Creation Phase and Execution Phase in JavaScript.**

When JavaScript creates an execution context, we commonly explain its setup using two phases.

During the Memory Creation Phase, JavaScript establishes bindings for declarations. Variables declared with `var` are initialized with `undefined`, while function declarations are initialized with their function objects. `let` and `const` bindings are created but remain uninitialized until their declarations are evaluated.

During the Execution Phase, JavaScript executes statements in order. Assignments happen, expressions are evaluated, and functions are invoked.

### Short Interview Answer

During the creation phase, JavaScript sets up declarations and their initial states. During the execution phase, JavaScript executes statements and assigns or evaluates values.

## 3.7 Important Follow-Up Questions

**Q1. Does JavaScript physically move variables to the top?**

No. This is a conceptual explanation of declaration instantiation and hoisting. JavaScript does not physically rearrange source code.

**Q2. Why does this return undefined?**

```javascript
console.log(a);

var a = 10;
```

Because the `var` binding is initialized with `undefined` during declaration instantiation. The assignment happens later.

**Q3. Are function declarations and function expressions treated the same way?**

No.

Function declarations are initialized with their function objects during declaration instantiation.

Function expressions are evaluated when execution reaches the expression.

Example:

```javascript
greet();

function greet() {
    console.log("Hello");
}
```

This works.

But:

```javascript
greet();

var greet = function() {
    console.log("Hello");
};
```

This produces:

```text
TypeError: greet is not a function
```

Because `greet` is initially `undefined`.

**Q4. Does every function invocation have its own environment setup?**

Yes. Every function invocation creates a new execution context with its own parameters and local bindings.

**Q5. What happens to local variables after a function returns?**

The execution context is removed from the active Call Stack. However, its environment may remain reachable if referenced by a closure or another object. Unreachable memory can eventually be reclaimed by the garbage collector.

---

# 4. Hoisting & Temporal Dead Zone

## 4.1 What is Hoisting?

Hoisting is the behaviour in which JavaScript processes declarations during environment setup before evaluating statements in that scope.

It explains why certain identifiers can be accessed before their textual declaration while others cannot.

**Important:** JavaScript does not physically move declarations to the top of the code.

## 4.2 Hoisting Behaviour of var, let, const

| Declaration | Hoisted? | Initial State | Access Before Declaration Executes |
|---|---|---|---|
| var | Yes | undefined | Returns undefined |
| let | Yes | Uninitialized | ReferenceError |
| const | Yes | Uninitialized | ReferenceError |
| Function Declaration | Yes | Function Object | Can be called |
| Class Declaration | Yes | Uninitialized | ReferenceError |

## 4.3 var Hoisting

```javascript
console.log(value);

var value = 50;

console.log(value);
```

Output:

```text
undefined
50
```

Why?

The `var` binding is initialized with `undefined` during environment setup.

The assignment to `50` happens when JavaScript reaches that line.

## 4.4 let and const Hoisting

Example:

```javascript
console.log(city);

let city = "Noida";
```

Output:

```text
ReferenceError: Cannot access 'city' before initialization
```

Why?

The `let` binding is established during environment setup but remains uninitialized until its declaration is evaluated.

The same behaviour applies to `const`.

```javascript
console.log(rate);

const rate = 10;
```

Output:

```text
ReferenceError
```

## 4.5 What is Temporal Dead Zone (TDZ)?

The Temporal Dead Zone is the period during which a `let`, `const`, or class binding exists in its lexical scope but has not yet been initialized.

It starts when execution enters the relevant scope and ends when the declaration is evaluated and the binding is initialized.

Example:

```javascript
{
    // TDZ starts

    // console.log(count); // ReferenceError

    let count = 10; // TDZ ends

    console.log(count); // 10
}
```

### Important Points About TDZ

- The binding already exists during TDZ.
- Accessing the binding before initialization throws a ReferenceError.
- TDZ is not simply the physical lines before the declaration.
- TDZ is associated with the lexical scope and initialization of the binding.
- `var` does not have this TDZ behaviour.

## 4.6 Function Declaration vs Function Expression

### Function Declaration

```javascript
greet();

function greet() {
    console.log("Hello");
}
```

Output:

```text
Hello
```

Why?

The function declaration is initialized with its function object during declaration instantiation.

### Function Expression with var

```javascript
greet();

var greet = function() {
    console.log("Hello");
};
```

Output:

```text
TypeError: greet is not a function
```

Why?

The `var` binding is initialized to `undefined`.

The function expression is evaluated only when JavaScript reaches that line.

### Function Expression with let

```javascript
greet();

let greet = function() {
    console.log("Hello");
};
```

Output:

```text
ReferenceError
```

Why?

The `let` binding is still in the TDZ.

## 4.7 Tricky Interview Examples

### Example 1: var Inside a Function

```javascript
function test() {
    console.log(value);

    var value = 10;
}

test();
```

Output:

```text
undefined
```

The local `var` binding is initialized to `undefined` during function environment setup.

### Example 2: let Inside a Block

```javascript
let value = 100;

{
    console.log(value);

    let value = 200;
}
```

Output:

```text
ReferenceError
```

Why?

The inner `let value` creates a new block-scoped binding.

It shadows the outer `value`.

At the time of `console.log`, the inner binding is still in its TDZ.

### Example 3: typeof and TDZ

```javascript
console.log(typeof missingVariable);

console.log(typeof knownLater);

let knownLater = 10;
```

Output:

```text
undefined

ReferenceError
```

Why?

- For an undeclared identifier, `typeof` returns `"undefined"`.
- For a lexical binding in TDZ, `typeof` throws a ReferenceError.

This is a very important interview edge case.

## 4.8 Interview-Ready Answer

**Question: What is Hoisting in JavaScript?**

Hoisting describes JavaScript's declaration-instantiation behaviour.

Before statements in a scope are evaluated, JavaScript establishes bindings for declarations in that scope.

Variables declared with `var` are initialized with `undefined`, while function declarations are initialized with their function objects.

However, `let` and `const` bindings are also established but remain uninitialized until their declaration is evaluated. Accessing them before initialization results in a ReferenceError due to the Temporal Dead Zone.

Hoisting does not mean JavaScript physically moves code to the top.

### What is Temporal Dead Zone?

The Temporal Dead Zone is the period between entering a lexical scope and initializing a `let`, `const`, or class binding.

The binding already exists, but accessing it before initialization throws a ReferenceError.

Once execution reaches the declaration and initializes the binding, the TDZ ends for that binding.

## 4.9 Important Follow-Up Questions

**Q1. Are let and const hoisted?**

Yes. Their bindings are established during environment setup, but they remain uninitialized in the TDZ until their declarations execute.

**Q2. Why does var return undefined but let throws ReferenceError?**

Because `var` is initialized to `undefined` during declaration instantiation, whereas `let` remains uninitialized until its declaration executes.

**Q3. Does hoisting move code to the top?**

No. It is a conceptual description of declaration-instantiation behaviour.

**Q4. Can we call a function before its declaration?**

Yes, a function declaration is initialized during declaration instantiation and can generally be called before its textual declaration in the same scope.

**Q5. Does typeof always prevent ReferenceError?**

No. `typeof` returns `"undefined"` for an undeclared identifier, but throws ReferenceError for a lexical binding in TDZ.

**Q6. Does a TDZ variable not exist?**

No. Its binding exists, but it is uninitialized and cannot be accessed.

---

# 5. How All Four Topics Are Connected

These concepts are connected to one another.

```text
JavaScript starts executing
          |
          v
Global Execution Context is established
          |
          v
Declarations are instantiated
          |
          v
Bindings receive their initial states
          |
          v
Code Execution Phase begins
          |
          v
A function is invoked
          |
          v
New Function Execution Context is created
          |
          v
Context is pushed onto Call Stack
          |
          v
Function executes
          |
          v
Function completes
          |
          v
Context is popped from Call Stack
          |
          v
Caller resumes execution
```

## Complete Example

```javascript
var x = 10;

function outer() {

    var y = 20;

    function inner() {

        var z = 30;

        console.log(x + y + z);
    }

    inner();
}

outer();
```

Output:

```text
60
```

### Internal Working

1. Global Execution Context is established.
2. Global declarations are instantiated.
3. `x` receives `10`.
4. `outer()` is invoked.
5. A new Function Execution Context is created for `outer`.
6. `y` receives `20`.
7. `inner()` is invoked.
8. Another Function Execution Context is created.
9. `z` receives `30`.
10. `inner` accesses `x` and `y` through its outer lexical environment chain.
11. It prints `60`.
12. `inner` returns.
13. `outer` returns.
14. Both function contexts are removed from the active Call Stack.

Note: Accessing outer variables is related to Scope and Lexical Environment, which we will study in the next topic.

---

# 6. Interview Question Bank

Practise answering these questions without looking at the notes.

## Execution Context

1. What is an Execution Context in JavaScript?
2. What are the different types of Execution Context?
3. When is the Global Execution Context created?
4. When is a Function Execution Context created?
5. What information does an Execution Context maintain?
6. Is Execution Context the same as Call Stack?
7. Does declaring a function create its Execution Context?
8. What is the Outer Environment Reference?

## Call Stack

1. What is the Call Stack?
2. What is LIFO?
3. What happens when one function calls another?
4. What happens to the caller function?
5. What is Stack Overflow?
6. How does recursion affect the Call Stack?
7. What is the relationship between Call Stack and Execution Context?
8. How do asynchronous callbacks execute?
9. Does the Call Stack handle API requests?
10. Does a zero-delay timer execute immediately?

## Memory Creation & Execution Phase

1. What happens during the Memory Creation Phase?
2. What happens during the Execution Phase?
3. What is the initial value of a var variable?
4. How are function declarations handled?
5. What is the difference between declaration, initialization, and assignment?
6. Does every function call have its own environment setup?
7. What happens to local variables after a function returns?
8. Why does console.log(a) return undefined before a var assignment?

## Hoisting & TDZ

1. What is Hoisting?
2. Are let and const hoisted?
3. What is the Temporal Dead Zone?
4. Why does var behave differently from let?
5. What is the difference between function declaration and function expression?
6. Why does calling a var function expression before assignment produce TypeError?
7. Why does accessing let before initialization produce ReferenceError?
8. Does typeof always prevent ReferenceError?
9. Does a TDZ variable exist?
10. Are class declarations affected by TDZ?

---

# 7. Output-Based Interview Practice

**Rule:** First predict the output. Then explain why it happens.

## Question 1

```javascript
console.log(a);

var a = 10;

console.log(a);
```

## Question 2

```javascript
greet();

function greet() {
    console.log("Hello");
}
```

## Question 3

```javascript
console.log(a);

let a = 10;
```

## Question 4

```javascript
var a = 10;

function test() {
    var a = 20;
    console.log(a);
}

test();

console.log(a);
```

## Question 5

```javascript
function first() {
    console.log("A");

    second();

    console.log("C");
}

function second() {
    console.log("B");
}

first();
```

## Question 6

```javascript
let value = 100;

{
    console.log(value);

    let value = 200;
}
```

## Question 7

```javascript
console.log(typeof notDeclared);

console.log(typeof declaredLater);

let declaredLater = 10;
```

## Question 8

```javascript
function outer() {

    console.log(a);

    var a = 5;

    function inner() {
        console.log(a);
    }

    inner();
}

outer();
```

## Answer Key

### Question 1

```text
undefined
10
```

The var binding is initialized with undefined before code execution.

### Question 2

```text
Hello
```

Function declarations are initialized with their function objects during declaration instantiation.

### Question 3

```text
ReferenceError
```

The let binding is still in the TDZ.

### Question 4

```text
20
10
```

The local variable shadows the global variable.

### Question 5

```text
A
B
C
```

The second function executes before the first function resumes.

### Question 6

```text
ReferenceError
```

The inner let binding shadows the outer variable and is still in the TDZ.

### Question 7

```text
undefined
ReferenceError
```

The first identifier is undeclared. The second is a lexical binding in TDZ.

### Question 8

```text
undefined
5
```

The local var binding is initialized to undefined during function environment setup. After assignment, inner can access it through the outer lexical environment.

---

# 8. How to Give Strong Answers in Interviews

Avoid giving only one-line definitions.

| Weak Answer | Strong Answer |
|---|---|
| Execution Context is where code runs. | Explain the environment, bindings, global context, and function invocation. |
| Call Stack stores functions. | Explain active execution contexts, LIFO, push, pop, and caller resumption. |
| JavaScript moves variables to the top. | Explain declaration instantiation and initialization. |
| let is not hoisted. | Explain that its binding is established but remains uninitialized in TDZ. |
| Call Stack fetches API data. | Explain host APIs, Promise reactions, queues, and event-loop scheduling. |

### Speaking Formula

Use this sequence when explaining a technical concept:

1. First, define the concept.
2. Explain what happens internally.
3. Give a small code example.
4. Explain the output.
5. Clarify a common misconception.

The objective is to demonstrate understanding, not memorize definitions.

---

# 9. Final Revision Checklist

Before marking these four topics complete, make sure you can:

- [ ] Define Execution Context in your own words.
- [ ] Explain Global and Function Execution Context.
- [ ] Explain the difference between Execution Context and Call Stack.
- [ ] Trace nested function calls on the Call Stack.
- [ ] Explain LIFO, push, pop, and Stack Overflow.
- [ ] Explain Memory Creation and Execution Phases.
- [ ] Differentiate declaration, initialization, and assignment.
- [ ] Explain var, let, and const hoisting.
- [ ] Explain Temporal Dead Zone.
- [ ] Explain function declaration vs function expression.
- [ ] Solve all eight output-based questions.
- [ ] Answer the interview question bank without reading the notes.

---

# 10. Quick Revision Sheet

| Concept | Remember This |
|---|---|
| Execution Context | Environment in which JavaScript code is evaluated and executed |
| Global Execution Context | Established for top-level script execution |
| Function Execution Context | Created for every function invocation |
| Call Stack | Manages active function calls and execution contexts |
| LIFO | Last In, First Out |
| Push | Add a new active function context |
| Pop | Remove a completed function context |
| Stack Overflow | Call Stack exceeds available capacity |
| Memory Creation Phase | Establishes declaration bindings and initial states |
| Execution Phase | Executes statements and evaluates expressions |
| var | Initialized to undefined during declaration instantiation |
| Function Declaration | Initialized with its function object |
| let / const | Bindings exist but remain uninitialized in TDZ |
| Hoisting | Observable behaviour of declaration instantiation |
| TDZ | Period before a lexical binding is initialized |

---

# Final Interview Advice

Do not try to impress an interviewer by using complicated terminology without understanding it.

A clear explanation of what happens, why it happens, and what the output will be is stronger than a memorized definition.

Remember the complete flow:

**Execution Context → Environment Setup → Code Execution → Function Invocation → Call Stack → Return**

Once this flow becomes clear, the next topics — Scope & Lexical Environment and Closures — will become much easier.

**End of Topics 1–4 Revision Notes.**
