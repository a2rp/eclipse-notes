# Chapter 115 — Build Efficient Daily Workflows with Eclipse

A reliable daily workflow keeps changes focused and feedback frequent. Start by checking the current branch and project state. Make a small change, save, review compiler diagnostics, run focused tests, and inspect the diff. Before sharing, run the broader build and ensure the correct files are staged.

Use navigation and code assist to move quickly, but keep generated code and automatic cleanup under review. Commit a coherent unit of work with a clear message. When switching tasks, save files and record unfinished work in an issue or concise note.

## Worked examples

**Example 1 — Start work.** Fetch updates, inspect branch/status, and update from the team's target branch.

**Example 2 — Develop.** Edit a focused method, save, fix problems, and run its test.

**Example 3 — Finish.** Run the full suite, inspect Git diff, stage related files, commit, and push the feature branch.

## Exercises with answers

1. Why run a focused test first? **Answer:** It gives quick feedback while developing one behavior.
2. Why inspect Git status before committing? **Answer:** To avoid including unrelated, generated, or sensitive files.

## Coding challenge — Plan a safe change workflow

Add a validation rule to a method and prepare the change for review.

**Solution:** Create/confirm a feature branch; add failing test; implement the rule; run focused and full tests; format; inspect diff/status; stage source and tests only; commit with a behavior-focused message; push the branch.

A fast workflow is not skipping verification; it is getting useful feedback in small steps.

## References

- [Eclipse workbench user guide](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-4.htm)
