# Chapter 014 — Open, Arrange, and Manage Editors

Editors display files that can be changed. Opening a Java class creates an editor tab; opening another file usually adds another tab. A small marker on the tab can indicate unsaved changes. Save with the toolbar or `Ctrl+S` on Windows/Linux and `Command+S` on macOS. Use Save All when several files are dirty.

Double-click a tab to maximize it, use the close icon to close it, and use the editor menu to move or compare files. Closing an editor does not delete the file. Eclipse may ask whether to save; choose Save if you want to keep the edits.

## Worked examples

**Example 1 — Open a class.** Double-click `Main.java` in Package Explorer. Edit the greeting and save; the unsaved marker disappears.

**Example 2 — Keep two files visible.** Drag an editor tab to a docking edge to split the editor area, then open a second file in the new group.

**Example 3 — Reopen a closed editor.** Use Open Resource or Package Explorer to reopen the file. The file remains in its project location.

## Exercises with answers

1. Does closing an editor delete its file? **Answer:** No, it only closes that editor tab.
2. How can you tell a file has unsaved edits? **Answer:** Eclipse marks the editor tab, commonly with an asterisk or dirty indicator.

## Coding challenge — Edit safely

Open a class, change one printed message, save it, then close and reopen the class. Verify the change remains.

**Solution:** Save before closing, reopen from Package Explorer, and confirm the updated string is present. If the save prompt appears, the file still had unsaved edits.

If Eclipse asks to save and you choose Discard, the unsaved changes are lost. Use Save All before running when several files have been edited.

## References

- [Editors](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-4.htm)
