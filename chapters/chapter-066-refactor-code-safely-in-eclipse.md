# Chapter 066 — Refactor Code Safely in Eclipse

Refactoring changes a program's internal structure while preserving its externally visible behavior. Eclipse's Java refactorings understand symbols and references, so they can update usages when a class or method is renamed or moved. A text replacement can change comments or unrelated names and miss references, so use language-aware refactoring for Java elements.

Before a large refactor, ensure the project builds and tests pass. Make one focused change, inspect the preview when offered, review the Git diff, then run tests again. Refactoring tools cannot understand every reflection-based or external reference, so verify those manually.

## Worked examples

**Example 1 — Rename a method.** Select its declaration, invoke Refactor > Rename, inspect affected call sites, and apply.

**Example 2 — Extract a method.** Select repeated logic and extract it into a named method with inferred parameters and return value.

**Example 3 — Preview a move.** Preview references before moving a type to another package.

## Exercises with answers

1. Why run tests before and after refactoring? **Answer:** Before tests establish current behavior; after tests check that the structural change preserved it.
2. Why is plain Find/Replace risky for Java symbols? **Answer:** It may change unrelated text and miss semantic references.

## Coding challenge — Extract a calculation

Move `price * quantity` from a long method into `calculateTotal(price, quantity)`.

**Solution:** Select the expression and use Extract Method, name it `calculateTotal`, and review generated parameters/return. Verify `calculateTotal(3.0, 4)` returns `12.0` and run tests.

Commit or otherwise checkpoint before a broad refactor so the original state is easy to restore.

## References

- [Java refactoring](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/concepts/concept-refactoring.htm)
