# 024 - Calculate with Arithmetic Operators

**Course section:** Expressions and operators  
**Prerequisites:** Chapter 023 - Use Java Operators in Expressions  
**Core idea:** Use expressions to calculate values and make Java conditions clear.

| [Previous: Use Java Operators in Expressions](023-use-java-operators-in-expressions.md) | [All chapters](../README.md) | [Next: Update Values with Assignment Operators](025-update-values-with-assignment-operators.md) |
| --- | :---: | ---: |

## 1. Basic arithmetic

Java's arithmetic operators are addition `+`, subtraction `-`, multiplication `*`, division `/`, and remainder `%`.

```java
int sum = 14 + 6;
int difference = 14 - 6;
int product = 14 * 6;
int quotient = 14 / 6;
int remainder = 14 % 6;
```

With integer operands, quotient is 2 and remainder is 2. A decimal operand changes division to floating-point division.

## 2. Increment and decrement

`++` increases a numeric variable by one; `--` decreases it by one.

```java
int steps = 3;
steps++;
steps--;
System.out.println(steps); // 3
```

Prefix and postfix forms differ when used inside a larger expression. For beginners, put an increment on its own line when clarity matters.

## 3. Remainder for repeating patterns

The remainder operator is useful for checking divisibility and alternating behavior.

```java
int number = 18;
boolean isEven = number % 2 == 0;
System.out.println(isEven);
```

### Solved review questions

1. What does `17 % 5` return? **Answer:** 2.
2. What does `9 / 2` return when both operands are int? **Answer:** 4.
3. Which operator decreases a value by one? **Answer:** `--`.

### Solved exercises

1. Calculate the remainder when 23 is divided by 4. **Solution:** `int remainder = 23 % 4;` gives 3.
2. Determine if 32 is odd. **Solution:** `boolean isOdd = 32 % 2 != 0;` gives false.
3. Find the total cost of 5 items at 7 each. **Solution:** `int total = 5 * 7;`

### Solved coding challenge

Split a total number of minutes into hours and leftover minutes.

```java
class TimeBreakdown {
    public static void main(String[] args) {
        int totalMinutes = 137;
        int hours = totalMinutes / 60;
        int minutes = totalMinutes % 60;

        System.out.println(hours + " hours and " + minutes + " minutes");
    }
}
```

| [Previous: Use Java Operators in Expressions](023-use-java-operators-in-expressions.md) | [All chapters](../README.md) | [Next: Update Values with Assignment Operators](025-update-values-with-assignment-operators.md) |
| --- | :---: | ---: |
## References

- [Java Language Specification: operators](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
