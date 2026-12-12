# Chapter 120 — Guided Project: Debug and Refactor an Existing Project

Use this exercise to practice finding a defect before changing code. Start with a small cart calculator, reproduce the incorrect result, use Eclipse's debugger to inspect values, write a regression test, then refactor for clarity. Keep a Git checkpoint so you can compare the fix with the original.

## Starting code with a defect

```java
static double total(double price, int quantity) {
    return price + quantity; // bug: should multiply
}
```

For price `5.0` and quantity `3`, the intended total is `15.0`, but the method returns `8.0`.

## Worked examples

**Example 1 — Reproduce.** Run `total(5.0, 3)` and record actual `8.0` versus expected `15.0`.

**Example 2 — Debug.** Break on the return statement and inspect `price` and `quantity`; confirm both inputs are correct and the operator is wrong.

**Example 3 — Refactor.** Rename the method to `calculateSubtotal` if that better describes its role; use Eclipse Rename and inspect callers.

## Exercises with answers

1. What is the smallest behavior fix? **Answer:** Replace `price + quantity` with `price * quantity`.
2. Why add a test before/with the fix? **Answer:** It reproduces the bug and prevents its return.

## Coding challenge — Add validation

Decide how negative quantity should behave and test that decision.

**Solution:** One clear policy is to reject negative quantity with `IllegalArgumentException`; implement the check before multiplication and add a test expecting the exception. If the domain allows returns, choose a different explicit rule and test it.

## Complete corrected method

```java
static double calculateSubtotal(double price, int quantity) {
    if (quantity < 0) {
        throw new IllegalArgumentException("quantity cannot be negative");
    }
    return price * quantity;
}
```

**Expected result:** `calculateSubtotal(5.0, 3)` returns `15.0`; negative quantity is rejected. Run focused tests and the full project suite after refactoring.

## References

- [Eclipse Java debugging](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-debug.htm)
