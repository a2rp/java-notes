# 016 - Store Whole and Decimal Numbers

**Course section:** Java data types and operators  
**Prerequisites:** Chapter 015 - Choose the Right Java Data Type  
**Core idea:** Store Whole and Decimal Numbers builds on the previous lesson with practical Java examples.

| [Previous: Choose the Right Java Data Type](015-choose-java-data-types.md) | [All chapters](../README.md) | [Next: Represent True and False with Booleans](017-represent-true-and-false-with-booleans.md) |
| --- | :---: | ---: |

## 1. Whole-number types

Java provides `byte`, `short`, `int`, and `long` for whole numbers. Their ranges differ. Use `int` for ordinary counts and `long` when a value can exceed the int range.

| Type | Bits | Approximate range |
| --- | ---: | ---: |
| `byte` | 8 | -128 to 127 |
| `short` | 16 | -32,768 to 32,767 |
| `int` | 32 | about -2.1 billion to 2.1 billion |
| `long` | 64 | about -9.2 quintillion to 9.2 quintillion |

```java
byte roomNumber = 12;
short year = 2026;
int population = 250_000;
long views = 4_500_000_000L;
```

Underscores can make large literals easier to scan. The `L` suffix marks a long literal.

## 2. Decimal types

`float` and `double` store approximate binary floating-point values. `double` is a common default for measurements and calculations.

```java
float scale = 0.75f;
double heightMeters = 1.82;
double average = (7.0 + 8.0 + 9.0) / 3;
System.out.println(average);
```

A decimal literal such as `1.5` is a `double`. Add `f` to make a float literal. Floating point is approximate, so use `BigDecimal` later for exact decimal money calculations.

## 3. Division and range

When both operands are integers, division discards the fractional part. Make one operand a decimal when you need a decimal answer.

```java
int wholeResult = 7 / 2;          // 3
double decimalResult = 7.0 / 2;  // 3.5
```

Integer types have fixed ranges. Use a wider type when a calculation may exceed its current range.

### Solved review questions

1. What type is used for an ordinary integer literal such as `25`? **Answer:** `int`.
2. Why does `7 / 2` produce `3`? **Answer:** Both operands are integers, so Java performs integer division.
3. Which suffix marks a float literal? **Answer:** `f` or `F`.

### Solved exercises

1. Store 12 billion views. **Solution:** `long views = 12_000_000_000L;`
2. Divide 5 by 2 and keep the fraction. **Solution:** `double result = 5.0 / 2;`
3. Store a height of 1.68 meters. **Solution:** `double height = 1.68;`

### Solved coding challenge

Calculate the average of three quiz scores without integer truncation.

```java
class QuizAverage {
    public static void main(String[] args) {
        int first = 8;
        int second = 9;
        int third = 10;

        double average = (first + second + third) / 3.0;
        System.out.println("Average: " + average);
    }
}
```

| [Previous: Choose the Right Java Data Type](015-choose-java-data-types.md) | [All chapters](../README.md) | [Next: Represent True and False with Booleans](017-represent-true-and-false-with-booleans.md) |
| --- | :---: | ---: |
## References

- [Primitive types](https://dev.java/learn/language/constructs/basics/primitive-types/)
