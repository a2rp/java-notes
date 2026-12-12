# 054 - Process Array Elements with Loops

**Course section:** Java arrays  
**Prerequisites:** Chapter 053 - Store Groups of Values in Arrays  
**Core idea:** Organize related values and process them safely with indexes and loops.

| [Previous: Store Groups of Values in Arrays](053-store-groups-of-values-in-arrays.md) | [All chapters](../README.md) | [Next: Use Arrays in Practical Programs](055-use-arrays-in-practical-programs.md) |
| --- | :---: | ---: |

## 1. Use an indexed for loop

Use an index when the position matters or when you need to update array elements.

```java
int[] scores = {70, 82, 95};
for (int index = 0; index < scores.length; index++) {
    System.out.println(index + ": " + scores[index]);
}
```

The condition uses `index < scores.length`; using `<=` would try one position past the end.

## 2. Use enhanced for to read each value

When the position is not needed, an enhanced for loop is concise.

```java
int total = 0;
for (int score : scores) {
    total += score;
}
```

## 3. Calculate summary values

A loop can calculate a total, maximum, minimum, or count that meets a condition.

```java
int[] scores = {70, 82, 95};
int highest = scores[0];
for (int score : scores) {
    if (score > highest) {
        highest = score;
    }
}
```

This assumes the array has at least one element. Handle empty arrays before accessing the first item.

## 4. Change values by index

Assigning a new value to the enhanced loop variable does not update the array. Use an indexed loop for changes.

### Solved review questions

1. How does an indexed loop stop at the last array item? **Answer:** Continue while the index is less than `array.length`.
2. Which loop is simpler when the index is not needed? **Answer:** Enhanced for.
3. Can a max calculation initialize from `values[0]` on an empty array? **Answer:** No, check for emptiness first.

### Solved exercises

1. Print every value in an integer array. **Solution:** Iterate from index 0 while index is less than `values.length`.
2. Count values above 50. **Solution:** Increment a counter inside an if within the enhanced for loop.
3. Double each array value in place. **Solution:** Use an indexed loop and assign `values[i] *= 2;`.

### Solved coding challenge

Calculate the total, average, and number of passing scores, safely handling an empty array.

```java
class ScoreSummary {
    public static void main(String[] args) {
        int[] scores = {64, 82, 48, 91};
        int total = 0;
        int passingCount = 0;

        for (int score : scores) {
            total += score;
            if (score >= 60) {
                passingCount++;
            }
        }

        if (scores.length == 0) {
            System.out.println("No scores available");
        } else {
            double average = (double) total / scores.length;
            System.out.println("Total: " + total);
            System.out.println("Average: " + average);
            System.out.println("Passing: " + passingCount);
        }
    }
}
```

| [Previous: Store Groups of Values in Arrays](053-store-groups-of-values-in-arrays.md) | [All chapters](../README.md) | [Next: Use Arrays in Practical Programs](055-use-arrays-in-practical-programs.md) |
| --- | :---: | ---: |
## References

- [Arrays and loops](https://dev.java/learn/language-basics/)
