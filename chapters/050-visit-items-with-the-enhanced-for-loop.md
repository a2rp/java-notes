# 050 - Visit Items with the Enhanced for Loop

**Course section:** Loops and arrays  
**Prerequisites:** Chapter 049 - Build Patterns with Nested for Loops  
**Core idea:** Use repetition and loop control to solve common tasks clearly.

| [Previous: Build Patterns with Nested for Loops](049-build-patterns-with-nested-for-loops.md) | [All chapters](../README.md) | [Next: Repeat Real-Life Tasks with for](051-repeat-real-life-tasks-with-for.md) |
| --- | :---: | ---: |

## 1. Visit each array item

The enhanced for loop, also called for-each, visits each array element in order without an index variable.

```java
String[] colors = {"blue", "green", "gold"};
for (String color : colors) {
    System.out.println(color);
}
```

## 2. Choose it for simple reading

Use this loop when you need each value but do not need its position.

```java
int[] scores = {72, 88, 91};
int total = 0;
for (int score : scores) {
    total += score;
}
System.out.println(total);
```

## 3. Use an indexed loop when needed

An enhanced for loop does not directly provide an index. Use a regular for loop when you need to update an array slot or compare an item with its neighbor.

Assigning a new value to the loop variable does not replace the array element.

### Solved review questions

1. Does the enhanced for loop expose an index automatically? **Answer:** No.
2. What is its main benefit? **Answer:** Clear iteration when each item is needed in order.
3. Does assigning to the loop variable replace the array element? **Answer:** No.

### Solved exercises

1. Print each name in a String array. **Solution:** `for (String name : names) { System.out.println(name); }`
2. Add all numbers from an int array. **Solution:** Start total at zero and add each number.
3. When is an indexed loop required? **Answer:** When the index or array-position updates are needed.

### Solved coding challenge

Find the sum and average of an array of daily step counts.

```java
class StepAverage {
    public static void main(String[] args) {
        int[] steps = {6200, 8100, 7500, 9300};
        int total = 0;
        for (int daySteps : steps) {
            total += daySteps;
        }
        double average = (double) total / steps.length;
        System.out.println("Total: " + total);
        System.out.println("Average: " + average);
    }
}
```

| [Previous: Build Patterns with Nested for Loops](049-build-patterns-with-nested-for-loops.md) | [All chapters](../README.md) | [Next: Repeat Real-Life Tasks with for](051-repeat-real-life-tasks-with-for.md) |
| --- | :---: | ---: |
## References

- [Enhanced for statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
