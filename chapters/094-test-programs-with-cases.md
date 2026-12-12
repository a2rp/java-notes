# 094 - Test Programs with Cases

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 093-design-clear-program-logic - Design Clear Program Logic

**Core idea:** Check program behavior with expected-versus-actual results, including normal, boundary, and invalid cases.

| [Previous: Design Clear Program Logic](093-design-clear-program-logic.md) | [All chapters](../README.md) | [Next: Create Files and Directories](097-create-files-and-directories.md) |
| --- | :---: | ---: |

## Choose useful test cases

A test case gives an input and the expected result. Include a typical case, smallest or largest allowed values, empty input when valid, and invalid input when validation is required.

For a method that splits minutes into hours, test 0, 59, 60, and 135. These cases cover boundaries around a conversion.

## Compare expected and actual values

A tiny manual test harness can compare a result with an expected value and report a failure. A test should fail loudly when the result differs.

```java
if (actual != expected) {
    throw new AssertionError("expected " + expected + " but got " + actual);
}
```

## Assertions and dedicated test tools

Java's `assert` statement is disabled by default unless the program is run with `-ea`, so do not rely on it for checks that must always run. For larger projects, a test framework such as JUnit can organize tests, but small learning examples can use explicit checks without extra dependencies.

Keep test inputs deterministic and make each test focused on one behavior.

## Solved review questions

1. **Name three categories of test cases.**

   Typical, boundary, and invalid-input cases.

2. **Are Java assert statements always enabled?**

   No. They generally require the `-ea` runtime option.

3. **What should a test do when actual output differs from expected?**

   Report a failure clearly so the mismatch cannot be mistaken for success.

## Solved exercises

1. **List boundary tests for a method accepting values from 1 through 10.**

   Test 1 and 10 as valid boundaries, and 0 and 11 as invalid neighbors.

2. **Why test an empty collection if the method accepts collections?**

   It can expose assumptions such as dividing by zero or accessing the first item.

3. **What is an expected-versus-actual check?**

   A comparison between the known correct result and the program result.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class CaseTests {
    static int clamp(int value, int minimum, int maximum) {
        return Math.max(minimum, Math.min(value, maximum));
    }

    static void check(int expected, int actual, String label) {
        if (expected != actual) {
            throw new AssertionError(label + ": expected " + expected + " but got " + actual);
        }
    }

    public static void main(String[] args) {
        check(5, clamp(5, 1, 10), "middle value");
        check(1, clamp(-3, 1, 10), "lower boundary");
        check(10, clamp(14, 1, 10), "upper boundary");
        System.out.println("All cases passed.");
    }
}
```

| [Previous: Design Clear Program Logic](093-design-clear-program-logic.md) | [All chapters](../README.md) | [Next: Create Files and Directories](097-create-files-and-directories.md) |
| --- | :---: | ---: |
## References

- [JUnit 5 user guide](https://junit.org/junit5/docs/current/user-guide/)
