# Chapter 099 — Build, Run, and Debug C and C++ Projects

CDT can invoke a configured builder, launch a native executable, and connect to a debugger such as GDB when installed. Build errors come from the compiler or linker; runtime failures may include crashes or invalid memory access. The Debug perspective exposes native debugging controls supported by the toolchain.

Check the selected build configuration, architecture, compiler, and debugger. A project can compile for one target but launch incorrectly if its binary path is stale. For C/C++, memory and pointer errors need special care; use compiler warnings and diagnostic tools in addition to stepping through code.

## Worked examples

**Example 1 — Build Debug configuration.** Select the Debug build configuration, build, and inspect output for errors.

**Example 2 — Set breakpoint.** Place a breakpoint in `main`, launch under the configured debugger, and inspect local variables.

**Example 3 — Fix linker error.** If a declared function has no definition or required library is missing, inspect linker output and project libraries.

## Exercises with answers

1. What is a linker error? **Answer:** A failure to combine compiled objects and required symbols/libraries into an executable.
2. Why inspect the selected configuration? **Answer:** Debug and Release builds can use different flags, paths, or outputs.

## Coding challenge — Trace an off-by-one loop

```c
for (int i = 0; i <= 3; i++) {
    printf("%d\n", i);
}
```

**Solution:** The loop prints 0, 1, 2, 3. If exactly three items indexed 0 through 2 are intended, use `i < 3`. Set a breakpoint and inspect `i` to verify each pass.

Do not ignore native debugger warnings about mismatched binaries; rebuild and launch the correct target.

## References

- [Eclipse CDT User Guide](https://help.eclipse.org/latest/topic/org.eclipse.cdt.doc.user/tasks/cdt_o_build_task.htm)
