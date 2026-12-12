# 138 - Test Java Code with JUnit

**Course section:** Section 21 - Java streams, testing, builds, and modern syntax

**Prerequisites:** Chapter 137-process-collections-with-java-streams - Process Collections with Java Streams

**Core idea:** Write repeatable unit tests that call a small unit of code and verify its results with assertions.

| [Previous: Process Collections with Java Streams](137-process-collections-with-java-streams.md) | [All chapters](../README.md) | [Next: Build Java Projects with Maven](139-build-java-projects-with-maven.md) |
| --- | :---: | ---: |

## Test one behavior at a time

A unit test calls a method with known input and checks the expected result. JUnit Jupiter uses `@Test` to mark test methods and assertions such as `assertEquals`, `assertTrue`, and `assertThrows` to report failures.

Tests should be repeatable and should not depend on their execution order.

## Set up and clean up

`@BeforeEach` runs before each test method and is useful for fresh test data. `@AfterEach` can release resources created by a test. Keep tests independent so one test's mutation does not affect another.

## Run tests through a build tool

JUnit is an external dependency. A Maven project declares it in `pom.xml`, then `mvn test` compiles and runs test sources under `src/test/java`. The current JUnit 6 line requires Java 17 or newer, so check the version against the project's JDK.

A failing assertion points to a mismatch between expected and actual behavior. Fix the code or the test expectation based on the intended contract, not merely to make the test green.

## Solved review questions

1. **What does @Test mark?**

   A method that JUnit should run as a test.

2. **Which assertion checks that an operation throws a particular exception?**

   `assertThrows`.

3. **Why should tests be independent?**

   A test should give the same result regardless of which other tests ran first.

## Solved exercises

1. **Test that 2 + 3 returns 5.**

   Call `assertEquals(5, calculator.add(2, 3))`.

2. **What does @BeforeEach do?**

   Runs its method before each test method.

3. **Where do Maven test source files normally go?**

   Under `src/test/java`.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class Calculator {
    int divide(int numerator, int denominator) {
        if (denominator == 0) {
            throw new IllegalArgumentException("denominator must not be zero");
        }
        return numerator / denominator;
    }
}

class CalculatorTest {
    private final Calculator calculator = new Calculator();

    @Test
    void dividesWholeNumbers() {
        assertEquals(4, calculator.divide(20, 5));
    }

    @Test
    void rejectsZeroDenominator() {
        assertThrows(IllegalArgumentException.class,
            () -> calculator.divide(20, 0));
    }
}
```

| [Previous: Process Collections with Java Streams](137-process-collections-with-java-streams.md) | [All chapters](../README.md) | [Next: Build Java Projects with Maven](139-build-java-projects-with-maven.md) |
| --- | :---: | ---: |
## References

- [JUnit 5 user guide](https://junit.org/junit5/docs/current/user-guide/)
