# 034 - Solve Number Problems with Math

**Course section:** Text and numeric tools  
**Prerequisites:** Chapter 033 - Build Text with StringBuilder  
**Core idea:** Apply Java text and numeric tools to short, understandable problems.

| [Previous: Build Text with StringBuilder](033-build-text-with-stringbuilder.md) | [All chapters](../README.md) | [Next: Represent Truth with Booleans](035-represent-truth-with-booleans.md) |
| --- | :---: | ---: |

## 1. Common Math methods

Java's `Math` class provides static methods such as `max`, `min`, `abs`, `sqrt`, and `pow`.

```java
int larger = Math.max(12, 18);
int smaller = Math.min(12, 18);
int distance = Math.abs(-9);
double root = Math.sqrt(81);
double area = Math.pow(3, 2);
```

## 2. Rounding

`Math.round` returns the nearest integer type for the input overload. `Math.floor` rounds down to an integer-valued double; `Math.ceil` rounds up.

```java
long rounded = Math.round(4.6); // 5
double down = Math.floor(4.9); // 4.0
double up = Math.ceil(4.1);    // 5.0
```

## 3. Random values

`Math.random()` returns a double greater than or equal to 0.0 and less than 1.0. Multiply and shift it to build a range.

```java
int dieRoll = (int) (Math.random() * 6) + 1; // 1 through 6
```

For repeatable tests or more control, use `java.util.Random` or `java.util.random` APIs in a later lesson.

### Solved review questions

1. What does `Math.abs(-7)` return? **Answer:** 7.
2. What range does `Math.random()` return? **Answer:** 0.0 inclusive to 1.0 exclusive.
3. Which method rounds upward? **Answer:** `Math.ceil`.

### Solved exercises

1. Find the greater of 15 and 21. **Solution:** `Math.max(15, 21)` returns 21.
2. Find the square root of 144. **Solution:** `Math.sqrt(144)` returns 12.0.
3. Generate an integer from 1 through 10. **Solution:** `(int) (Math.random() * 10) + 1`.

### Solved coding challenge

Calculate the area of a circle from a radius and display it rounded to two decimal places.

```java
class CircleArea {
    public static void main(String[] args) {
        double radius = 3.5;
        double area = Math.PI * Math.pow(radius, 2);
        double rounded = Math.round(area * 100.0) / 100.0;

        System.out.println("Area: " + rounded);
    }
}
```

| [Previous: Build Text with StringBuilder](033-build-text-with-stringbuilder.md) | [All chapters](../README.md) | [Next: Represent Truth with Booleans](035-represent-truth-with-booleans.md) |
| --- | :---: | ---: |
## References

- [Math API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html)
