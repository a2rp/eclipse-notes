# Chapter 087 — Review Changes and Follow Team Coding Standards

A code review checks whether a change is correct, understandable, maintainable, and consistent with project conventions. Eclipse helps by showing diffs, problems, test results, and Git history. Review small changes with a clear purpose; large unrelated edits make defects harder to spot.

Before sharing code, format it, remove debug prints, inspect the staged diff, run tests, and ensure generated files or secrets are excluded. Follow the team's naming, package, error-handling, and documentation standards. If a standard is unclear, ask for a decision rather than introducing a conflicting style.

## Worked examples

**Example 1 — Review a method change.** Compare the branch with its base and check callers, edge cases, and tests.

**Example 2 — Check a commit.** Confirm the commit contains only the intended files and has a descriptive message.

**Example 3 — Review error handling.** Verify that an exception is not silently swallowed and that user-facing messages are useful.

## Exercises with answers

1. Why review the diff instead of only reading the current file? **Answer:** The diff shows exactly what changed and can expose accidental edits.
2. Is passing compilation enough for review? **Answer:** No; tests, requirements, security, and maintainability also matter.

## Coding challenge — Prepare a change for review

Change a method to handle an empty string, add tests, and prepare the Git diff.

**Solution:** Add an explicit empty-input behavior, write one test for empty and one for normal input, run the suite, format the file, and stage only related source/tests. Describe the behavior in the commit message.

A review should discuss code, not attack the author. Ask focused questions and explain suggested changes.

## References

- [Eclipse formatter profiles](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/preferences/java/codestyle/ref-preferences-formatter.htm)
