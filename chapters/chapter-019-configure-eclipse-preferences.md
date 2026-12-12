# Chapter 019 — Configure Eclipse Preferences

Preferences customize Eclipse behavior for the current workspace or IDE installation. They include editor settings, Java formatting, compiler options, installed runtimes, key bindings, and plug-in behavior. A project can also define settings of its own; those project settings may override some workspace defaults.

Use the Preferences search field to find a setting by name. Change one setting at a time and observe the effect. Some changes apply immediately; others need a restart or a project rebuild. Before sharing a project, decide which settings belong to the project and which should remain personal.

## Worked examples

**Example 1 — Change the editor tab width.** Search Preferences for the Java editor's formatting or indentation options, set the desired width, then format a test class.

**Example 2 — Configure a JDK.** Open Installed JREs, add the JDK installation, and select it as the default if appropriate.

**Example 3 — Find a setting.** Search for `compiler compliance` instead of expanding every preference category.

## Exercises with answers

1. Where should a team-wide formatter rule live: only in one developer's workspace or in shared project settings? **Answer:** In shared project settings when supported, so teammates can use the same rule.
2. What should you do if a preference change has no visible effect? **Answer:** Check whether project settings override it and whether a rebuild or restart is required.

## Coding challenge — Compare preference scopes

Change a personal editor preference and inspect a project's Java compiler settings. Record which one is workspace-wide and which one is project-specific.

**Solution:** A general editor appearance preference is commonly workspace-level; compiler compliance can be configured per project. Exact scope depends on the setting, so read its location and project property page.

Avoid exporting personal paths or machine-specific JDK locations as if they were portable team configuration.

## References

- [Preferences](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-17.htm)
