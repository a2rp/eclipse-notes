# Chapter 082 — Write and Run JUnit Tests

JUnit tests check behavior automatically. A test method arranges inputs, calls the code, and asserts the expected result. Keep tests focused: one test should make its purpose clear and fail for the behavior it checks. Eclipse can run a test class or package and show results in a JUnit view.

A test belongs in the configured test source folder and needs the matching JUnit dependency. JUnit 4 and JUnit 5 use different annotations and dependencies; do not mix them accidentally. In JUnit 5 (Jupiter), tests commonly use `org.junit.jupiter.api.Test` and assertions from `Assertions`.

## Worked examples

**Example 1 — Test addition:** `assertEquals(5, Calculator.add(2, 3));` checks one expected result.

**Example 2 — Test a boundary:** Check zero or empty input because boundary cases often reveal defects.

**Example 3 — Run a class.** Right-click a JUnit test class and choose Run As > JUnit Test.

## Exercises with answers

1. What are Arrange, Act, Assert? **Answer:** Prepare input, invoke behavior, compare result with expectation.
2. What does a red test result mean? **Answer:** An assertion or test execution failed; inspect the failure message and stack trace.

## Coding challenge — Test a discount function

```java
static double discounted(double price, double rate) {
    return price * (1 - rate);
}
```

**Solution test:** `assertEquals(80.0, discounted(100.0, 0.20), 0.0001);` checks a 20% discount. Add tests for 0% and 100% if those rates are allowed. Run with JUnit and confirm green results.

A test that merely calls a method without asserting anything may pass even when the result is wrong.

## References

- [JUnit 5 user guide](https://junit.org/junit5/docs/current/user-guide/)
