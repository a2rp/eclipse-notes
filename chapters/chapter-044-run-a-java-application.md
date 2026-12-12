# Chapter 044 — Run a Java Application

A Java application commonly starts from a `public static void main(String[] args)` method. Eclipse can run the selected class as a Java Application and shows standard output and errors in Console. Before launching, the project must compile and the selected runtime must be configured.

The Run button may repeat the last launch. When several classes have `main`, select the intended class or edit the launch configuration. A successful build does not guarantee that the correct class is being run; verify the project, main type, and console title.

## Worked examples

**Example 1 — Main method:** `public static void main(String[] args) { System.out.println("Ready"); }` prints `Ready`.

**Example 2 — Run from Package Explorer.** Right-click the class > Run As > Java Application.

**Example 3 — Stop a long program.** Use the Console/Debug toolbar's Terminate action when a process is waiting or looping indefinitely.

## Exercises with answers

1. What method signature is the standard Java entry point? **Answer:** `public static void main(String[] args)`.
2. Where does `System.out.println` output appear in Eclipse? **Answer:** Console view.

## Coding challenge — Sum command-line values

Add a main method that prints the sum of 8 and 12.

```java
public class SumApp {
    public static void main(String[] args) {
        int sum = 8 + 12;
        System.out.println(sum);
    }
}
```

**Solution:** Run `SumApp`; Console displays `20`. Then change one value and rerun to verify you are launching the intended class.

If Run As is missing, check for the entry point, syntax errors, Java nature, build path, and selected resource.

## References

- [Running Java programs](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/gettingStarted/qs-3.htm)
