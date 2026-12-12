# Chapter 015 — Navigate the Workbench Efficiently

Eclipse offers keyboard and search commands so you do not need to expand every folder manually. Open Resource searches workspace files; Open Type searches Java types. Quick Access can find commands and views. The exact key binding can vary by operating system and preferences, so use the menu labels or Keys preferences if a shortcut differs.

Use editor navigation to jump between declarations, references, and previous locations. In Java, F3 commonly opens a selected declaration. Search results can be limited to a file, project, workspace, or working set. Narrowing scope makes results easier to interpret.

## Worked examples

**Example 1 — Open a file by name.** Use Open Resource, type `Main.java`, select the intended project result, and press Enter.

**Example 2 — Find a Java type.** Use Open Type and type part of a class name; select the result to open it.

**Example 3 — Follow a method call.** Place the cursor on a method call and use the declaration navigation command. Use Back navigation to return to the caller.

## Exercises with answers

1. Which search is designed for Java type names? **Answer:** Open Type.
2. Why restrict a search to a project? **Answer:** It reduces unrelated matches from other projects in the workspace.

## Coding challenge — Navigate without the tree

Create `GreetingService.java` and call its method from `Main.java`. Open each file by resource name, then navigate from the call to the method declaration.

```java
class GreetingService {
    String greeting() { return "Welcome"; }
}
```

**Solution:** Use Open Resource for both files and declaration navigation on `greeting()`. The method returns `"Welcome"`; the caller can print that value. Save files first so Eclipse indexes the latest source.

If a search returns no result, confirm the project is open and built, and that the name is spelled correctly.

## References

- [Eclipse workbench navigation](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/gettingStarted/qs-35.htm)
