# Chapter 110 — Use Error Log and Diagnostic Information

The Error Log view records Eclipse and plug-in errors. It can show severity, message, time, and stack trace. A stack trace helps identify the component and call path, but the first visible line may not reveal the root cause. Capture the relevant entry and surrounding context when reporting a tool problem.

Distinguish IDE errors from project compiler errors. Compiler diagnostics appear in Problems; plug-in/runtime failures often appear in Error Log. Reproduce the issue in a clean workspace if needed to determine whether it is workspace-specific.

## Worked examples

**Example 1 — Open Error Log.** Use Window > Show View, then inspect entries created at the time of the failure.

**Example 2 — Export a diagnostic.** Save or copy the selected error details while removing private paths or credentials before sharing.

**Example 3 — Check timestamp.** Compare the error time with the action that triggered it instead of investigating unrelated older entries.

## Exercises with answers

1. Which view typically lists Java compiler errors? **Answer:** Problems.
2. Why note the timestamp of an Error Log entry? **Answer:** It ties the diagnostic to the action that caused it.

## Coding challenge — Write a useful bug report

Eclipse fails to import a project. Record steps, expected result, actual result, Eclipse/tool versions, and relevant error entry.

**Solution:** Include the exact import type and project location, the observed message/stack trace, and whether a clean test workspace reproduces it. Remove tokens, passwords, and personal file paths before sharing.

A log may include sensitive local paths; review it before posting publicly.

## References

- [Error Log view](https://help.eclipse.org/latest/topic/org.eclipse.pde.doc.user/guide/tools/views/error_log.htm)
