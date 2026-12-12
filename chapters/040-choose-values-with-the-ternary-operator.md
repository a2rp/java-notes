# 040 - Choose Values with the Ternary Operator

**Course section:** Conditions and decisions  
**Prerequisites:** Chapter 039 - Handle Multiple Cases with else if  
**Core idea:** Use conditional logic to choose the correct action for a situation.

| [Previous: Handle Multiple Cases with else if](039-handle-multiple-cases-with-else-if.md) | [All chapters](../README.md) | [Next: Organize Nested if Conditions](041-organize-nested-if-conditions.md) |
| --- | :---: | ---: |

## 1. A compact two-choice expression

The conditional or ternary operator uses three parts: condition, result when true, and result when false.

```java
int age = 20;
String group = age >= 18 ? "Adult" : "Youth";
System.out.println(group);
```

It is an expression, so it produces a value that can be assigned or passed to a method.

## 2. Read the shape

The general form is `condition ? valueIfTrue : valueIfFalse`. Both results should fit the expected type.

```java
int temperature = 17;
String clothing = temperature < 18 ? "Sweater" : "T-shirt";
```

## 3. Keep it simple

Use ternary for a small value choice. For multiple branches or actions, an if-else chain is easier to follow. Avoid nesting ternary expressions.

### Solved review questions

1. How many operands does the ternary operator use? **Answer:** Three.
2. What does it produce? **Answer:** One of the two result values.
3. When should you prefer if-else? **Answer:** For multiple branches or complex actions.

### Solved exercises

1. Set `status` to "Pass" when score is 60 or higher. **Solution:** `String status = score >= 60 ? "Pass" : "Retry";`
2. Choose the larger of `a` and `b`. **Solution:** `int larger = a > b ? a : b;`
3. Label a number even or odd. **Solution:** `String label = number % 2 == 0 ? "Even" : "Odd";`

### Solved coding challenge

Choose a delivery message based on whether the cart reaches the free-delivery threshold.

```java
class DeliveryMessage {
    public static void main(String[] args) {
        double total = 42.00;
        String message = total >= 50.00 ? "Free delivery" : "Delivery fee applies";
        System.out.println(message);
    }
}
```

| [Previous: Handle Multiple Cases with else if](039-handle-multiple-cases-with-else-if.md) | [All chapters](../README.md) | [Next: Organize Nested if Conditions](041-organize-nested-if-conditions.md) |
| --- | :---: | ---: |
## References

- [Conditional operator](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
