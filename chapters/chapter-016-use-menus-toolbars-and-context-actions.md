# Chapter 016 — Use Menus, Toolbars, and Context Actions

Eclipse offers several ways to perform the same action. Menus group commands by task, toolbars provide frequently used actions, and context menus show actions relevant to the selected item. For example, right-clicking a Java class offers class-specific actions; right-clicking a project offers build, refresh, and properties actions.

A command can be unavailable because the selection or active editor is wrong. Before assuming a feature is missing, select the relevant file, project, or text and check the menu again. Toolbars can also vary by perspective and installed plug-ins.

## Worked examples

**Example 1 — Create a class.** Select a Java source folder, open its context menu, and use New > Class. Selecting the project root instead may offer a different set of wizards.

**Example 2 — Run code.** Select a class containing `main`, then use Run As > Java Application. Eclipse can also remember a previous launch configuration.

**Example 3 — Inspect a command.** If a toolbar icon is unclear, hover over it to see its label and shortcut, when available.

## Exercises with answers

1. Why can a context menu change? **Answer:** It depends on which resource or editor selection is active.
2. What should you do if Run As is unavailable? **Answer:** Select a runnable Java class or correct project and check for compilation errors.

## Coding challenge — Run the right class

Create two classes, only one with `main`. Select the class that has `main` and launch it as a Java Application.

```java
public class StartHere {
    public static void main(String[] args) {
        System.out.println("Started from the correct class");
    }
}
```

**Solution:** Run `StartHere`; the Console prints the message. The other class can contain helper methods but cannot be launched as a standard Java application without an entry point.

Do not use a project-level command when you intend to rename a single method; select the method or use the Java refactoring command from its source.

## References

- [Workbench user guide](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-4.htm)
