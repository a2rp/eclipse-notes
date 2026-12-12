# Chapter 119 — Guided Project: Build and Test a Maven Application

Build a small Maven application that calculates the total price of an order. You will practice Maven project structure, Java packages, unit tests, build lifecycle, and Eclipse's Maven integration. Create or import a Maven project and confirm the IDE recognizes `pom.xml` before writing code.

Use `src/main/java` for application code and `src/test/java` for tests. Keep the Java version in the build configuration compatible with the JDK you selected in Eclipse. Add JUnit Jupiter as a test-scoped dependency using a version chosen for the project.

## Worked examples

**Example 1 — Domain method.** `total(unitPrice, quantity)` multiplies price by quantity.

**Example 2 — Boundary case.** Quantity zero should yield zero if the requirements allow zero quantity.

**Example 3 — Run lifecycle.** Execute Maven `test` to compile and run tests; `package` also creates the configured artifact after earlier lifecycle phases.

## Exercises with answers

1. Where does `OrderCalculator.java` go? **Answer:** Under `src/main/java` in its package directory.
2. Where does its JUnit test go? **Answer:** Under `src/test/java` in the corresponding test package.

## Coding challenge — Test the total

Implement and test:

```java
public class OrderCalculator {
    public double total(double unitPrice, int quantity) {
        return unitPrice * quantity;
    }
}
```

**Solution test:** Assert `total(2.5, 4)` equals `10.0` within a small floating-point delta, and assert `total(2.5, 0)` equals `0.0`. Run as JUnit Test and with Maven's `test` goal.

## Complete test example

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

class OrderCalculatorTest {
    @Test
    void multipliesPriceByQuantity() {
        assertEquals(10.0, new OrderCalculator().total(2.5, 4), 0.0001);
    }
}
```

**Expected result:** The test passes. If JUnit types are unresolved, verify the test dependency and refresh the Maven project; do not add unrelated JARs manually.

## References

- [Maven getting started](https://maven.apache.org/guides/getting-started/index.html)
