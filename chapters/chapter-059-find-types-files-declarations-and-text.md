# Chapter 059 — Find Types, Files, Declarations, and Text

Eclipse has different search tools for different questions. Open Type finds Java classes and interfaces. Open Resource finds files in the workspace. Text search finds matching text in selected scopes. Java Search can find declarations, references, and implementations with language awareness.

Choose the narrowest useful scope: current file, selected project, working set, or workspace. Search results can open a file at the match. If expected results are missing, build/refresh the project and confirm filters or closed projects are not excluding it.

## Worked examples

**Example 1 — Find `OrderService`.** Open Type and type part of the name; choose the correct package/project result.

**Example 2 — Find `pom.xml`.** Open Resource and search the resource name.

**Example 3 — Find a string.** Search text for `timeout` within one project to find configuration and source matches.

## Exercises with answers

1. Which search is best for a Java class name? **Answer:** Open Type.
2. How can you reduce unrelated matches? **Answer:** Limit the search scope to the relevant project or working set.

## Coding challenge — Find a method and its callers

Create `Calculator.multiply` and call it from two classes. Find its declaration and references using Java search.

**Solution:** Search for references to `multiply`; Eclipse returns the declaration and calls. Use the result list to open each location. If a call is not found, ensure the project builds and the method name is correct.

Text search can match comments and generated files; inspect each result before changing it.

## References

- [Search dialog](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/reference/ref-31.htm)
