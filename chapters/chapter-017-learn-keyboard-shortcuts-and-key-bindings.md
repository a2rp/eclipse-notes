# Chapter 017 — Learn Keyboard Shortcuts and Key Bindings

Keyboard shortcuts speed up repeated work. Common defaults include save (`Ctrl+S` on Windows/Linux), undo (`Ctrl+Z`), redo (`Ctrl+Y` in many setups), and find (`Ctrl+F`). Java navigation and refactoring shortcuts depend on the active editor and operating system. Eclipse lets you search and customize commands in Preferences > General > Keys.

Do not memorize every shortcut at once. Learn a few high-frequency actions, then use command search or menus for the rest. When a shortcut conflicts with the operating system or another plug-in, inspect the Keys page to see the binding and its context.

## Worked examples

**Example 1 — Save multiple files.** Use Save All from the toolbar/menu when several editor tabs have unsaved markers.

**Example 2 — Open a type.** Use the Open Type command, type part of a class name, and select the intended result.

**Example 3 — Discover a binding.** Search the Keys preferences for `Format`; inspect the binding and the active context before changing it.

## Exercises with answers

1. Where can you inspect or change key bindings? **Answer:** Preferences > General > Keys.
2. Why might a shortcut work in one editor but not another? **Answer:** Its command may be scoped to a particular context or the other editor may claim the same key.

## Coding challenge — Build a personal shortcut set

Choose commands for save, format, open resource, open type, and quick fix. Record the actual bindings shown in your installation and use each once.

**Solution:** The exact list varies. A valid answer records five available commands and their observed bindings, then verifies them in an editor. For example, use the Format command on a Java class and confirm indentation changes.

Avoid changing a binding before checking whether Eclipse already has a suitable default; a conflicting custom shortcut can make commands unpredictable.

## References

- [Key bindings](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-48.htm)
