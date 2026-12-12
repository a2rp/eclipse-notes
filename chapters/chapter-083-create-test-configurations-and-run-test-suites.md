# Chapter 083 — Create Test Configurations and Run Test Suites

A test launch configuration selects a project, test class or package, runner, runtime, and optional filters. Run a single test while developing, then run the complete suite before sharing changes. Eclipse's JUnit view shows test counts, failures, execution time, and stack traces.

A test suite may be discovered automatically by conventions or selected explicitly. Keep tests deterministic: avoid depending on current time, network availability, shared mutable state, or execution order unless that behavior is intentionally under test. Reset test data between runs.

## Worked examples

**Example 1 — Run one method.** Select a test method and use Run As > JUnit Test for quick feedback.

**Example 2 — Run a package.** Select the test package and run all tests within it.

**Example 3 — Repeat a failure.** Rerun a failing test alone, then run the suite to check for interactions.

## Exercises with answers

1. Why run one test during editing? **Answer:** It gives fast feedback on a focused behavior.
2. Why run the full suite before a commit? **Answer:** Other code may depend on the changed behavior.

## Coding challenge — Verify a collection method

Write tests for a method that returns the larger of two integers, including equal inputs.

**Solution:** Assert `max(3, 7) == 7`, `max(9, 2) == 9`, and `max(4, 4) == 4`. Run the class, then the package suite. These cases cover both branches and equality.

If tests pass alone but fail in a suite, investigate shared state or order dependence instead of disabling the failing test.

## References

- [Eclipse JUnit support](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-junit.htm)
