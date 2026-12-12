# Chapter 109 — Improve Eclipse Startup and Project Performance

Large workspaces can take time to start and build. Performance depends on project size, installed plug-ins, indexes, available memory, storage speed, and build configuration. Start by identifying the slow step: application launch, workspace loading, indexing, auto-build, or a specific plug-in.

Close projects you do not need, remove unused plug-ins carefully, and exclude generated directories from search/indexing when supported. Keep enough memory available for the IDE and build processes. Do not increase JVM heap arbitrarily; more memory can increase garbage-collection pauses or compete with the operating system.

## Worked examples

**Example 1 — Separate startup from build delay.** Time Eclipse launch with a small workspace, then open the large project and compare.

**Example 2 — Reduce auto-build work.** Check project dependencies and builders rather than disabling all building without a plan.

**Example 3 — Use Error Log.** Inspect repeated plug-in errors that may slow workspace startup.

## Exercises with answers

1. What should you measure before changing settings? **Answer:** Which phase is slow and how long it takes.
2. Is deleting `.metadata` a safe first performance fix? **Answer:** No; it can reset workspace state and should not be the first step.

## Coding challenge — Create a performance checklist

Record startup time, workspace load time, build time, open projects, and recent plug-in changes.

**Solution:** Compare before/after one controlled change at a time. Keep the change only if it improves the measured bottleneck without breaking project tools.

If performance worsens after a plug-in install, isolate that plug-in before changing project source or deleting indexes.

## References

- [Eclipse startup options](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.isv/reference/misc/runtime-options.html)
