# 047 - Repeat Real-Life Tasks with while

**Course section:** Loops and arrays  
**Prerequisites:** Chapter 046 - Run a Loop at Least Once with do-while  
**Core idea:** Repeat instructions safely while tracking progress toward a stopping point.

| [Previous: Run a Loop at Least Once with do-while](046-run-a-loop-at-least-once-with-do-while.md) | [All chapters](../README.md) | [Next: Repeat a Known Number of Times with for](048-repeat-a-known-number-of-times-with-for.md) |
| --- | :---: | ---: |

## 1. Model a changing process

A while loop can model repeated work that ends when a changing value reaches a limit.

```java
int waterMl = 0;
while (waterMl < 500) {
    waterMl += 100;
    System.out.println("Water: " + waterMl + " ml");
}
```

## 2. Stop when the task is complete

The loop condition should represent the unfinished state. Update the state on every pass.

```java
int pagesLeft = 3;
while (pagesLeft > 0) {
    System.out.println("Read a page");
    pagesLeft--;
}
```

## 3. Keep a separate count when needed

Track both the changing value and the number of iterations when the task needs both results.

### Solved review questions

1. What should the loop condition describe? **Answer:** Whether more work remains.
2. Where should progress be updated? **Answer:** Inside the loop so each iteration moves toward completion.
3. What causes an infinite loop? **Answer:** A condition that stays true because the relevant state does not change.

### Solved exercises

1. Fill a 400 ml bottle by adding 100 ml per iteration. **Solution:** Start at zero and add 100 while volume is below 400.
2. Count down a 5-minute timer in whole minutes. **Solution:** Start at 5 and subtract 1 while positive.
3. Repeat until a score reaches 100 by adding 15 each time. **Solution:** Loop while score is below 100 and add 15.

### Solved coding challenge

Simulate saving 20 units each week until a savings target of 100 is reached and count the weeks.

```java
class SavingsPlan {
    public static void main(String[] args) {
        int savings = 0;
        int weeks = 0;
        while (savings < 100) {
            savings += 20;
            weeks++;
        }
        System.out.println("Weeks: " + weeks);
        System.out.println("Savings: " + savings);
    }
}
```

| [Previous: Run a Loop at Least Once with do-while](046-run-a-loop-at-least-once-with-do-while.md) | [All chapters](../README.md) | [Next: Repeat a Known Number of Times with for](048-repeat-a-known-number-of-times-with-for.md) |
| --- | :---: | ---: |
## References

- [Loops](https://dev.java/learn/language-basics/)
