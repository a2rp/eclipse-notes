# Chapter 070 — Organize Packages and Restructure Projects

Package structure should reflect responsibility, not merely file type. A small program can begin with a few packages; a larger application may separate domain, service, persistence, and user-interface code. Avoid creating a package for every class or deeply nested structures that are hard to navigate.

Use Eclipse's Move and Rename refactorings to reorganize Java types. Keep source-root layout aligned with build conventions. After restructuring, check package declarations, module access, resources, tests, and build files. Project references and package visibility can affect whether code still compiles.

## Worked examples

**Example 1 — Move service type.** Move `InvoiceService` into `com.example.billing.service`; review imports at callers.

**Example 2 — Separate tests.** Put test classes in the configured test source folder and use parallel package names where the test framework expects them.

**Example 3 — Avoid cyclic dependencies.** If `ui` calls `service` and `service` calls `ui`, reconsider responsibilities to remove the cycle.

## Exercises with answers

1. What should a package name communicate? **Answer:** The responsibility or domain of its related types.
2. What checks follow a package move? **Answer:** Build, tests, imports, resources, module visibility, and project configuration.

## Coding challenge — Organize a small app

Create `com.example.app`, `com.example.service`, and `com.example.model`; place `Main`, `GreetingService`, and `Greeting` respectively.

**Solution:** Use Eclipse Move to place each type and update imports. `Main` calls the service; the service constructs/uses the model. Build and run to confirm references remain valid.

Do not move files in the operating system while Eclipse is open unless you refresh and repair project metadata afterward.

## References

- [Java refactorings](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/refactoring/ref-refactorings.htm)
