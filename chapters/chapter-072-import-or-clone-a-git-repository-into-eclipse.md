# Chapter 072 — Import or Clone a Git Repository into Eclipse

Cloning creates a local copy of a remote Git repository. Importing an existing local repository makes its projects visible in Eclipse. EGit's Git perspective and import wizards can perform these steps; exact labels may vary. A cloned repository is not necessarily an Eclipse project yet, so select the appropriate import option for its structure.

Choose a stable clone directory and branch. If a repository contains Maven or Gradle files, use the matching project import wizard so its build model is recognized. Do not clone into an existing non-empty project folder unless you understand the consequences.

## Worked examples

**Example 1 — Clone.** Use Clone a Git Repository, enter the remote URL, authenticate securely, select a branch, and choose a local directory.

**Example 2 — Import Maven.** After cloning a repository with `pom.xml`, import it as an Existing Maven Project.

**Example 3 — Import plain Java.** Use the existing Java project wizard when `.project` and Java settings are present.

## Exercises with answers

1. Does cloning automatically make every folder a Java project? **Answer:** No; import according to the repository's project/build structure.
2. Where should credentials be stored? **Answer:** Use the credential manager or secure authentication flow, not hard-coded project files.

## Coding challenge — Clone and inspect safely

Clone a small repository, import its project, inspect its branch and remote, then make no edits until you understand its layout.

**Solution:** Confirm the working tree is clean, identify the current branch and remote in Git Repositories, and open the README/project files. This verifies the clone without changing shared history.

If authentication fails, check the account's configured credential helper and access permissions; never paste a personal token into source code.

## References

- [EGit cloning repositories](https://help.eclipse.org/latest/topic/org.eclipse.egit.doc/help/EGit/User_Guide/Tasks.html)
