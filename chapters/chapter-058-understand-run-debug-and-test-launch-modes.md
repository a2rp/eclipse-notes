# Chapter 058 — Understand Run, Debug, and Test Launch Modes

Run starts a program normally. Debug starts it with debugger support and respects breakpoints. Test launches execute test methods using a test runner, such as JUnit support. Each launch type can have its own configuration, classpath, arguments, environment, and selected runtime.

A class can run successfully while its tests fail, because the test launch may use a different configuration or uncover an assertion failure. Confirm the selected project and runtime for each launch. Keep test execution repeatable by recording dependencies and build settings in the project.

## Worked examples

**Example 1 — Run main.** Launch a class as Java Application and inspect Console output.

**Example 2 — Debug main.** Use Debug As and pause on a breakpoint in the same class.

**Example 3 — Run tests.** Select a test class and launch it as a JUnit Test; inspect passed/failed counts in the test view.

## Exercises with answers

1. Which launch mode pauses at breakpoints? **Answer:** Debug.
2. Does a successful main run prove all tests pass? **Answer:** No. Run the test suite separately.

## Coding challenge — Compare launch modes

Create `main` that prints `app`, and a test that asserts `2 + 2 == 4`. Run both in their matching launch modes.

**Solution:** Java Application prints `app`; the test runner reports one passing test. A failing test should show an assertion and source location, not just Console text.

A common mistake is repeatedly pressing Run and accidentally relaunching an old main configuration instead of the selected test.

## References

- [Launching Java programs](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-java-local-configuration.htm)
