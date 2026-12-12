# Chapter 034 — Configure Save Actions and Code Cleanup

Save actions can run formatting or organize imports when a file is saved. Code cleanup can apply selected transformations across one or more files. These features help maintain consistency, but broad automatic changes should be understood before enabling them on a shared project.

Start with conservative actions such as removing unused imports or formatting changed files. Review the diff afterward. Project settings can define cleanup profiles for a team, while personal preferences may remain local. Do not enable transformations that alter APIs or logic unless you have tests and know their effect.

## Worked examples

**Example 1 — Organize imports on save.** Enable the action in Java editor save preferences, then save a file with an unused import and confirm it is removed.

**Example 2 — Clean a selection.** Run cleanup on one class and inspect each change before applying it to the full project.

**Example 3 — Verify no behavior changed.** Run the project's tests after a cleanup that touches code beyond whitespace.

## Exercises with answers

1. Why inspect cleanup diffs? **Answer:** Automated rules can make broad changes or transform code in ways the team did not expect.
2. What verifies behavior after a structural cleanup? **Answer:** Appropriate automated tests plus review of the changed code.

## Coding challenge — Safe cleanup trial

Create a class with an unused import and irregular indentation. Run import cleanup and formatting on that class only, then inspect the Git diff.

**Solution:** The unused import disappears and whitespace becomes consistent. No executable statements should change. If other edits appear, review them before committing.

Keep cleanup profiles stable across teammates; otherwise each save can reintroduce formatting differences.

## References

- [Save actions](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/preferences/java/editor/ref-preferences-save-actions.htm)
