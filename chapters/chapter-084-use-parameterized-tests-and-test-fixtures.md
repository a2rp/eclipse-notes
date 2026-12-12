# Chapter 084 — Use Parameterized Tests and Test Fixtures

Parameterized tests run the same test logic with several input sets. They reduce repeated code while making examples explicit. Test fixtures prepare common objects before tests and clean up afterward. Fixtures are useful for setup that is genuinely shared; excessive shared setup can hide what each test needs.

JUnit 5 parameterized tests use dedicated annotations and argument sources that must be present in the test dependencies. A plain loop inside a test is simpler for very small data sets, but separate parameterized invocations make failures easier to identify.

## Worked examples

**Example 1 — Multiple cases.** Test `isEven` with values 2, 7, and 0, expecting true, false, and true.

**Example 2 — Setup object.** Create a fresh `Calculator` before each test when it has mutable state.

**Example 3 — Avoid shared mutation.** Use a new list for each test rather than reusing one list that earlier tests may have changed.

## Exercises with answers

1. What is the benefit of parameterized tests? **Answer:** The same assertion logic can be checked against multiple explicit inputs.
2. When is a fixture harmful? **Answer:** When hidden setup makes a test's inputs or dependencies unclear.

## Coding challenge — Test a range check

Check that `isAdult(age)` is false for 17 and true for 18 and 40.

**Solution:** Use three parameter rows `(17,false)`, `(18,true)`, and `(40,true)` and assert the returned Boolean equals expected. If the chosen JUnit parameterized-test module is not configured, add it through the build file and refresh.

Make every test case readable; a long anonymous data list is hard to maintain.

## References

- [JUnit 5 parameterized tests](https://junit.org/junit5/docs/current/user-guide/#writing-tests-parameterized-tests)
