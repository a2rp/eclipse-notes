# Chapter 030 — Create and Use Code Templates

Templates expand short patterns into code. Eclipse includes templates for common Java constructs, and users can define their own. A template can insert fixed text and, in supported editors, use variables or linked editing positions. Templates reduce repetitive typing but do not replace understanding of the generated code.

Find templates in Java editor preferences. Use a short unique name, a clear description, and a pattern that matches your team's conventions. Test a template in a scratch class before relying on it. Avoid a template that inserts unsafe defaults, hard-coded secrets, or outdated API calls.

## Worked examples

**Example 1 — Main method.** A built-in `main` template can expand to `public static void main(String[] args) { }`.

**Example 2 — Add a logging template.** Define a pattern such as `System.out.println(${word});`, then replace the placeholder with an expression.

**Example 3 — Reuse a test method shape.** A template can insert an annotation and method skeleton; add meaningful assertions afterward.

## Exercises with answers

1. What should you inspect after a template expands? **Answer:** Generated imports, placeholders, method signatures, and any assumptions in the code.
2. Where are Java templates configured? **Answer:** In the Java editor's Templates preferences.

## Coding challenge — Make a greeting template

Create a template named `helloLine` that inserts a `println` statement with an editable message.

**Solution pattern:** `System.out.println("${message}");`. Invoke it in a method, fill `message` with `"Hello"`, and run the class. The output is `Hello`.

If your template does not appear, check its context (Java statement, type body, or comment) and its name/prefix.

## References

- [Code templates](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-templates.htm)
