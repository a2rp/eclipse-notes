# Chapter 103 — Find and Install Plugins from Marketplace

Marketplace clients help discover Eclipse plug-ins and features. Search by a specific capability, read the description and compatibility details, and inspect dependencies before installation. The marketplace catalog may change; if a listing is absent, use the plug-in provider's supported installation instructions or an approved update site.

Install one feature at a time and restart Eclipse if requested. Confirm the new view, wizard, or preference appears, then test in a small project. If installation fails, preserve the error details from the install dialog or Error Log rather than repeatedly retrying blindly.

## Worked examples

**Example 1 — Search a need.** Search for a formatter or language tool by its function, not only a vague keyword.

**Example 2 — Inspect dependencies.** Review the feature list and required components before accepting installation.

**Example 3 — Confirm result.** Open the new view or wizard and verify it works in a sample project.

## Exercises with answers

1. Should you install a plug-in solely because it is popular? **Answer:** No; also verify its compatibility, maintenance, permissions, and relevance.
2. What should you do if a newly installed tool breaks the workbench? **Answer:** Use installation details/recovery options or isolate with a test workspace and review logs.

## Coding challenge — Install a test tool safely

Find a test-related plug-in, inspect its supported Eclipse versions and dependencies, install it, and run it on a disposable project.

**Solution:** Proceed only if compatible and trusted, restart as requested, verify its view/command, then test on a small project. If it fails, capture the Error Log and remove/disable it using supported mechanisms.

Do not install from an untrusted marketplace mirror or accept unfamiliar certificates without understanding the source.

## References

- [Eclipse Marketplace Client](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-124.htm)
