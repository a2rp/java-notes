# 048 - Repeat a Known Number of Times with for

**Course section:** Loops and arrays  
**Prerequisites:** Chapter 047 - Repeat Real-Life Tasks with while  
**Core idea:** Repeat instructions safely while tracking progress toward a stopping point.

| [Previous: Repeat Real-Life Tasks with while](047-repeat-real-life-tasks-with-while.md) | [All chapters](../README.md) | [Next: Build Patterns with Nested for Loops](049-build-patterns-with-nested-for-loops.md) |
| --- | :---: | ---: |

## 1. The for loop parts

A classic `for` loop groups initialization, condition, and update in one line.

```java
for (int count = 1; count <= 5; count++) {
    System.out.println(count);
}
```

The initializer runs once. The condition is checked before each pass. The update runs after each pass.

## 2. Count in different directions

Change the initializer, condition, and update to count down or skip by a fixed amount.

```java
for (int number = 10; number >= 0; number -= 2) {
    System.out.println(number);
}
```

## 3. Choose for when the count is clear

A for loop is a good fit when the number of repetitions or the counting pattern is known. Use a while loop when the stopping condition is more important than a fixed count.

### Solved review questions

1. How often does the initializer run? **Answer:** Once before the loop.
2. When does the update run? **Answer:** After each completed body.
3. What causes the loop to stop? **Answer:** Its condition becomes false.

### Solved exercises

1. Print 1 through 10. **Solution:** `for (int i = 1; i <= 10; i++)`.
2. Print even numbers 2 through 12. **Solution:** Start at 2, continue through 12, update by 2.
3. Count from 5 down to 1. **Solution:** Initialize 5, test `i >= 1`, decrement.

### Solved coding challenge

Calculate the sum of the integers from 1 to 100.

```java
class SumToHundred {
    public static void main(String[] args) {
        int total = 0;
        for (int number = 1; number <= 100; number++) {
            total += number;
        }
        System.out.println("Sum: " + total);
    }
}
```

| [Previous: Repeat Real-Life Tasks with while](047-repeat-real-life-tasks-with-while.md) | [All chapters](../README.md) | [Next: Build Patterns with Nested for Loops](049-build-patterns-with-nested-for-loops.md) |
| --- | :---: | ---: |
## References

- [for statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
