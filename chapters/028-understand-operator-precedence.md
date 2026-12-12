# 028 - Understand Operator Precedence

**Course section:** Expressions and operators  
**Prerequisites:** Chapter 027 - Combine Conditions with Logical Operators  
**Core idea:** Use expressions to calculate values and make Java conditions clear.

| [Previous: Combine Conditions with Logical Operators](027-combine-conditions-with-logical-operators.md) | [All chapters](../README.md) | [Next: Build and Inspect Java Strings](029-build-and-inspect-java-strings.md) |
| --- | :---: | ---: |

## 1. Evaluation order matters

When an expression contains multiple operators, Java follows precedence rules. Multiplication and division happen before addition and subtraction.

```java
int result = 2 + 3 * 4; // 14
```

Parentheses make an intended order explicit.

```java
int grouped = (2 + 3) * 4; // 20
```

## 2. Common precedence groups

From higher to lower for the operators in this chapter: parentheses; unary operators such as `!` and `-`; multiplication, division, remainder; addition and subtraction; comparisons; equality; `&&`; then `||`. Assignment is near the bottom.

When uncertain, add parentheses rather than relying on memory.

## 3. Read comparisons with logical operators

Comparison operators are evaluated before logical AND and OR. Parentheses still help show business rules.

```java
int age = 19;
boolean hasTicket = true;
boolean canEnter = age >= 18 && hasTicket;
```

Avoid trying to compare boolean expressions using chained mathematical notation. Write separate comparisons and join them with logical operators.

### Solved review questions

1. What is `2 + 3 * 4`? **Answer:** 14.
2. How can you make addition happen first? **Answer:** Put the addition in parentheses.
3. Which has higher precedence, `&&` or `||`? **Answer:** `&&`.

### Solved exercises

1. Force `5 + 2` before multiplying by 3. **Solution:** `(5 + 2) * 3`, which is 21.
2. Evaluate `18 / 3 + 2`. **Solution:** 8.
3. Make a condition readable when it permits members or ticket holders who are adults. **Solution:** `age >= 18 && (isMember || hasTicket)`.

### Solved coding challenge

Calculate a discounted total, with the discount applied before adding a fixed delivery fee.

```java
class CheckoutMath {
    public static void main(String[] args) {
        double subtotal = 80.0;
        double discountRate = 0.10;
        double deliveryFee = 5.0;
        double total = subtotal * (1 - discountRate) + deliveryFee;

        System.out.println("Total: " + total);
    }
}
```

| [Previous: Combine Conditions with Logical Operators](027-combine-conditions-with-logical-operators.md) | [All chapters](../README.md) | [Next: Build and Inspect Java Strings](029-build-and-inspect-java-strings.md) |
| --- | :---: | ---: |
## References

- [Java operator precedence](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
