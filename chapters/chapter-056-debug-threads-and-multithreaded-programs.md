# Chapter 056 — Debug Threads and Multithreaded Programs

A Java process can have several threads executing independently. The Debug view shows threads and their stack frames when a debugger pauses. Selecting a thread changes which frame and variables are shown. A thread in `RUNNABLE`, `WAITING`, or `BLOCKED` state may be behaving normally; interpret the state with the program's logic.

When debugging concurrent code, pausing one thread can affect timing. Use breakpoints carefully, inspect synchronization and shared data, and avoid assuming that every observed order is guaranteed. A race condition may disappear when a debugger slows the program.

## Worked examples

**Example 1 — View threads.** Start a program that creates a worker thread, pause it, and expand the Debug view's thread list.

**Example 2 — Select a thread.** Choose the worker thread to inspect its current stack and locals; choose the main thread to inspect its state.

**Example 3 — Observe a wait.** A thread calling `Thread.sleep` may show as timed waiting; it is not necessarily deadlocked.

## Exercises with answers

1. Why does selecting another thread change Variables? **Answer:** Variables are displayed for the selected thread's selected stack frame.
2. Does a `WAITING` state prove a bug? **Answer:** No; the thread may be waiting for expected work or synchronization.

## Coding challenge — Inspect a worker thread

```java
Thread worker = new Thread(() -> {
    System.out.println("Worker: " + Thread.currentThread().getName());
});
worker.start();
```

**Solution:** Set a breakpoint inside the lambda, start Debug, select the worker thread in Debug view, and inspect the call stack. Resume to see its output. Thread scheduling means the print order relative to other threads is not always fixed.

Do not edit shared variables from the debugger without understanding synchronization; a temporary change can hide a concurrency defect.

## References

- [Debug view](https://help.eclipse.org/latest/topic/org.eclipse.debug.ui/reference/ref-debug_view.htm)
