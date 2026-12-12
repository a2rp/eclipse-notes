# Chapter 063 — Track TODO Tasks, Bookmarks, and Annotations

Tasks and TODO tags help record work in source. A comment such as `// TODO: validate empty input` may appear in the Tasks view according to configured task tags. Bookmarks mark locations for quick return. Annotations in the editor ruler can represent errors, warnings, breakpoints, tasks, or version-control changes.

Use TODO comments for actionable work with context, not as a substitute for a proper issue tracker in team projects. Avoid leaving vague comments such as `TODO: fix`; state the condition or expected behavior. Remove stale tasks when completed.

## Worked examples

**Example 1 — Add a TODO.** Write `// TODO: reject negative quantity` and inspect Tasks view after the builder refreshes.

**Example 2 — Add a bookmark.** Place a bookmark at a complex method and use the Bookmarks view to return later.

**Example 3 — Read ruler markers.** Hover a marker to identify whether it is a warning, breakpoint, task, or other annotation.

## Exercises with answers

1. Is a TODO comment the same as a tracked team issue? **Answer:** Not necessarily; it is a source marker and may not be assigned or prioritized.
2. What makes a TODO useful? **Answer:** It explains a specific pending action or condition.

## Coding challenge — Turn a vague TODO into a useful one

Replace `// TODO: improve` in a method with an actionable comment, implement the behavior, then remove the comment.

**Solution:** Example: `// TODO: reject null names before formatting` becomes a null check with a clear exception or fallback. Remove the TODO when behavior is complete and tested.

Do not treat annotations as decoration; check the corresponding view and resolve relevant errors before delivery.

## References

- [Tasks view](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/reference/ref-27.htm)
