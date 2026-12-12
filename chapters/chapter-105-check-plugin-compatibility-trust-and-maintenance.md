# Chapter 105 — Check Plugin Compatibility, Trust, and Maintenance

A plug-in affects the IDE, so evaluate it like any other software dependency. Check whether it supports your Eclipse release and Java runtime, when it was maintained, how it is distributed, what permissions or access it requests, and whether the project is still active. Compatibility badges do not replace testing on a safe workspace.

Prefer a small set of maintained tools. Keep a record of versions needed by the team and remove unused plug-ins to reduce conflicts. If a plug-in is abandoned, consider a supported alternative or built-in feature rather than depending on an unmaintained extension for critical work.

## Worked examples

**Example 1 — Verify compatibility.** Compare the plug-in's supported platform range with your installed Eclipse release.

**Example 2 — Test isolation.** Install a candidate in a separate Eclipse installation or test workspace before using it on important work.

**Example 3 — Review maintenance.** Check release activity, issue resolution, and documented migration path.

## Exercises with answers

1. Is a plug-in safe just because it installs successfully? **Answer:** No. Installation success only means its requirements were met; trust and behavior still need evaluation.
2. What is a warning sign for a critical tool? **Answer:** No maintenance, unclear source, incompatible requirements, or unresolved issues affecting your workflow.

## Coding challenge — Score a plug-in candidate

Create a checklist with compatibility, source, maintenance, dependencies, permissions, and rollback plan; decide whether to install.

**Solution:** Install only when each critical item is acceptable, then test it in isolation and keep a removal/recovery plan. If source or compatibility is unclear, do not use it for sensitive or production work.

Keep plug-in updates deliberate; uncontrolled changes can make teammates' IDEs behave differently.

## References

- [Eclipse software installation](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-124.htm)
