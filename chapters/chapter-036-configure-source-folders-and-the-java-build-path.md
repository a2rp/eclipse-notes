# Chapter 036 — Configure Source Folders and the Java Build Path

The Java build path tells Eclipse where source code and required types are located, and where compiled output should go. A source folder contains Java packages. Common layouts include a simple `src` folder and the Maven layout `src/main/java` with tests in `src/test/java`. A source folder is not just an ordinary directory: the Java builder treats its contents as compilation units.

Open project Properties > Java Build Path to inspect Source, Projects, Libraries, and related tabs. Add or remove folders deliberately. If the same directory is added twice or source is placed outside configured roots, Eclipse may report missing types or compile the wrong files.

## Worked examples

**Example 1 — Add a source directory.** Create `src` and mark it as a source folder; place package `com.example` and `Main.java` beneath it.

**Example 2 — Maven source layout.** Import a Maven project; `src/main/java` should be recognized as main source and `src/test/java` as test source through Maven configuration.

**Example 3 — Fix unresolved class.** If `Helper.java` exists but is not recognized, check that its folder is a source root and its package declaration matches its path.

## Exercises with answers

1. What does a source folder tell Eclipse? **Answer:** Where Java source compilation units are located.
2. Why can a visible `.java` file still fail to compile? **Answer:** It may be outside a configured source root or have a mismatched package/build setup.

## Coding challenge — Add a utility source folder

Create `src` with package `com.example.util`, class `TextTools`, and call its method from `Main`.

```java
package com.example.util;
public class TextTools {
    public static String upper(String text) { return text.toUpperCase(); }
}
```

**Solution:** Ensure `src` is on the Java build path, keep the package declaration and directory aligned, then import `com.example.util.TextTools` in `Main`. Calling `TextTools.upper("eclipse")` returns `ECLIPSE`.

Do not fix a source-root problem by copying the class into several folders; correct the project layout instead.

## References

- [Java build path](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/concepts/concept-java-build-path.htm)
