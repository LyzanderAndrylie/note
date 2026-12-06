# JavaScript Async/Await, Promises, and Event Loop Queues

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [MDN: async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function): Execution model and `Promise` return semantics for `async` functions
- [MDN: await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await): Promise unwrapping, suspension, and microtask continuation scheduling
- [MDN: Using microtasks in JavaScript](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide): Event loop turn ordering between the call stack, microtask queue, and macrotask queue
- [async.md](../python/async.md): Contrasting Python `asyncio` coroutine/future yielding with JavaScript's microtask-based suspension
- [async.md](../rust/async.md): Contrasting Rust's lazy pull-based `Future` and `Pin`/`Unpin` model with JavaScript's eager `Promise` model

## Description

JavaScript `async`/`await` builds on `Promise` objects and the browser or Node.js event loop, where every `await` suspends the enclosing `async` function and resumes its continuation via the microtask queue. Understanding how synchronous prefixes, microtasks, and macrotasks interleave explains exact execution order across concurrent promises.

## Concepts

### 1. Synchronous Prefix and Mandatory `await` Suspension

Calling an `async` function runs its body synchronously until the first `await` expression, at which point it yields control to the caller and queues the remainder as a microtask.

- **Synchronous Start**: Logs or statements before `await` execute immediately in the current call stack frame before the `async` function returns its pending `Promise`.
- **Always Suspends on `await`**: Even when awaiting an already-fulfilled promise (`await Promise.resolve()` or a shared resolved `promise`), JavaScript **still suspends** the function and defers the code after `await` to the microtask queue.
- **Contrast with Python**: Unlike Python `asyncio`—where awaiting a done `asyncio.Future` returns synchronously without yielding—JavaScript guarantees asynchronous continuation after every `await`, allowing synchronous callers and sibling `async` invocations to run first.

```javascript
async function demo(promise, id) {
  console.log(`${id}: waiting for promise...`);

  // Even an already-resolved promise suspends here and schedules a microtask
  await promise;

  console.log(`${id}: got promise result`);
}

const resolved = Promise.resolve(1);

demo(resolved, 1);
demo(resolved, 2);
console.log("3: synchronous tail");

// Output:
// 1: waiting for promise...
// 2: waiting for promise...
// 3: synchronous tail
// 1: got promise result
// 2: got promise result
```

---

### 2. Nested `async` Calls and `Promise.all` Interleaving

Every `async` function wraps its return value in a `Promise` even if it contains no `await`, so `await inner()` inside `outer()` still introduces a suspension boundary.

- **`Promise.all([...])` Eager Invocation**: Passing `[outer(), other()]` calls both functions immediately in left-to-right order, running each function's synchronous prefix up to its first `await`.
- **No-`await` Inner Function**: When `inner()` has no `await`, `inner start` and `inner end` run synchronously during `outer()`'s initial call; however, `await inner()` in `outer()` still suspends `outer()`, letting `other()` execute its synchronous prefix before `outer end` resumes.
- **Timer-Backed `inner()`**: When `inner()` awaits a delayed promise (`setTimeout(..., 1000)`), both `inner()` and `other()` wait on timers concurrently, so `inner end` resumes `outer()` to print `outer end` before `other end`.

```javascript
async function inner() {
  console.log("inner start");
  console.log("inner end");
}

async function outer() {
  console.log("outer start");
  await inner(); // Still suspends outer() even though inner() has no await
  console.log("outer end");
}

async function other() {
  console.log("other start");
  await new Promise((r) => setTimeout(r, 1000));
  console.log("other end");
}

async function main() {
  await Promise.all([outer(), other()]);
}

main();

// Output:
// outer start
// inner start
// inner end
// other start
// outer end
// other end
```

---

### 3. Microtask Queue vs. Macrotask Queue Priority

After the synchronous call stack empties, the event loop drains the **entire** microtask queue before dequeuing a single macrotask.

- **Microtasks**: `await` continuations and `Promise.then` / `.catch` / `.finally` callbacks run FIFO; any new microtasks queued while draining also execute before moving on to the next macrotask.
- **Macrotasks**: `setTimeout`, `setInterval`, and I/O callbacks are placed on the macrotask (task) queue. Wrapping `setTimeout(r, 0)` inside `new Promise(...)` still delays `r()` until a macrotask turn.
- **Interleaving Difference**:
  - With `await Promise.resolve()` in `other()`, `other end` is a microtask queued _after_ `inner`'s continuation (`inner end`) and _before_ `outer`'s continuation (`outer end`), producing `inner end` → `other end` → `outer end`.
  - With `await new Promise((r) => setTimeout(r, 0))` in `other()`, both `inner end` and `outer end` drain as microtasks before the `setTimeout` macrotask fires `other end`.

| Queue Type | Sources                                             | Drain Timing per Event Loop Tick                |
| :--------- | :-------------------------------------------------- | :---------------------------------------------- |
| Microtask  | `await` continuations, `Promise.then/catch/finally` | Drained completely (FIFO) after each call stack |
| Macrotask  | `setTimeout`, `setInterval`, I/O, UI events         | One task executed per tick after microtasks     |

```mermaid
flowchart TD
    Stack["Execute Call Stack (Synchronous Code)"] --> CheckMicro{"Microtask Queue Empty?"}
    CheckMicro -- No --> RunMicro["Run Next Microtask (await / Promise.then)"]
    RunMicro --> CheckMicro
    CheckMicro -- Yes --> CheckMacro{"Macrotask Queue Empty?"}
    CheckMacro -- No --> RunMacro["Run One Macrotask (e.g. setTimeout)"]
    RunMacro --> CheckMicro
    CheckMacro -- Yes --> Idle["Wait for External Events"]
```

```javascript
async function inner2() {
  console.log("inner2 start");
  console.log("inner2 end");
}

async function inner() {
  console.log("inner start");
  await inner2();
  console.log("inner end");
}

async function outer() {
  console.log("outer start");
  await inner();
  console.log("outer end");
}

async function otherMicrotask() {
  console.log("other start");
  await Promise.resolve(); // Schedules continuation on microtask queue
  console.log("other end");
}

async function otherMacrotask() {
  console.log("other start");
  await new Promise((r) => setTimeout(r, 0)); // Schedules timer callback on macrotask queue
  console.log("other end");
}

async function main() {
  console.log("--- Microtask variant ---");
  await Promise.all([outer(), otherMicrotask()]);

  console.log("--- Macrotask variant ---");
  await Promise.all([outer(), otherMacrotask()]);
}

main();

// Output:
// --- Microtask variant ---
// outer start
// inner start
// inner2 start
// inner2 end
// other start
// inner end
// other end
// outer end
// --- Macrotask variant ---
// outer start
// inner start
// inner2 start
// inner2 end
// other start
// inner end
// outer end
// other end
```
