# Chapter 107 — Export and Share Workspace Preferences

Workspace preferences can be exported so another Eclipse workspace can use similar formatting, key bindings, and editor settings. Not every preference is portable: some contain local paths, installed plug-in IDs, or machine-specific values. Review the export selection and file contents before sharing.

For team-wide consistency, prefer project-level settings and build configuration when available. Exported workspace preferences are useful for personal setup or onboarding, but they do not replace project documentation or source control.

## Worked examples

**Example 1 — Export formatter settings.** Export only the Java formatter profile needed by a team, then import it in another workspace.

**Example 2 — Share shortcuts carefully.** Export key bindings for personal use but document any custom shortcuts that affect team instructions.

**Example 3 — Check paths.** Review the exported preferences for absolute paths before sending them to another machine.

## Exercises with answers

1. Are all exported preferences safe to apply to any workspace? **Answer:** No; paths and plug-in-specific preferences may not apply.
2. What is usually more portable than a workspace setting? **Answer:** A project/build configuration committed with the project, when the setting belongs to the project.

## Coding challenge — Prepare a portable settings export

Export only a formatter profile and one editor preference, import them into a test workspace, and compare behavior.

**Solution:** Select the minimal preferences, export them, inspect for machine-specific paths, import to the test workspace, then format a sample class. If the result differs, check plug-in versions and profile selection.

Keep a copy of your current preferences before importing a large settings file.

## References

- [Exporting preferences](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-41.htm)
