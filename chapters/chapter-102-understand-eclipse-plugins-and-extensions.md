# Chapter 102 — Understand Eclipse Plugins and Extensions

A plug-in adds capabilities to Eclipse. It may contribute views, editors, wizards, commands, builders, or language support. Features are packaged collections of plug-ins. Installing a plug-in can change the workbench and dependencies, so plan updates and keep a recoverable workspace backup for important projects.

Prefer plug-ins that are maintained, compatible with your Eclipse version, and needed for a real task. Read the requested permissions and installation details. If Eclipse becomes unstable after an installation, use its installation details or a clean test workspace to isolate the problem.

## Worked examples

**Example 1 — Add a formatter.** Install one compatible formatter plug-in, configure its profile, and test it on a sample file.

**Example 2 — Confirm installation.** Inspect Installation Details or About Plug-ins to see installed features.

**Example 3 — Isolate an issue.** Start a separate test workspace or disable the recently installed feature if supported.

## Exercises with answers

1. What is a plug-in? **Answer:** An installable extension that contributes functionality to Eclipse.
2. Why test before installing many plug-ins? **Answer:** It makes conflicts and regressions easier to identify.

## Coding challenge — Evaluate a proposed plug-in

Before installing a new editor, record its purpose, compatibility, maintenance status, required dependencies, and a way to revert.

**Solution:** Install only if it supports the current Eclipse release and fills a real need; test it in a small project, keep a workspace backup, and record the installation version. Otherwise use built-in tools or defer installation.

A plug-in can run code inside the IDE; treat its source and update channel as software you trust with your workspace.

## References

- [Eclipse plug-in development](https://help.eclipse.org/latest/topic/org.eclipse.pde.doc.user/guide/intro/pde_overview.htm)
