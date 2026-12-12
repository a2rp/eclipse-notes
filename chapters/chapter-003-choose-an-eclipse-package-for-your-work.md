# Chapter 003 — Choose an Eclipse Package for Your Work

Eclipse distributions are preselected collections of the workbench and plug-ins. Choose one based on the work you intend to do, not on the project name. A Java-focused package is a straightforward start for learning Java. A package focused on enterprise or web work may include extra server and web tools. C or C++ work typically needs the C/C++ Development Tooling (CDT).

The exact names and contents of downloadable packages can change over time. Check the package description shown by the installer or download page before selecting it. You can add many features later through the IDE's installation and plug-in tools, so the initial choice does not permanently lock a project to one tool set.

A package is not the same thing as a Java package. An Eclipse distribution is an installable IDE bundle. A Java package is a namespace such as `com.example.school` used to organize Java classes.

## Worked examples

**Example 1 — First Java class.** Choose an Eclipse package that includes Java Development Tools. Create a Java project and confirm that the New menu offers Java class creation.

**Example 2 — C project.** If your goal is C programming, choose a distribution with CDT or install CDT. A Java-only install may not provide the C project wizard initially.

**Example 3 — Start small.** If you only need basic Java, begin with the Java tools. Add a web or database plug-in only when your project needs it.

## Exercises with answers

1. You want to learn Java classes and debugging. What capability must your package include? **Answer:** Eclipse's Java Development Tools (JDT).
2. Does choosing a package decide which programming languages Java itself supports? **Answer:** No. The package decides which IDE tools are preinstalled; it does not change the Java language.

## Coding challenge — Match the tool to the goal

Choose the needed IDE capability for each task: (a) edit and debug Java, (b) edit and build C++, (c) run a Java web app on a local server.

**Solution:** (a) JDT; (b) CDT; (c) web/server tooling such as Web Tools Platform plus a compatible server integration. Verify the current package description before installing because bundle contents vary.

A common mistake is selecting every available plug-in at the start. Extra tools can make the interface harder to learn; add only what the current goal requires.

## References

- [Eclipse packages](https://www.eclipse.org/downloads/packages/)
