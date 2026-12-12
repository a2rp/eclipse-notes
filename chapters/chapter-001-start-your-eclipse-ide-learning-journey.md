# Chapter 001 — Start Your Eclipse IDE Learning Journey

Eclipse is a desktop application for creating and maintaining software. It puts a code editor, project files, build tools, test tools, and a debugger in one workbench. An IDE does not write a program for you: it helps you organize, run, inspect, and improve the program you write.

## A beginner's path

1. Install a Java Development Kit (JDK), then install Eclipse IDE.
2. Create a workspace: the place Eclipse uses to organize projects and IDE settings.
3. Create a Java project and a class containing `main`.
4. Run it, read its output in the Console, then debug it one line at a time.
5. Add tests and version control as the project grows.

A simple Java program looks like this:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello from Eclipse!");
    }
}
```

The editor helps you type and navigate the source. The Java builder checks it and produces bytecode. The launcher starts the program. The debugger lets you pause and inspect its state. These are separate tools working together.

## Worked examples

**Example 1 — Find the output.** `System.out.println(2 + 3);` prints `5`, because Java evaluates the expression before printing.

**Example 2 — Fix a compile error.** If `System.out.println("Hi")` has no semicolon, Eclipse marks the line. Add `;`, save, and wait for the error marker to disappear.

**Example 3 — Change and rerun.** Change `"Hello from Eclipse!"` to `"My first project"`, save, and run again. The Console should show the new text.

## Exercises with answers

1. What is the workspace for? **Answer:** It stores the projects and workspace-level settings Eclipse manages.
2. Does Eclipse replace the JDK? **Answer:** No. The JDK supplies Java tools; Eclipse is the IDE that helps you use them.

## Coding challenge — Personal greeting

Change the program so it prints your name and one learning goal on separate lines.

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Name: Ashish");
        System.out.println("Goal: Learn Java with Eclipse");
    }
}
```

Replace the sample name and goal with your own. A common beginner mistake is to expect the IDE to save unsaved edits before a run; save the file first so the run uses the version you can see.

**Solution:** The program prints `Name: Ashish` and `Goal: Learn Java with Eclipse`, each on its own line. Replace those two string values with your own name and learning goal, save the file, and run `Hello` again.

## References

- [Eclipse IDE User Guide](https://help.eclipse.org/latest/index.jsp)
