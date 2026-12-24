

# JavaScript Call Stack

## What is Call Stack?

Call Stack is a LIFO (Last In, First Out) data structure used by JavaScript to manage function execution.

Whenever a function is called, its Execution Context is pushed onto the Call Stack. Once the function finishes execution, its Execution Context is popped from the stack.

## Example

```javascript
function first() {
    console.log("First");
}

function second() {
    first();
    console.log("Second");
}

second();
```

**Output:**
```text
First
Second
```

## How It Works

1. **Push:** When a function is called, it is added to the Call Stack.
2. **Execute:** JavaScript executes the function.
3. **Pop:** Once execution completes, the function is removed from the Call Stack.

## Important Points

- JavaScript uses a Call Stack to manage function execution.
- Call Stack follows LIFO (Last In, First Out).
- JavaScript has a single Call Stack for synchronous execution.
- Every function call creates an Execution Context.
- Too many nested function calls can cause a Stack Overflow.

## Call Stack and Asynchronous JavaScript

For asynchronous operations:

1. Web APIs handle operations like `setTimeout`.
2. Callback functions are placed in a queue when ready.
3. The Event Loop checks whether the Call Stack is empty.
4. The callback is pushed onto the Call Stack for execution.

## Interview Definition

Call Stack is a LIFO data structure that tracks function execution in JavaScript. It pushes an Execution Context when a function is called and pops it when the function finishes execution.
