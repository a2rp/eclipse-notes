# Chapter 085 — Measure Test Coverage in Eclipse

Coverage tools report which lines or branches ran during selected tests. Eclipse users commonly add a coverage plug-in such as EclEmma or use coverage integration supplied by their installed tool set. Coverage is a measurement aid, not a quality score: executing a line does not prove its result was checked correctly.

Run coverage on the relevant test suite, inspect uncovered branches, and add tests where they protect important behavior. Do not write meaningless tests just to reach a percentage. Keep the coverage report aligned with source and test folders so generated code does not distort the result.

## Worked examples

**Example 1 — Cover both branches.** A method `if (age >= 18)` needs tests below and at/above the threshold to exercise both outcomes.

**Example 2 — Inspect uncovered line.** Open a reported line and decide whether it represents untested behavior or unreachable/dead code.

**Example 3 — Branch versus line coverage.** A line containing a condition may be executed while only one outcome is tested; branch coverage reveals the missing path.

## Exercises with answers

1. Does 100% line coverage guarantee bug-free code? **Answer:** No. Assertions can be weak and untested inputs may still exist.
2. What is more useful than chasing a percentage? **Answer:** Ensuring important behaviors, boundaries, and failure cases are tested.

## Coding challenge — Cover discount branches

For `discount(rate)`, return `0` when rate is invalid (<0 or >1) and otherwise return `rate`.

**Solution:** Test `-0.1` and `1.1` for invalid results and `0`, `0.5`, `1` for allowed boundaries. Run coverage; verify both invalid branches and valid path execute, and assert each exact result.

If a line is uncovered, decide whether it is a requirement, dead code, or an exceptional path before changing coverage targets.

## References

- [EclEmma Java Code Coverage](https://www.eclemma.org/userdoc/)
