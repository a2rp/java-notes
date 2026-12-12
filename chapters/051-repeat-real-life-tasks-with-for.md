# 051 - Repeat Real-Life Tasks with for

**Course section:** Loops and arrays  
**Prerequisites:** Chapter 050 - Visit Items with the Enhanced for Loop  
**Core idea:** Use repetition and loop control to solve common tasks clearly.

| [Previous: Visit Items with the Enhanced for Loop](050-visit-items-with-the-enhanced-for-loop.md) | [All chapters](../README.md) | [Next: Control Loop Exits with break](052-control-loop-exits-with-break.md) |
| --- | :---: | ---: |

## 1. Repeat a known task count

A for loop fits tasks with a known number of repetitions, such as processing a fixed number of boxes.

```java
for (int box = 1; box <= 4; box++) {
    System.out.println("Checked box " + box);
}
```

## 2. Use the counter as useful data

The loop counter can represent a position, attempt number, day, or quantity.

```java
for (int day = 1; day <= 7; day++) {
    System.out.println("Day " + day + " review");
}
```

## 3. Choose a clear loop boundary

Use `<=` when including the endpoint and `<` when counting a fixed number of zero-based positions. Write down the first and last values if a boundary is confusing.

### Solved review questions

1. What is a for loop well suited to? **Answer:** A known repetition count or counting range.
2. How many runs occur for `i = 0; i < 5; i++`? **Answer:** Five.
3. Which condition includes the endpoint? **Answer:** A condition such as `i <= endpoint`.

### Solved exercises

1. Process 8 packages. **Solution:** Count from 1 through 8.
2. Print every third number from 3 through 18. **Solution:** Start at 3 and update by 3 while `i <= 18`.
3. Add the numbers from 10 down to 1. **Solution:** Start at 10 and decrement while `i >= 1`.

### Solved coding challenge

Calculate the total cost for five days of parking when the fee increases by 2 each day, beginning at 4.

```java
class ParkingCost {
    public static void main(String[] args) {
        int total = 0;
        for (int day = 1; day <= 5; day++) {
            int dailyFee = 4 + (day - 1) * 2;
            total += dailyFee;
        }
        System.out.println("Five-day cost: " + total);
    }
}
```

| [Previous: Visit Items with the Enhanced for Loop](050-visit-items-with-the-enhanced-for-loop.md) | [All chapters](../README.md) | [Next: Control Loop Exits with break](052-control-loop-exits-with-break.md) |
| --- | :---: | ---: |
## References

- [for statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
