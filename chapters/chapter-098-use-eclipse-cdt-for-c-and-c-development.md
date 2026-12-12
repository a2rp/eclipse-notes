# Chapter 098 — Use Eclipse CDT for C and C++ Development

The C/C++ Development Tooling (CDT) adds C/C++ editors, project models, build integration, and debugging support to Eclipse. It may be included in a dedicated package or installed separately. CDT does not itself provide every compiler or debugger; configure a compatible toolchain such as GCC/Clang or a platform-specific compiler.

A C/C++ project has source files, include paths, build settings, and output artifacts. Keep toolchain configuration aligned with the operating system and target architecture. If code completion cannot find a header, inspect include paths and the indexer state before changing source code.

## Worked examples

**Example 1 — Create a C project.** Choose a CDT project wizard and select an installed toolchain.

**Example 2 — Include header.** `#include <stdio.h>` uses a system header that must be available to the selected compiler.

**Example 3 — Build.** Inspect build output and Problems view for compiler/linker errors.

## Exercises with answers

1. Does installing CDT automatically install GCC? **Answer:** Not necessarily; install/configure a compiler toolchain separately.
2. What does the indexer do? **Answer:** It analyzes source and headers to support navigation and completion.

## Coding challenge — First C output

```c
#include <stdio.h>
int main(void) {
    printf("Hello from CDT\n");
    return 0;
}
```

**Solution:** Create a C project with a configured compiler, build and run it. The terminal/console prints `Hello from CDT`. A missing compiler or linker should be fixed in toolchain settings, not by editing valid C syntax.

C and C++ have different language rules from Java; do not assume Java project settings apply to CDT.

## References

- [Eclipse CDT User Guide](https://help.eclipse.org/latest/topic/org.eclipse.cdt.doc.user/concepts/cdt_cprojects.htm)
