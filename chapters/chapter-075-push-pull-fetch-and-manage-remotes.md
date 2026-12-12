# Chapter 075 — Push, Pull, Fetch, and Manage Remotes

A remote is a named reference to another Git repository, commonly `origin`. Fetch downloads remote branch and tag information but does not integrate it into your current branch. Pull fetches and then integrates changes, often by merge or rebase depending on configuration. Push uploads local commits to a remote branch.

Check the current branch and remote before synchronizing. A push can be rejected if the remote has commits you do not have; fetch, review, and integrate those changes rather than force-pushing casually. Avoid force push on shared branches because it can overwrite collaborators' history.

## Worked examples

**Example 1 — Fetch.** Fetch origin, then inspect whether `origin/main` has new commits.

**Example 2 — Pull.** Pull the intended remote branch when your local state is ready to integrate it.

**Example 3 — Push.** Push the current feature branch and set its upstream if this is the first push.

## Exercises with answers

1. Does Fetch modify your checked-out files? **Answer:** Not by itself; it updates remote-tracking information.
2. Why can Push be rejected? **Answer:** The remote branch may contain commits not present in your local branch or permissions may be insufficient.

## Coding challenge — Synchronize safely

Fetch a remote, inspect incoming commits, integrate the intended branch, run tests, then push.

**Solution:** Fetch first; compare the remote-tracking branch with your current branch. Merge or rebase according to team policy, resolve conflicts, test, and push. Never force push just to bypass a rejection without understanding the history.

If a repository has multiple remotes, confirm the destination name before pushing sensitive or unpublished work.

## References

- [EGit remote operations](https://help.eclipse.org/latest/topic/org.eclipse.egit.doc/help/EGit/User_Guide/Tasks.html)
