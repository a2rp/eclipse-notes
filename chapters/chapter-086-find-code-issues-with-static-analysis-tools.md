# Chapter 086 — Find Code Issues with Static Analysis Tools

Static analysis inspects source without running the program. Eclipse compiler warnings catch many issues; optional plug-ins can add rules for style, correctness, security, or complexity. A finding is a prompt to investigate, not automatically a defect. Configure rules at a level the team can maintain and fix high-value issues first.

Run analysis consistently and review its output with compiler and test results. Suppress a warning only when you understand why the rule does not apply, and document the reason where appropriate. Avoid broad suppression that hides future problems.

## Worked examples

**Example 1 — Unused local.** The compiler warns that `int count = 0;` is never read. Remove it or use it meaningfully.

**Example 2 — Null risk.** A static analyzer may flag dereferencing a value that could be null. Add validation or use an appropriate null-safe design.

**Example 3 — Complexity warning.** A very long method may be hard to test. Consider extracting cohesive steps rather than splitting mechanically.

## Exercises with answers

1. Does a clean static-analysis report prove the program is correct? **Answer:** No; it does not execute all behaviors or prove requirements.
2. What should you do before suppressing a warning? **Answer:** Understand the rule, assess risk, and keep the suppression narrow and justified.

## Coding challenge — Fix a warning

```java
int total = 0;
int unused = 3;
System.out.println(total);
```

**Solution:** Remove `unused` if it is not needed, or include it in a meaningful calculation. Rebuild and run relevant tests; do not suppress the warning just to make the list empty.

Keep analysis configuration under version control when the team expects the same checks on every machine.

## References

- [SonarLint for Eclipse](https://docs.sonarsource.com/sonarlint/eclipse/)
