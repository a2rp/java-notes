# 055 - Use Arrays in Practical Programs

**Course section:** Java arrays  
**Prerequisites:** Chapter 054 - Process Array Elements with Loops  
**Core idea:** Organize related values and process them safely with indexes and loops.

| [Previous: Process Array Elements with Loops](054-process-array-elements-with-loops.md) | [All chapters](../README.md) | [Next: Organize Grid Data in Two-Dimensional Arrays](056-organize-grid-data-in-two-dimensional-arrays.md) |
| --- | :---: | ---: |

## 1. Store related records

An array is useful when a program needs a fixed-size group of same-type values, such as daily temperatures, prices, or quiz scores.

```java
double[] dailySales = {120.50, 98.25, 143.00, 110.75};
```

## 2. Find useful information

Use a loop to calculate totals, extrema, or counts.

```java
double total = 0;
for (double sale : dailySales) {
    total += sale;
}
System.out.println("Total sales: " + total);
```

When finding a minimum or maximum, initialize from the first element after checking that the array is not empty.

## 3. Use arrays with a matching index

Two arrays may use the same index to represent fields from one record, but this can be hard to maintain. A class is usually better when records have multiple properties.

```java
String[] products = {"Pen", "Book"};
int[] stock = {20, 8};
// products[0] corresponds to stock[0]
```

## 4. Remember fixed capacity

If the number of items must change, use a collection such as `ArrayList` in a later chapter. Arrays remain useful for fixed-size data and lower-level examples.

### Solved review questions

1. What kinds of values can one array hold? **Answer:** Values compatible with its declared element type.
2. Why check array length before reading the first item? **Answer:** An empty array has no valid index 0.
3. What should be used for a growable list? **Answer:** A collection such as `ArrayList`.

### Solved exercises

1. Find the total of four prices. **Solution:** Start total at 0 and add each price.
2. Find the smallest number in a non-empty array. **Solution:** Initialize minimum from the first value and compare all values.
3. Count readings greater than 100. **Solution:** Increase a counter for every reading above 100.

### Solved coding challenge

Summarize weekly expenses and count how many days exceeded the daily budget.

```java
class WeeklyExpenses {
    public static void main(String[] args) {
        double[] expenses = {18.50, 24.00, 12.75, 31.20, 19.10};
        double budget = 20.00;
        double total = 0;
        int overBudgetDays = 0;

        for (double expense : expenses) {
            total += expense;
            if (expense > budget) {
                overBudgetDays++;
            }
        }

        System.out.println("Total: $" + total);
        System.out.println("Over-budget days: " + overBudgetDays);
    }
}
```

| [Previous: Process Array Elements with Loops](054-process-array-elements-with-loops.md) | [All chapters](../README.md) | [Next: Organize Grid Data in Two-Dimensional Arrays](056-organize-grid-data-in-two-dimensional-arrays.md) |
| --- | :---: | ---: |
## References

- [Arrays](https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html)
