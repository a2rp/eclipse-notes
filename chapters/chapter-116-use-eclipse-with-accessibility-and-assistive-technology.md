# Chapter 116 — Use Eclipse with Accessibility and Assistive Technology

Accessible development means being able to navigate and understand the IDE through different input and output methods. Eclipse can work with keyboard navigation, screen readers, high-contrast themes, larger fonts, and visible focus indicators, depending on the installed platform and tools. Accessibility is affected by the operating system, Java runtime, Eclipse version, plug-ins, and application theme together.

Use menus and command search when a shortcut is unknown. Keep focus visible, avoid color-only meaning, and test dialogs and views as well as the editor. If a view is difficult to use, check its labels, keyboard order, and available accessibility settings. Report reproducible barriers with exact steps.

## Worked examples

**Example 1 — Keyboard-only navigation.** Use Tab to move through controls, arrow keys in lists/trees, and Enter/Space to activate an item.

**Example 2 — Improve text readability.** Increase editor font size and line spacing or use a high-contrast theme; verify source and dialogs remain legible.

**Example 3 — Identify an error.** Use Problems text and icon/description, not only the red color marker.

## Exercises with answers

1. Why are keyboard shortcuts alone not sufficient for accessibility? **Answer:** Users also need discoverable commands, visible focus, accessible labels, and a usable navigation order.
2. What should a bug report include? **Answer:** Exact steps, expected and actual behavior, platform/tool versions, and the affected view/control.

## Coding challenge — Perform an accessibility review

Use Eclipse without a mouse to open a project, edit a file, inspect a compiler error, and run a test. Record any control that cannot be reached or understood.

**Solution:** Navigate via menus/command search, use keyboard focus to select resources, read the Problems entry, and launch a test. Adjust view/font/theme settings where possible; document remaining barriers with reproducible steps.

Accessibility needs differ; ask the actual user which settings and interaction methods work best for them.

## References

- [Eclipse accessibility](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/accessibility.htm)
