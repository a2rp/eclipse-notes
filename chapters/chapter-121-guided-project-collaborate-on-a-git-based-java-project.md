# Chapter 121 — Guided Project: Collaborate on a Git-Based Java Project

This project follows a safe team workflow in Eclipse using EGit. Begin with a clean clone and confirm the remote, branch, and working-tree status. Create a feature branch, make one focused change, add tests, inspect the diff, commit, fetch remote updates, integrate according to team policy, and push the feature branch for review.

Do not commit generated build output, secrets, or unrelated files. A local commit is not a backup on the remote; push it. If a conflict appears, combine the intended behavior, remove conflict markers, build, and test before completing the merge.

## Worked examples

**Example 1 — Clone/import.** Clone the repository, then import it using its Maven/Gradle or existing Java project structure.

**Example 2 — Focused commit.** Stage only the source file and its test; commit with a message such as `Add empty-name validation`.

**Example 3 — Review remote changes.** Fetch, inspect incoming commits, and merge/rebase per the team's agreed approach before pushing.

## Exercises with answers

1. What should you inspect before the first edit? **Answer:** Current branch, remote, working-tree status, project build, and tests.
2. Should you force-push to resolve a normal push rejection? **Answer:** No. Fetch and understand remote history first.

## Coding challenge — Add a validation feature

Add a rule that rejects a blank display name. Include one valid and one invalid test, and prepare a reviewable commit.

**Solution:** Trim the input, reject `null` or empty text according to the API contract, and write tests for both. Run tests, inspect the staged diff, commit only source/tests, then push the branch.

**Example implementation:** `if (name == null || name.isBlank()) throw new IllegalArgumentException("name is required");` Use only if the project's Java level supports `isBlank`; otherwise use an equivalent check.

A good collaboration workflow keeps history understandable and makes the change easy for another developer to review.

## References

- [EGit User Guide](https://help.eclipse.org/latest/topic/org.eclipse.egit.doc/help/EGit/User_Guide/Introduction.html)
