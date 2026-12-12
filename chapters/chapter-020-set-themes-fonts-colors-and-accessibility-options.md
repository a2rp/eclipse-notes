# Chapter 020 — Set Themes, Fonts, Colors, and Accessibility Options

Eclipse can adjust appearance and interaction to improve readability. Themes change interface colors; editor preferences control source fonts, syntax colors, line numbers, and highlighting. Choose contrast and font sizes that remain comfortable during long sessions. Syntax colors should distinguish code categories without being the only clue to meaning.

Accessibility options may include keyboard navigation, focus indicators, high-contrast themes, screen-reader support, and reduced reliance on color. Availability varies by operating system, Eclipse build, and installed tools. Test the whole workflow, not just the editor: menus, dialogs, tree views, and debug panels should also be usable.

## Worked examples

**Example 1 — Increase editor font size.** Open the text editor font preference, choose a readable size, and confirm that code remains visible without excessive horizontal scrolling.

**Example 2 — Use line numbers.** Enable line numbers so compiler diagnostics and shared instructions are easier to follow.

**Example 3 — Check color meaning.** Select an error marker and verify it also has text/icon information; do not depend on red alone.

## Exercises with answers

1. Why should color not be the only signal for an error? **Answer:** Some users cannot distinguish the colors, and themes can change them.
2. Is the operating system's screen reader separate from Eclipse? **Answer:** Yes, Eclipse runs within the operating system and may provide additional accessibility support.

## Coding challenge — Accessibility check

Make line numbers visible, enlarge the editor font, navigate a project tree using only the keyboard, and identify a compiler error by its text as well as its color.

**Solution:** Configure the editor preferences, use Tab/arrow keys and Enter to select resources, then read the diagnostic in Problems. Record any area that cannot be reached or understood and adjust its view or theme.

A theme that looks attractive in a screenshot may have poor contrast. Test your actual files and dialogs before settling on it.

## References

- [Eclipse accessibility](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/accessibility.htm)
