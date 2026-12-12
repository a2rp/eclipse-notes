# Chapter 025 — Create Packages and Organize Java Code

A Java package groups related types and provides a namespace. The declaration at the top of a source file should agree with its directory structure. Package names conventionally use lowercase reverse-domain segments, such as `com.example.inventory`. The same simple class name can exist in different packages because its fully qualified name includes the package.

Create a package inside a Java source folder using New > Package. Create classes inside that package. Use imports to refer to types from other packages; `java.lang` types are available without explicit imports. Avoid the default package for anything beyond tiny experiments because named packages cannot conveniently use types from it.

## Worked examples

**Example 1 — Declare a package.** A file at `src/com/example/app/Main.java` begins with `package com.example.app;`.

**Example 2 — Import a type.** `import java.util.ArrayList;` lets code use `ArrayList` without writing the full name every time.

**Example 3 — Resolve a name conflict.** If two packages contain `Date`, use a fully qualified name for one of them to remove ambiguity.

## Exercises with answers

1. What is the fully qualified name of `Book` in `com.example.library`? **Answer:** `com.example.library.Book`.
2. Why avoid the default package for larger code? **Answer:** It weakens organization and creates interoperability limits with named packages.

## Coding challenge — Organize a greeting service

Create package `com.example.greetings`, class `GreetingService`, and class `Main` that calls `greeting()`.

```java
package com.example.greetings;
public class GreetingService {
    public String greeting() { return "Hello from a package"; }
}
```

**Solution:** Put both classes in the same package (with matching `package` declarations). In `Main.main`, create `new GreetingService()` and print `service.greeting()`. The output is `Hello from a package`.

Do not manually create a directory with a package name that disagrees with the source declaration; let the New Package wizard keep them aligned.

## References

- [Java packages](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/concepts/concept-java-packages.htm)
