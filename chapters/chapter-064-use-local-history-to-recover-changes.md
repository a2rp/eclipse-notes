# Chapter 064 — Use Local History to Recover Changes

Eclipse local history keeps earlier saved versions of files according to workspace settings. It can help recover an accidental edit or compare a file with its prior state. Local history is not a backup strategy and may be limited by retention or workspace loss. Use Git or another version-control system for durable project history.

To inspect history, select a file and open Compare With > Local History or Replace With > Local History. Review the difference before replacing current contents. Unsaved editor text may need to be saved or copied separately because local history generally records saved states.

## Worked examples

**Example 1 — Compare revisions.** Select a Java file, compare it with a timestamped local-history entry, and inspect changed lines.

**Example 2 — Restore one file.** Replace the current file with a chosen saved state after confirming it contains the desired version.

**Example 3 — Recover a deleted file.** Use local history on its project/folder when available, or restore from Git if history is absent.

## Exercises with answers

1. Is local history guaranteed to survive deleting the workspace? **Answer:** No.
2. Why compare before restoring? **Answer:** To avoid replacing newer work with an older version accidentally.

## Coding challenge — Recover a method

Save a method returning `a + b`, change it to `a - b`, then recover the earlier version using local history.

**Solution:** Open the file's local history, compare the saved entries, and restore the version containing addition. Run a test such as `add(5, 2)`; expected result is `7`.

For important changes, commit to Git before experimenting; local history is a convenience layer only.

## References

- [Local history](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-12.htm)
