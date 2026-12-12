# 060 - Return Results from Methods

**Course section:** Methods and scope  
**Prerequisites:** Chapter 059 - Pass Information with Method Parameters  
**Core idea:** Write reusable methods, understand where names are visible, and recognize when a problem can be broken into smaller calls.

| [Previous: Pass Information with Method Parameters](059-pass-information-with-method-parameters.md) | [All chapters](../README.md) | [Next: Overload Methods for Different Inputs](061-overload-methods-for-different-inputs.md) |
| --- | :---: | ---: |

## 1. Choose a return type

The return type appears before the method name. A method that sends back an integer declares `int`; a method that sends back text declares `String`.

```java
static int doubleValue(int number) {
    return number * 2;
}
```

## 2. Use a returned value

A caller can store the result, print it, or use it in another expression.

```java
int result = doubleValue(6);
System.out.println(result); // 12
```

## 3. Methods that return no value

Use `void` when a method performs an action but does not return a result.

```java
static void printLine(String text) {
    System.out.println(text);
}
```

A void method can use `return;` to exit early, but it cannot return a value.

## 4. Return type and control flow

A non-void method must return a compatible value on every path that can finish normally.

```java
static String accessLabel(boolean allowed) {
    if (allowed) {
        return "Allowed";
    }
    return "Denied";
}
```

### Solved review questions

1. What does `void` mean? **Answer:** The method does not return a value.
2. Where does a returned value go? **Answer:** Back to the caller.
3. Must all paths in a non-void method return a value? **Answer:** Yes.

### Solved exercises

1. Write a method that returns three times an int. **Solution:** `static int triple(int n) { return n * 3; }`
2. Write a void method that prints a title. **Solution:** Declare `static void printTitle()` and print inside it.
3. What return type fits a method that returns a true-or-false answer? **Answer:** `boolean`.

### Solved coding challenge

Write a method that calculates the final price after a percentage discount and use its result.

```java
class DiscountCalculator {
    static double finalPrice(double price, double discountPercent) {
        return price * (1 - discountPercent / 100.0);
    }

    public static void main(String[] args) {
        double total = finalPrice(80.0, 15.0);
        System.out.println("Final price: $" + total);
    }
}
```

| [Previous: Pass Information with Method Parameters](059-pass-information-with-method-parameters.md) | [All chapters](../README.md) | [Next: Overload Methods for Different Inputs](061-overload-methods-for-different-inputs.md) |
| --- | :---: | ---: |
## References

- [Method return types](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
