# 049 - Build Patterns with Nested for Loops

**Course section:** Loops and arrays  
**Prerequisites:** Chapter 048 - Repeat a Known Number of Times with for  
**Core idea:** Use repetition and loop control to solve common tasks clearly.

| [Previous: Repeat a Known Number of Times with for](048-repeat-a-known-number-of-times-with-for.md) | [All chapters](../README.md) | [Next: Visit Items with the Enhanced for Loop](050-visit-items-with-the-enhanced-for-loop.md) |
| --- | :---: | ---: |

## 1. A loop inside a loop

A nested loop runs the inner loop once for each iteration of the outer loop.

```java
for (int row = 1; row <= 3; row++) {
    for (int column = 1; column <= 4; column++) {
        System.out.print("* ");
    }
    System.out.println();
}
```

This prints three rows with four stars per row.

## 2. Track both counters

Give each loop its own counter and name it according to its role, such as row and column.

```java
for (int row = 1; row <= 2; row++) {
    for (int column = 1; column <= 3; column++) {
        System.out.println("row=" + row + ", column=" + column);
    }
}
```

For two rows and three columns, the body runs six times.

## 3. Cost grows with both loop counts

If the outer loop runs `r` times and the inner loop runs `c` times for every outer iteration, the inner body runs `r * c` times.

### Solved review questions

1. How often does the inner loop start? **Answer:** Once for each outer-loop iteration.
2. How many body runs occur for 3 by 4 loops? **Answer:** 12.
3. Why use separate variable names? **Answer:** To distinguish each loop's role and avoid confusion.

### Solved exercises

1. Print a 4-by-2 grid. **Solution:** Outer loop four rows; inner loop two columns.
2. Print every pair from values 1 through 3. **Solution:** Two loops each run from 1 to 3.
3. Print a triangle with row number stars. **Solution:** Outer row from 1 to 4; inner column from 1 through row.

### Solved coding challenge

Print a multiplication table from 1 through 5.

```java
class SmallMultiplicationTable {
    public static void main(String[] args) {
        for (int row = 1; row <= 5; row++) {
            for (int column = 1; column <= 5; column++) {
                System.out.print(row * column + "\t");
            }
            System.out.println();
        }
    }
}
```

| [Previous: Repeat a Known Number of Times with for](048-repeat-a-known-number-of-times-with-for.md) | [All chapters](../README.md) | [Next: Visit Items with the Enhanced for Loop](050-visit-items-with-the-enhanced-for-loop.md) |
| --- | :---: | ---: |
## References

- [Nested loops](https://dev.java/learn/language-basics/)
