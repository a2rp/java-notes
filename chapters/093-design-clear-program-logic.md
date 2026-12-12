# 093 - Design Clear Program Logic

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 092-solve-programming-problems-step-by-step - Solve Programming Problems Step by Step

**Core idea:** Represent decisions and repetition with clear conditions, small methods, and predictable control flow.

| [Previous: Solve Programming Problems Step by Step](092-solve-programming-problems-step-by-step.md) | [All chapters](../README.md) | [Next: Work with Files Safely](096-work-with-files-safely.md) |
| --- | :---: | ---: |

## Make conditions readable

A boolean expression should state a rule clearly. Prefer `if (score >= passingScore)` to an unexplained numeric expression. Store a complex condition in a well-named boolean when that improves readability.

Use parentheses to make grouped conditions obvious, even where operator precedence is known.

## Use guard clauses for invalid cases

Handle invalid or exceptional inputs near the start of a method. A guard clause can return early or throw an exception, leaving the normal path easier to read.

```java
static double pricePerPerson(double total, int people) {
    if (people <= 0) {
        throw new IllegalArgumentException("people must be positive");
    }
    return total / people;
}
```

## Keep repetition controlled

Use a loop when the same operation applies to several values. Define its start, stop condition, and progress update so the loop always moves toward termination. For a search, decide what happens when no value matches.

When logic grows, extract a method with a name that says what it computes.

## Solved review questions

1. **What does a guard clause do?**

   It handles an invalid or special case early so the main path stays clear.

2. **What three parts should you inspect in a loop?**

   Initialization, continuation condition, and progress update.

3. **Why name a complex boolean variable?**

   A meaningful name can make the rule easier to understand at the point where it is used.

## Solved exercises

1. **Rewrite `if (!(age < 18))` in a clearer way.**

   Use `if (age >= 18)`.

2. **What is wrong with a loop whose counter never changes?**

   If the condition remains true, the loop may never end.

3. **Give a descriptive method name for checking whether a number is even.**

   `isEven` is a clear boolean method name.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class ProgramLogic {
    static boolean isEligible(int age, boolean hasPermission) {
        if (age < 0) {
            return false;
        }
        return age >= 18 || hasPermission;
    }

    public static void main(String[] args) {
        System.out.println(isEligible(20, false));
        System.out.println(isEligible(16, true));
        System.out.println(isEligible(16, false));
    }
}
```

| [Previous: Solve Programming Problems Step by Step](092-solve-programming-problems-step-by-step.md) | [All chapters](../README.md) | [Next: Work with Files Safely](096-work-with-files-safely.md) |
| --- | :---: | ---: |
## References

- [Java language basics and control flow](https://dev.java/learn/language-basics/)
