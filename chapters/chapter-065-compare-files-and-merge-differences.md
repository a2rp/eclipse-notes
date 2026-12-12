# Chapter 065 — Compare Files and Merge Differences

Compare views show differences between two files or revisions. They can compare local history, Git revisions, branches, or files in the workspace. A three-way merge may show a common base and two changed versions. Review hunks carefully and decide which changes to keep; blindly copying one side can discard valid work.

Whitespace-only changes can make a diff noisy. Use whitespace-ignore options when appropriate, but recheck meaningful formatting. After resolving a merge, save, build, and run tests; a syntactically valid merge can still combine incompatible behavior.

## Worked examples

**Example 1 — Compare two files.** Select both files and use Compare With; inspect added and removed lines.

**Example 2 — Compare with Git.** Compare the working tree with the last commit to review uncommitted edits.

**Example 3 — Merge a conflict.** Choose left/right changes per hunk or edit the result pane manually, then mark the conflict resolved using the version-control workflow.

## Exercises with answers

1. What should you do after resolving a source merge? **Answer:** Save, inspect the final file, rebuild, and run relevant tests.
2. Does a clean-looking diff prove the behavior is correct? **Answer:** No. It only shows textual changes.

## Coding challenge — Merge two greetings

One branch prints `Hello`, another appends a user's name. Merge them to print `Hello, Mina!`.

**Solution:** Keep the shared greeting logic and combine the name from the second change: `System.out.println("Hello, " + name + "!");`. Build and run with `name = "Mina"`; expected output is `Hello, Mina!`.

Do not mark a conflict resolved until conflict markers are removed and the resulting code expresses the intended behavior.

## References

- [Comparing resources](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-6.htm)
