# 025 - Update Values with Assignment Operators

**Course section:** Expressions and operators  
**Prerequisites:** Chapter 024 - Calculate with Arithmetic Operators  
**Core idea:** Use expressions to calculate values and make Java conditions clear.

| [Previous: Calculate with Arithmetic Operators](024-calculate-with-arithmetic-operators.md) | [All chapters](../README.md) | [Next: Compare Values Correctly](026-compare-values-correctly.md) |
| --- | :---: | ---: |

## 1. Assignment stores a value

The assignment operator `=` evaluates the expression on its right and stores the result in the variable on its left.

```java
int balance = 20;
balance = balance + 5;
System.out.println(balance); // 25
```

Assignment is different from mathematical equality: it updates a variable.

## 2. Compound assignments

Compound forms combine an operation with assignment. Common examples include `+=`, `-=`, `*=`, `/=`, and `%=`.

```java
int points = 10;
points += 4; // points = points + 4
points -= 2; // points = points - 2
points *= 3; // points = points * 3
System.out.println(points); // 36
```

Compound assignment can include an implicit narrowing conversion in some cases, so do not assume it is identical in typing rules to writing the longer expression.

## 3. Increment and decrement assignments

`++` and `--` are compact updates by one.

```java
int visitors = 0;
visitors++;
visitors++;
visitors--;
```

Use compound assignment when the shorter form stays readable.

### Solved review questions

1. Which operator assigns a value? **Answer:** `=`.
2. What does `score += 3` mean? **Answer:** Add 3 to the current score and store the result.
3. Which operator reduces a value by one? **Answer:** `--`.

### Solved exercises

1. Add 8 to `total`. **Solution:** `total += 8;`
2. Halve an even integer variable using assignment. **Solution:** `value /= 2;`
3. Increase the counter by one. **Solution:** `counter++;`

### Solved coding challenge

Apply a deposit and withdrawal to an account balance and show the final value.

```java
class BalanceUpdate {
    public static void main(String[] args) {
        int balance = 100;
        balance += 45;
        balance -= 20;

        System.out.println("Balance: " + balance);
    }
}
```

| [Previous: Calculate with Arithmetic Operators](024-calculate-with-arithmetic-operators.md) | [All chapters](../README.md) | [Next: Compare Values Correctly](026-compare-values-correctly.md) |
| --- | :---: | ---: |
## References

- [Assignment operators](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
