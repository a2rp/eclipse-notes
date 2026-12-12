# Chapter 033 — Organize Imports and Resolve Import Errors

An import lets a source file refer to a type by its simple name. `java.lang` types such as `String` are imported implicitly. Other types need an explicit import or a fully qualified name. Eclipse can add a missing import and organize or remove unused imports. If two imported packages contain the same type name, use a fully qualified name or choose the correct import.

Import organization does not install a library. If a type is not found, it may be absent from the project's build path. First confirm spelling and package, then confirm the dependency is configured and downloaded or available.

## Worked examples

**Example 1 — Add `List`.** Use `List<String>` and apply the import fix for `java.util.List`.

**Example 2 — Clean imports.** Run Organize Imports to add known missing imports and remove unused ones.

**Example 3 — Resolve ambiguity.** If both `java.util.Date` and `java.sql.Date` are relevant, write one fully qualified name or use a clear wrapper method.

## Exercises with answers

1. Does Organize Imports add an external library to the project? **Answer:** No. It manages source imports for types already on the build path.
2. Why can two types with the same simple name be ambiguous? **Answer:** The compiler cannot infer which package's type you intend.

## Coding challenge — Use a collection

Write a method that creates a list of two names and prints each one.

```java
import java.util.List;
class Names {
    static void printNames() {
        List<String> names = List.of("Asha", "Ravi");
        names.forEach(System.out::println);
    }
}
```

**Solution:** Add the `java.util.List` import, run `printNames`, and the Console shows `Asha` then `Ravi`. If `List.of` is unavailable, the project's Java level may be too old or the runtime configuration may not match.

Do not fix a missing import by adding arbitrary JARs; identify the actual type and dependency first.

## References

- [Organize imports](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-35.htm)
