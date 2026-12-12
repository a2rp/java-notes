# 088 - Debug Programs Systematically

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 087-find-and-understand-java-errors - Find and Understand Java Errors

**Core idea:** Debug by reproducing a problem, narrowing down its cause, and checking a specific hypothesis with evidence.

| [Previous: Find and Understand Java Errors](087-find-and-understand-java-errors.md) | [All chapters](../README.md) | [Next: Close Resources with try-with-resources](091-close-resources-with-try-with-resources.md) |
| --- | :---: | ---: |

## Make the problem repeatable

Write down the input, expected output, actual output, and the steps that produce the issue. A bug that cannot be reproduced is difficult to diagnose. Reduce the example to the smallest input that still shows the problem.

For example, if a total is wrong only when the list is empty, test empty, one-item, and multiple-item cases separately.

## Inspect values at the boundary

Check values before and after the line where the result changes. A temporary print statement can reveal what a variable contains:

```java
System.out.println("quantity=" + quantity + ", price=" + price);
```

A debugger can pause at a breakpoint, inspect variables, step over a line, step into a method, and continue execution. Remove temporary prints after they have served their purpose.

## Use a hypothesis, then verify

Make one change at a time. State a testable guess, such as "the loop stops one item early," then inspect the loop boundary and test an array with known values. Avoid changing unrelated code because it becomes unclear which change affected the result.

A reliable cycle is: reproduce, inspect, hypothesize, change, rerun the same case, and check nearby edge cases.

## Solved review questions

1. **Why should you reproduce a bug before changing code?**

   A repeatable case lets you confirm whether a fix actually changes the failure.

2. **What does stepping over a debugger line do?**

   It executes the current line without entering a called method.

3. **Why change one thing at a time?**

   It helps identify which change caused the observed result.

## Solved exercises

1. **A loop misses the last array item. What should you inspect first?**

   Inspect the loop condition and compare its final index with `array.length - 1`.

2. **What three facts should a minimal bug report include?**

   A reproducible input or steps, expected behavior, and actual behavior.

3. **A print statement shows a wrong value before a method call. Should you debug the method first?**

   No. The value is already wrong before the call, so trace where it was created.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class DebugAverage {
    static double average(int[] values) {
        if (values.length == 0) {
            throw new IllegalArgumentException("at least one value is required");
        }

        int total = 0;
        for (int value : values) {
            total += value;
        }
        return (double) total / values.length;
    }

    public static void main(String[] args) {
        int[] sample = {4, 6, 8};
        System.out.println("Expected average: 6.0");
        System.out.println("Actual average: " + average(sample));
    }
}
```

| [Previous: Find and Understand Java Errors](087-find-and-understand-java-errors.md) | [All chapters](../README.md) | [Next: Close Resources with try-with-resources](091-close-resources-with-try-with-resources.md) |
| --- | :---: | ---: |
## References

- [Java debugging tools](https://dev.java/learn/jvm/tools/)
