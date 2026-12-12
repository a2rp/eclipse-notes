# Chapter 123 — Final Skills Checklist and Next Steps

Use this checklist to decide whether you can work independently with Eclipse on a beginner Java project. Being proficient does not mean memorizing every command. It means knowing how to find tools, diagnose problems, verify behavior, and preserve work safely.

## Skills checklist

- Install and configure Eclipse, a JDK, and a workspace.
- Create Java projects, packages, classes, resources, and build paths.
- Use the editor, Content Assist, quick fixes, formatter, and Javadoc.
- Run programs with launch configurations and inspect Console output.
- Debug with breakpoints, stepping, variables, watches, and stack frames.
- Navigate/search code and use safe refactorings.
- Use Git to inspect, stage, commit, branch, merge, fetch, and push.
- Build with Maven or Gradle and run JUnit tests.
- Manage plug-ins, settings, backups, performance, and logs responsibly.

## Worked examples

**Example 1 — New task.** Create a project, implement one small behavior, and write a test before expanding it.

**Example 2 — Unexpected result.** Reproduce it, pause with a breakpoint, inspect the first wrong value, fix it, and add a regression test.

**Example 3 — Prepare delivery.** Run the build, check status and diff, remove secrets/generated files, commit, and push.

## Review questions with answers

1. What should you do when a tool command is unfamiliar? **Answer:** Search Eclipse's menus/command access and inspect its context before changing settings.
2. What protects source history? **Answer:** Version control with commits stored remotely; workspace metadata alone is not enough.
3. How do you know a fix works? **Answer:** Reproduce the issue, verify the corrected result, and run relevant tests/builds.

## Final challenge — Build a tested utility

Create a Java utility with a method that safely calculates a total, add tests for normal and invalid input, debug a deliberately introduced defect, and push the finished change on a feature branch.

**Solution outline:** Define the expected rules; write tests; implement; use a breakpoint to inspect any wrong intermediate value; run focused and full tests; review the diff; stage only source/tests; commit with a clear message; push the correct branch. Confirm the remote branch contains the commit.

Continue learning by building small projects and reviewing compiler/test feedback. Keep this checklist as a self-assessment, not as a substitute for testing real project requirements.

## References

- [Eclipse IDE User Guide](https://help.eclipse.org/latest/index.jsp)
