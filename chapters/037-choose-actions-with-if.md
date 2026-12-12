# 037 - Choose Actions with if

**Course section:** Conditions and decisions  
**Prerequisites:** Chapter 036 - Model Decisions with Boolean Values  
**Core idea:** Use conditional logic to choose the correct action for a situation.

| [Previous: Model Decisions with Boolean Values](036-model-decisions-with-boolean-values.md) | [All chapters](../README.md) | [Next: Provide an Alternative with else](038-provide-an-alternative-with-else.md) |
| --- | :---: | ---: |

## 1. Run code when a condition is true

An `if` statement evaluates a boolean condition. Java runs the block only when the condition is true.

```java
int temperature = 29;
if (temperature > 25) {
    System.out.println("It is warm");
}
```

The braces create a block. Keep them even for a one-line body so the statement remains clear when it grows.

## 2. Use comparisons in conditions

A condition can compare variables, combine boolean values, or call a method that returns boolean.

```java
int score = 82;
if (score >= 60) {
    System.out.println("Passed");
}
```

## 3. Conditions must be boolean

Unlike some languages, Java does not treat an integer such as 1 as true. Write an explicit comparison.

```java
int items = 2;
if (items > 0) {
    System.out.println("Cart has items");
}
```

### Solved review questions

1. When does an if block run? **Answer:** When its condition is true.
2. What type must an if condition have? **Answer:** boolean.
3. Are braces useful around a one-statement block? **Answer:** Yes. They make the block clear and safe to extend.

### Solved exercises

1. Print a message if temperature is below zero. **Solution:** `if (temperature < 0) { System.out.println("Freezing"); }`
2. Print if stock is available. **Solution:** `if (stock > 0) { System.out.println("Available"); }`
3. Check whether a user is verified. **Solution:** `if (isVerified) { ... }`

### Solved coding challenge

Print a shipping message only when an order meets the free-shipping threshold.

```java
class ShippingRule {
    public static void main(String[] args) {
        double orderTotal = 62.50;
        if (orderTotal >= 50.00) {
            System.out.println("Shipping is free");
        }
    }
}
```

| [Previous: Model Decisions with Boolean Values](036-model-decisions-with-boolean-values.md) | [All chapters](../README.md) | [Next: Provide an Alternative with else](038-provide-an-alternative-with-else.md) |
| --- | :---: | ---: |
## References

- [if statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
