# Chapter 023 — Manage Files, Folders, and Project Resources

Eclipse resources include files and folders in a project: Java source, images, text, configuration, and build files. Create them through the project view or through a wizard so Eclipse records them in the right place. A source folder tells Java tooling where to find code; a regular resource folder may hold files copied or read by the application.

Use meaningful names and a predictable structure. Java source files generally belong under a source folder, with package folders matching their package names. Keep generated output separate from hand-written source. If files are changed outside Eclipse, refresh the project so its view matches the file system.

## Worked examples

**Example 1 — Create a class.** Right-click `src` > New > Class, enter package `com.example`, and class name `Greeter`.

**Example 2 — Add a text resource.** Create a `resources` folder and add `message.txt`; configure it to be available to the application if the build setup requires that.

**Example 3 — Rename safely.** Rename a Java type through Eclipse's refactoring command so references can be updated, rather than renaming only the disk file.

## Exercises with answers

1. Where should Java source normally go? **Answer:** In a configured source folder such as `src` or a build-tool source directory.
2. What should you do after editing files outside the IDE? **Answer:** Refresh the project or enable the relevant refresh behavior.

## Coding challenge — Store and read a resource

Create `src/main/resources/greeting.txt` containing `Hello, resource!`. In a Maven project, read it from the classpath:

```java
try (var in = Main.class.getResourceAsStream("/greeting.txt")) {
    if (in != null) System.out.println(new String(in.readAllBytes()));
}
```

**Solution:** Place the file in the resource directory and run `Main`; it prints the message. The `null` check handles a missing resource. Non-Maven projects may need a resource folder added to the build path.

Do not keep generated `.class` files mixed with source files.

## References

- [Workbench resources](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-7.htm)
