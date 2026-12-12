# 092 - Solve Programming Problems Step by Step

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 091-close-resources-with-try-with-resources - Close Resources with try-with-resources

**Core idea:** Turn a problem statement into clear inputs, outputs, rules, examples, and a small algorithm before writing Java code.

| [Previous: Close Resources with try-with-resources](091-close-resources-with-try-with-resources.md) | [All chapters](../README.md) | [Next: Plan Small Java Projects](095-plan-small-java-projects.md) |
| --- | :---: | ---: |

## Clarify inputs and outputs

Rewrite the task in your own words. Identify what information is given, what result is required, and any constraints. For a bill calculator, inputs might be item price and quantity; output is the total.

Use a tiny example and calculate its expected result by hand. This gives you a check for the finished program.

## Break the task into steps

Split a larger problem into operations with clear purposes. A grade summary might validate scores, add them, calculate an average, and choose a message. Write these steps in plain language or pseudocode before translating them into Java.

Keep each method focused. A method named `calculateAverage` should return a number rather than also print unrelated prompts.

## Plan edge cases before coding

Consider empty input, minimum and maximum values, invalid values, and repeated values where they apply. Choose an explicit behavior for each case, such as rejecting an empty score list instead of dividing by zero.

After implementation, compare actual output with the hand-worked example, then test one normal and one boundary case.

## Solved review questions

1. **What should you identify before coding?**

   Inputs, expected output, constraints, and examples.

2. **Why write pseudocode?**

   It lets you check the logic without getting distracted by Java syntax.

3. **Name two useful edge cases for an average calculator.**

   An empty collection and a collection containing one score.

## Solved exercises

1. **Design the steps for converting minutes to hours and remaining minutes.**

   Validate minutes are nonnegative; hours = minutes / 60; remaining minutes = minutes % 60; display both.

2. **A task says to find the largest of three numbers. What example helps check it?**

   Use values where each position is largest in separate tests, such as (9, 2, 1), (1, 9, 2), and (1, 2, 9).

3. **Why define behavior for invalid input?**

   It prevents ambiguous results and helps the program respond consistently.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class ProblemPlan {
    static int[] splitMinutes(int totalMinutes) {
        if (totalMinutes < 0) {
            throw new IllegalArgumentException("minutes cannot be negative");
        }
        return new int[] {totalMinutes / 60, totalMinutes % 60};
    }

    public static void main(String[] args) {
        int[] time = splitMinutes(135);
        System.out.println(time[0] + " hours and " + time[1] + " minutes");
    }
}
```

| [Previous: Close Resources with try-with-resources](091-close-resources-with-try-with-resources.md) | [All chapters](../README.md) | [Next: Plan Small Java Projects](095-plan-small-java-projects.md) |
| --- | :---: | ---: |
## References

- [Java learning path](https://dev.java/learn/)
