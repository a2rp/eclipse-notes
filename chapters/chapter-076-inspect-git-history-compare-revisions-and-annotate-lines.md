# Chapter 076 — Inspect Git History, Compare Revisions, and Annotate Lines

Git history records commits, authors, messages, and changed files. EGit can show repository history, compare a file with an earlier revision, and annotate lines with the commit that last changed them. These tools help answer when and why code changed, but a commit message may not contain the full design context.

Use history before reverting or editing unfamiliar code. Compare the current file with the selected revision and inspect related files. Blame/annotate identifies the last commit touching each line, not necessarily the person responsible for the whole feature.

## Worked examples

**Example 1 — Open history.** Select a project or file and open Team > Show in History; choose a commit to inspect its changes.

**Example 2 — Compare revisions.** Compare the current file with a prior commit to see added and removed lines.

**Example 3 — Annotate.** Show blame/annotate to find the commit associated with a particular line, then open that commit's full diff.

## Exercises with answers

1. Does blame identify the only person who understands a line? **Answer:** No; it identifies the last commit that changed it.
2. What should you inspect before reverting a commit? **Answer:** Its full diff, affected files, dependent changes, and tests.

## Coding challenge — Trace a regression

A method changed recently and now returns the wrong value. Use history to compare its current version with the last known good version.

**Solution:** Find the file history, identify the change that altered the calculation, compare both revisions, and restore or correct the intended logic. Add a regression test so the expected result remains protected.

Do not rewrite shared history to hide a mistake; use a new corrective commit unless your team has explicitly agreed otherwise.

## References

- [EGit history](https://help.eclipse.org/latest/topic/org.eclipse.egit.doc/help/EGit/User_Guide/History_View.html)
