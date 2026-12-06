# Python Asyncio: Coroutines, Tasks, Futures, and Cancellation

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 6, 2026                |
| Last Updated  | Dec 6, 2026                |

## References

- [Python asyncio — Coroutines and Tasks](https://docs.python.org/3/library/asyncio-task.html): Specification for coroutines, `Task` scheduling, `asyncio.gather()`, and task cancellation
- [Python asyncio — Futures](https://docs.python.org/3/library/asyncio-future.html): Low-level `asyncio.Future` lifecycle, `set_result()`, and callback scheduling
- [Python asyncio — Event Loop](https://docs.python.org/3/library/asyncio-eventloop.html): `asyncio.run()`, `get_running_loop()`, and `create_future()`
- [async.md](../javascript/async.md): Contrasting JavaScript `Promise` / microtask suspension semantics with Python `asyncio`
- [async.md](../rust/async.md): Contrasting Rust's lazy pull-based `Future` and `Pin`/`Unpin` model with Python `asyncio`

## Description

Python `asyncio` provides single-threaded cooperative concurrency through coroutines, event-loop-scheduled `Task` objects, and low-level `Future` awaitables. Unlike JavaScript promises, awaiting a coroutine or an already-completed future in Python does not automatically yield to the event loop unless a pending awaitable suspends execution.

## Concepts

### 1. Coroutines and Single-Use Lifecycle

Calling an `async def` function returns a lazy coroutine object without executing its body until it is awaited or wrapped in an `asyncio.Task`.

- **Lazy Execution**: Creating `coro = hello()` does not start execution; `asyncio.run(main())` creates the event loop, runs `main()`, and closes the loop when `main()` finishes.
- **Single-Use State Machine**: Each coroutine object tracks a single execution frame and can only be awaited or scheduled once.
- **Gotcha**: Passing the same coroutine object to `asyncio.create_task(coro)` or `await coro` a second time raises `RuntimeError: cannot reuse already awaited coroutine`. Call the `async def` function again to obtain a fresh coroutine object.

```python
import asyncio


async def hello():
    print("hello world")
    await asyncio.sleep(1)
    print("hello again")


async def main():
    coro = hello()
    await coro

    # Reusing the same coroutine object fails:
    # task1 = asyncio.create_task(coro)
    # task2 = asyncio.create_task(coro)  # RuntimeError: cannot reuse already awaited coroutine


if __name__ == "__main__":
    asyncio.run(main())

# Output:
# hello world
# hello again
```

---

### 2. Tasks and Event Loop Scheduling

An `asyncio.Task` wraps a coroutine so the event loop schedules it to run concurrently alongside other tasks, rather than running strictly inline when awaited.

- **`asyncio.create_task(coro)`**: Schedules `coro` on the running event loop immediately and returns an `asyncio.Task` subclass of `Future`.
- **Inspection**: `asyncio.all_tasks()` returns the set of not-yet-finished tasks currently registered on the running loop (including `main()` and any spawned child tasks).
- **Awaiting a Task**: `await task` waits for the scheduled task to finish and retrieves its return value or raises its unhandled exception.

```python
import asyncio


async def hello():
    print("hello world")
    await asyncio.sleep(1)
    print("hello again")


async def main():
    coro = hello()
    print(coro)

    task = asyncio.create_task(coro)
    print(f"Type: {type(task)}")
    print(f"Tasks count: {len(asyncio.all_tasks())}")

    await task


if __name__ == "__main__":
    asyncio.run(main())

# Output (coroutine address varies):
# <coroutine object hello at 0x...>
# Type: <class '_asyncio.Task'>
# Tasks count: 2
# hello world
# hello again
```

---

### 3. Coroutines vs. Tasks and Cooperative Yielding

Awaiting a coroutine directly runs its code on the current task's stack and **only yields control to the event loop if it reaches a real suspension point** (such as pending I/O or `asyncio.sleep()`).

- **Starving Sibling Tasks**: If `await coro_a()` has no suspension point, even an already-scheduled `task_b = asyncio.create_task(coro_b())` cannot run until `coro_a()` finishes and `main()` either suspends or awaits `task_b`.
- **Yielding on Suspension**: Adding `await asyncio.sleep(1)` inside `coro_a()` suspends `main()`, allowing the event loop to run `task_b` during the wait.
- **`asyncio.gather()` Concurrency**: `asyncio.gather(outer(), other())` wraps passed coroutines into tasks so they can interleave—yet `outer()` still runs synchronously into `await inner()` until a true suspension point is reached.

| Pattern                                       | Yields to Event Loop? | Sibling Task Behavior                         |
| :-------------------------------------------- | :-------------------- | :-------------------------------------------- |
| `await coro()` (no `sleep`/I/O inside)        | No                    | Sibling tasks wait until `coro()` returns     |
| `await coro()` (contains `await sleep`/I/O)   | Yes, at pending await | Sibling tasks run while `coro()` is suspended |
| `asyncio.create_task(coro())` / `gather(...)` | Scheduled as `Task`   | Interleaves whenever any active task suspends |

```mermaid
sequenceDiagram
    participant Loop as Event Loop
    participant Main as outer/main
    participant Inner as inner
    participant Other as other

    Note over Loop,Other: Case A - inner() has NO suspension point
    Loop->>Main: Run outer()
    Main->>Inner: await inner() (inline)
    Inner-->>Main: Return immediately (no yield)
    Main-->>Loop: outer end, then yield at next await
    Loop->>Other: Run other()

    Note over Loop,Other: Case B - inner() awaits asyncio.sleep(1)
    Loop->>Main: Run outer()
    Main->>Inner: await inner()
    Inner-->>Loop: Suspend on sleep(1)
    Loop->>Other: Run other() concurrently
```

```python
import asyncio


async def inner_no_yield():
    print("inner start")
    print("inner end")


async def inner_with_yield():
    print("inner start")
    await asyncio.sleep(1)
    print("inner end")


async def outer(use_yield: bool):
    print("outer start")
    if use_yield:
        await inner_with_yield()
    else:
        await inner_no_yield()
    print("outer end")


async def other():
    print("other start")
    await asyncio.sleep(1)
    print("other end")


async def main():
    print("--- Without suspension inside inner ---")
    await asyncio.gather(outer(False), other())

    print("--- With asyncio.sleep(1) inside inner ---")
    await asyncio.gather(outer(True), other())


if __name__ == "__main__":
    asyncio.run(main())

# Output:
# --- Without suspension inside inner ---
# outer start
# inner start
# inner end
# outer end
# other start
# other end
# --- With suspension inside inner ---
# outer start
# inner start
# other start
# inner end
# outer end
# other end
```

---

### 4. Futures and Done-Future Fast Path

`asyncio.Future` is a low-level awaitable representing an eventual result; unlike JavaScript `Promise`, awaiting an already-completed `Future` returns immediately without yielding to the event loop.

- **Pending `Future`**: Created via `loop.create_future()` on `asyncio.get_running_loop()`. Awaiting an unresolved future suspends the coroutine until another coroutine calls `fut.set_result(value)`.
- **Done-Future Fast Path**: If `fut.set_result(...)` has already been called before `await fut`, the coroutine reads the cached result inline and **does not suspend** or yield to sibling tasks.
- **Reusable by Multiple Awaiters**: Unlike a single-use coroutine object, a single `asyncio.Future` instance can be awaited multiple times by one or more coroutines.

> [!NOTE]
> In JavaScript, `await Promise.resolve()` still suspends the `async` function and schedules its continuation on the microtask queue. In Python `asyncio`, awaiting a completed `Future` does not suspend at all.

```python
import asyncio


async def waiter(fut: asyncio.Future):
    print("waiter: waiting for future result...")
    result = await fut
    result_2 = await fut
    print(f"waiter: got result = {result}, got result_2 = {result_2}")


async def setter(fut: asyncio.Future):
    print("setter: working...")
    await asyncio.sleep(1)
    fut.set_result(42)
    print("setter: future is set!")


async def other():
    print("other: working...")


async def main():
    loop = asyncio.get_running_loop()

    print("--- Pending Future ---")
    pending_fut = loop.create_future()
    await asyncio.gather(waiter(pending_fut), setter(pending_fut))

    print("--- Done Future ---")
    done_fut = loop.create_future()
    done_fut.set_result(42)
    await asyncio.gather(waiter(done_fut), other())


if __name__ == "__main__":
    asyncio.run(main())

# Output:
# --- Pending Future ---
# waiter: waiting for future result...
# setter: working...
# setter: future is set!
# waiter: got result = 42, got result_2 = 42
# --- Done Future ---
# waiter: waiting for future result...
# waiter: got result = 42, got result_2 = 42
# other: working...
```

---

### 5. Cancellation Propagation and `asyncio.gather`

When an `asyncio` program receives an interrupt (`SIGINT` / `KeyboardInterrupt`), `asyncio.run()` cancels the main task, injecting `asyncio.CancelledError` across active awaitables so cleanup runs cleanly.

- **Cleanup and Re-Raise**: Catch `asyncio.CancelledError` in `try ... except` only to release resources or log shutdown, and always re-`raise` it so parent tasks and `asyncio.run()` know the task was cancelled.
- **External Cancellation vs. `return_exceptions=True`**: Passing `return_exceptions=True` to `asyncio.gather()` converts exceptions raised _internally by child tasks_ into return list items. However, if the outer `main()` / `gather()` itself is cancelled (e.g., via Ctrl+C), child tasks still receive `CancelledError` and `gather()` propagates `CancelledError` to `main()`.
- **Graceful Top-Level Exit**: Wrap `asyncio.run(main())` in `try ... except KeyboardInterrupt:` to handle user interrupts without printing a noisy traceback.

```python
import asyncio


async def cancelable_task(task_id: int):
    try:
        while True:
            print(f"Task {task_id} is running...")
            await asyncio.sleep(1)
    except asyncio.CancelledError:
        print(f"Task {task_id} cancelled, cleaning up...")
        raise


async def main():
    try:
        # Even with return_exceptions=True, external cancellation of main()
        # cancels child tasks and raises CancelledError here.
        await asyncio.gather(
            cancelable_task(1),
            cancelable_task(2),
            return_exceptions=True,
        )
    except asyncio.CancelledError:
        print("Main coroutine received cancellation.")
        raise


if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        print("Keyboard interrupt received. Exiting gracefully.")

# Output (on Ctrl+C / SIGINT):
# Task 1 is running...
# Task 2 is running...
# Task 1 cancelled, cleaning up...
# Task 2 cancelled, cleaning up...
# Main coroutine received cancellation.
# Keyboard interrupt received. Exiting gracefully.
```
