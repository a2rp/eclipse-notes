# Chapter 114 — Resolve Git, Maven, Gradle, and Plugin Problems

Integration problems often come from a stale project model, mismatched JDK, missing network access, credentials, or incompatible plug-in versions. Identify which system reports the error: Git view, Maven/Gradle sync output, Eclipse Error Log, or compiler Problems. Capture the exact message before retrying.

For Git, inspect branch, remote, authentication, and working-tree state. For Maven/Gradle, refresh the project and verify the wrapper/JDK. For a plug-in, confirm compatibility and dependencies. Avoid deleting project configuration or forcing a push to bypass an unexplained error.

## Worked examples

**Example 1 — Maven dependency missing.** Refresh Maven, inspect repository access and dependency coordinates, then check scope.

**Example 2 — Git push rejected.** Fetch, compare remote commits, integrate them according to team policy, then push.

**Example 3 — Plug-in error.** Inspect Error Log and Installation Details; test with a clean workspace if needed.

## Exercises with answers

1. Why is the exact error text useful? **Answer:** It identifies the failing component and reduces guesswork.
2. Should a push rejection be solved with force push by default? **Answer:** No; first understand remote history and coordinate with collaborators.

## Coding challenge — Create a diagnostic record

For a failed Gradle refresh, record the build tool version, configured JVM, error message, and whether the wrapper works in a terminal.

**Solution:** Run the wrapper from the repository root, compare its output with Eclipse sync, inspect proxy/repository and JVM settings, then refresh. Do not edit source until the environment issue is understood.

Change one configuration at a time so you can identify which change resolved the problem.

## References

- [EGit User Guide](https://help.eclipse.org/latest/topic/org.eclipse.egit.doc/help/EGit/User_Guide/Introduction.html)
