# Chapter 029 — Use Content Assist and Code Completion

Content Assist suggests names and code based on the cursor position, imports, project build path, and surrounding syntax. Trigger it from the Java editor using the configured shortcut or the editor menu. Type a prefix, choose the intended proposal, and accept it. Eclipse may offer method names, variables, types, constructors, or templates.

Suggestions depend on a project being correctly configured and built. If a type is absent, check its import, package, build path, and spelling. Completion saves typing, but review inserted arguments and imports; accepting the wrong overload can produce valid but incorrect code.

## Worked examples

**Example 1 — Complete a variable name.** Type `Str` and request completion; choose `String` from the proposal list.

**Example 2 — Complete a method.** Type `System.out.pr` and select `println`; inspect the required argument before accepting.

**Example 3 — Complete a project type.** Type part of `GreetingService` in a valid context; choose the type from your project and let Eclipse add an import if needed.

## Exercises with answers

1. Why might a library class not appear in proposals? **Answer:** It may be missing from the build path or the project may not have refreshed/built.
2. Should every completion proposal be accepted without inspection? **Answer:** No. Check overloads, imports, arguments, and the resulting code.

## Coding challenge — Use completion to build a message

Use Content Assist to write `System.out.println("Ready");` without typing the entire call manually.

**Solution:** Type a prefix such as `System.out.pr`, request proposals, choose `println`, add the string argument, and complete the statement. The resulting code prints `Ready`.

Completion is context-sensitive. If proposals are surprising, check that the cursor is inside the intended method and that the file has no earlier syntax error.

## References

- [Content assist](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-100.htm)
