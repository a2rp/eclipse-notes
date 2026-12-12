# Chapter 113 — Troubleshoot Debugging and Launch Configuration Issues

A debugger may not stop if the breakpoint is disabled, execution does not reach the line, the wrong class is launched, or compiled code does not match source. Launch errors can come from an incorrect project, main type, classpath, runtime, or working directory. Verify the active configuration before changing code.

If source and execution appear out of sync, save, rebuild, and relaunch. Check that the breakpoint is bound and that the correct project is open. For remote debugging, verify host/port, target process, source mapping, and network access.

## Worked examples

**Example 1 — Breakpoint skipped.** Confirm it is enabled and on an executed line; add a temporary breakpoint earlier to verify the code path.

**Example 2 — Wrong main launched.** Open Run Configurations and verify project and main class.

**Example 3 — Remote connection refused.** Confirm the target JVM is listening on the configured port and reachable from the IDE.

## Exercises with answers

1. What is a safe first check when the wrong output appears? **Answer:** Verify the selected launch configuration and Console process.
2. Why might a remote breakpoint not bind? **Answer:** Source/class mismatch or incorrect source mapping can prevent the IDE from matching code.

## Coding challenge — Find why a breakpoint is skipped

Put a breakpoint in a branch guarded by `if (score > 100)`, then run with `score = 50`.

**Solution:** The breakpoint is not reached because the condition is false. Change the input or breakpoint location to investigate the branch; debugger behavior is correct.

Do not leave a remote debug port exposed while troubleshooting; bind it to a trusted interface and close it afterward.

## References

- [Java debugging](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-debug.htm)
