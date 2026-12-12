# 023 - Use Java Operators in Expressions

**Course section:** Expressions and operators  
**Prerequisites:** Chapter 022 - Convert Values with Type Casting  
**Core idea:** Use expressions to calculate values and make Java conditions clear.

| [Previous: Convert Values with Type Casting](022-convert-values-with-type-casting.md) | [All chapters](../README.md) | [Next: Calculate with Arithmetic Operators](024-calculate-with-arithmetic-operators.md) |
| --- | :---: | ---: |

## 1. What an operator does

An operator acts on one or more values. An expression combines values, variables, and operators to produce a result.

```java
int total = 4 + 6;
boolean enoughSeats = total >= 8;
System.out.println(enoughSeats);
```

## 2. Main operator families

Java includes arithmetic operators such as `+` and `*`, assignment operators such as `=` and `+=`, comparison operators such as `<` and `==`, and logical operators such as `&&` and `!`.

```java
int score = 10;        // assignment
score += 5;            // update
boolean passed = score >= 12; // comparison
boolean award = passed && score < 20; // logical
```

The same symbol can behave differently according to its operands. For example, `+` adds numbers or joins text when a string participates.

```java
System.out.println(3 + 4);       // 7
System.out.println("Level " + 3); // Level 3
```

## 3. Expressions produce values

You can store an expression's result, print it, or use it as a condition. Give the expression enough context to make its type and intention clear.

```java
int width = 8;
int height = 5;
int area = width * height;
System.out.println("Area: " + area);
```

### Solved review questions

1. What does an operator do? **Answer:** It performs an operation on one or more operands.
2. What does `>=` produce? **Answer:** A boolean comparison result.
3. What can `+` do with a string operand? **Answer:** It can concatenate text.

### Solved exercises

1. Multiply 7 by 6. **Solution:** `int product = 7 * 6;`
2. Check whether 15 is greater than 10. **Solution:** `boolean result = 15 > 10;`
3. Join a label and number. **Solution:** `String label = "Page " + 4;`

### Solved coding challenge

Compute the perimeter of a rectangle and print whether it is at least 20 units.

```java
class RectangleCheck {
    public static void main(String[] args) {
        int width = 6;
        int height = 4;
        int perimeter = 2 * (width + height);
        boolean meetsTarget = perimeter >= 20;

        System.out.println("Perimeter: " + perimeter);
        System.out.println("Meets target: " + meetsTarget);
    }
}
```

| [Previous: Convert Values with Type Casting](022-convert-values-with-type-casting.md) | [All chapters](../README.md) | [Next: Calculate with Arithmetic Operators](024-calculate-with-arithmetic-operators.md) |
| --- | :---: | ---: |
## References

- [Java operators](https://dev.java/learn/language-basics/)
