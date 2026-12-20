    # Custom Hooks in React

## 1. What is a Custom Hook?

A Custom Hook is a reusable JavaScript function whose name starts with `use` and which can utilize built-in React Hooks such as `useState`, `useEffect`, and `useRef` to encapsulate stateful logic.

## 2. Why Do We Use Custom Hooks?

- Reuse stateful logic across multiple components.
- Reduce code duplication.
- Separate business logic from UI components.
- Improve readability, maintainability, and modularity.
- Make complex logic easier to test and debug.

## 3. Practical Example

**Creating a Custom Hook:**

```jsx
import { useState } from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount(prev => prev + 1);
  const decrement = () => setCount(prev => prev - 1);
  const reset = () => setCount(initialValue);

  return { count, increment, decrement, reset };
}

export default useCounter;
```

**Using the Custom Hook:**

```jsx
function Counter() {
  const { count, increment, decrement, reset } = useCounter(0);

  return (
    <>
      <h1>{count}</h1>
      <button onClick={increment}>Increment</button>
      <button onClick={decrement}>Decrement</button>
      <button onClick={reset}>Reset</button>
    </>
  );
}
```

## 4. How Custom Hooks Work Internally

- Custom Hooks execute whenever their calling component renders.
- React tracks internal Hooks through their execution order.
- State is associated with the calling component's Fiber and Hook position.
- Updating state inside a Custom Hook schedules a re-render of its calling component.
- Custom Hooks do not create a separate component or Fiber.
- Each invocation maintains independent local state.

## 5. Do Custom Hooks Share State Between Components?

**No. Custom Hooks share logic, not local state.**

Every invocation of a Custom Hook creates its own independent Hook state.

```jsx
function useCounter() {
  const [count, setCount] = useState(0);

  return { count, setCount };
}

function ComponentA() {
  const { count, setCount } = useCounter();

  return (
    <button onClick={() => setCount(count + 1)}>
      A: {count}
    </button>
  );
}

function ComponentB() {
  const { count, setCount } = useCounter();

  return (
    <button onClick={() => setCount(count + 1)}>
      B: {count}
    </button>
  );
}
```

If Component A increments its count five times:

- Component A: count = 5
- Component B: count = 0

**Why does this happen internally?**

React maintains Hook state within the calling component's Fiber. Since Component A and Component B have different Fibers, their local states are independent.

Even calling the same Custom Hook twice inside one component creates separate Hook state.

```jsx
const counter1 = useCounter();
const counter2 = useCounter();
```

**How can we share actual state?**

- Lifting state up.
- Context API.
- Redux or Zustand.
- External shared stores.

A Custom Hook can access shared state through Context or an external store, but the Custom Hook itself does not automatically share state.

## 6. What Is a Memory Leak?

A memory leak occurs when memory that is no longer needed remains occupied because references to unused objects or resources prevent them from being garbage collected.

JavaScript uses automatic garbage collection to reclaim unreachable objects. However, if an unused object remains reachable through a timer, event listener, subscription, closure, or global reference, it may remain in memory.

### Common Causes in React

- Uncleaned `setInterval` or `setTimeout`.
- Event listeners not removed.
- WebSocket connections not disconnected.
- Subscriptions not unsubscribed.
- Unbounded caches and retained object references.
- Asynchronous operations retaining unnecessary resources.

### Example: Memory Leak Risk

```jsx
function useTimer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setInterval(() => {
      setCount(prev => prev + 1);
    }, 1000);
  }, []);

  return count;
}
```

**What is the problem?**

When the component unmounts, the interval continues running. The browser retains the callback and its captured references. Repeated mounting and unmounting can accumulate active intervals, increasing memory and CPU usage.

### Solution: Cleanup Function

```jsx
function useTimer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      setCount(prev => prev + 1);
    }, 1000);

    return () => clearInterval(timer);
  }, []);

  return count;
}
```

React executes the cleanup function:

- When the component unmounts.
- Before the effect runs again due to changed dependencies.
- During the additional development Strict Mode setup-cleanup cycle.

### Event Listener Cleanup

```jsx
useEffect(() => {
  function handleResize() {
    console.log(window.innerWidth);
  }

  window.addEventListener("resize", handleResize);

  return () => {
    window.removeEventListener("resize", handleResize);
  };
}, []);
```

### How to Prevent Resource and Memory Leaks

| Resource | Cleanup |
|---|---|
| setInterval | clearInterval() |
| setTimeout | clearTimeout() |
| Event listener | removeEventListener() |
| Fetch request | AbortController.abort() |
| WebSocket | socket.close() |
| Socket.IO connection | socket.disconnect() |
| Subscription | unsubscribe() |

Only disconnect connections owned by the Hook. For shared sockets, remove the Hook's listeners instead.

### Symptoms of Memory Leaks

- Gradually increasing memory consumption.
- Slow application performance.
- Unnecessary background operations.
- Increased CPU usage.
- Browser freezing or crashing.

### How to Detect Memory Leaks?

- Chrome DevTools Memory panel.
- Heap snapshots.
- Allocation instrumentation.
- Monitoring retained objects after repeated mounting and unmounting.

**Important Interview Point:** Updating state after a component unmounts does not necessarily indicate a memory leak. An ordinary pending Promise may resolve and release its references naturally. React 18 removed the old warning for state updates on unmounted components.

## 7. Rules of Custom Hooks

- The function name must start with `use`.
- Call Hooks at the top level.
- Do not call Hooks inside conditions, loops, or nested functions.
- Call Custom Hooks only inside functional components or other Custom Hooks.
- Maintain consistent Hook execution order across renders.

## 8. Custom Hook vs Normal Function

| Custom Hook | Normal Function |
|---|---|
| Reuses stateful React logic | Reuses JavaScript logic |
| Can use React Hooks | Cannot directly use React Hooks |
| Must follow Rules of Hooks | No Hook-specific restrictions |
| Name starts with `use` | Can have any name |
| Can manage component state | Cannot independently manage React state |

## 9. Real-World Use Cases

| Hook | Purpose |
|---|---|
| `useFetch` | API fetching and error handling |
| `useAuth` | Authentication logic |
| `useDebounce` | Search optimization |
| `useSocket` | WebSocket connections |
| `useLocalStorage` | Persistent data |
| `usePagination` | Pagination management |
| `useForm` | Form validation |
| `useOnlineStatus` | Network connectivity tracking |

## 10. Interview Questions

**Q1. Do Custom Hooks share state between components?**

No. They share stateful logic, not local state. Each invocation maintains independent state.

**Q2. Why must Custom Hook names start with `use`?**

It identifies the function as a Hook and allows React linting tools to enforce the Rules of Hooks.

**Q3. Can a Custom Hook call another Custom Hook?**

Yes. Custom Hooks support composition of built-in Hooks and other Custom Hooks.

**Q4. Does a Custom Hook prevent unnecessary re-renders?**

No. Custom Hooks provide logic reuse, not automatic performance optimization.

**Q5. Can a Custom Hook return multiple values?**

Yes. It can return arrays, objects, functions, or any JavaScript value.

**Q6. Can Custom Hooks cause memory leaks?**

Yes. Improper cleanup of timers, event listeners, subscriptions, and other resources can retain unnecessary references in memory.

**Q7. What happens when a component using a Custom Hook unmounts?**

React runs its registered effect cleanup functions. Its local Hook state is discarded, and unreachable objects become eligible for garbage collection.

**Q8. Why does React depend on Hook execution order?**

React associates Hook state with its position in the component's Hook sequence. Changing the execution order can cause React to associate state with the wrong Hook.

**Q9. Can Custom Hooks be asynchronous functions?**

Custom Hooks should be synchronous functions. Asynchronous operations can be performed inside effects or event handlers.

**Q10. When should we avoid Custom Hooks?**

When the logic is a simple JavaScript calculation that does not require React Hooks, prefer a normal utility function.

**Q11. Does a Custom Hook have its own lifecycle?**

No. Its internal Hooks follow the lifecycle of the calling component.

**Q12. What is the difference between a memory leak and a re-render?**

A re-render is React's normal process of recalculating component output. A memory leak occurs when unnecessary memory remains retained. Re-rendering itself does not necessarily cause memory leaks.

## 11. Best Practices

- Follow the single responsibility principle.
- Keep Hook logic independent of UI.
- Handle effect dependencies correctly.
- Clean up subscriptions and background operations.
- Avoid unnecessary memoization.
- Use meaningful and descriptive names.
- Avoid retaining unnecessary object references.

## Key Takeaway

Custom Hooks provide composition and reuse of stateful React logic. They improve code organization and maintainability without creating additional components, automatically sharing state, or preventing re-renders. Proper resource cleanup is essential to prevent memory leaks.
