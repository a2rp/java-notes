# 058 - Solve Tasks by Planning Methods

**Course section:** Methods and scope  
**Prerequisites:** Chapter 057 - Organize Programs with Methods  
**Core idea:** Organize reusable Java tasks and pass information into them clearly.

| [Previous: Organize Programs with Methods](057-organize-programs-with-methods.md) | [All chapters](../README.md) | [Next: Pass Information with Method Parameters](059-pass-information-with-method-parameters.md) |
| --- | :---: | ---: |

## 1. Break a task into actions

Before coding a larger task, name the smaller actions it needs. A receipt program may need to calculate a subtotal, calculate tax, and print a summary.

## 2. Give each method one clear responsibility

A method should have a name that describes its task. Separate calculation from display when that makes the program easier to understand.

```java
static double calculateTotal(double price, int quantity) {
    return price * quantity;
}

static void printTotal(double total) {
    System.out.println("Total: $" + total);
}
```

## 3. Trace a method call

When Java reaches a call, it evaluates arguments, enters the method, runs its body, then returns to the point after the call. This helps locate bugs in small programs.

## 4. Work a method challenge step by step

Task: create a method that converts minutes to whole hours and leftover minutes. Identify inputs, calculation, and result. The method can return a formatted String.

```java
static String formatDuration(int totalMinutes) {
    int hours = totalMinutes / 60;
    int minutes = totalMinutes % 60;
    return hours + "h " + minutes + "m";
}
```

Calling `formatDuration(135)` produces `"2h 15m"`.

### Solved review questions

1. Why break a task into methods? **Answer:** Smaller responsibilities are easier to name, reuse, and check.
2. What happens after a method finishes? **Answer:** Execution returns to the caller.
3. Should a method name describe its responsibility? **Answer:** Yes.

### Solved exercises

1. Name a method that calculates an item's discounted price. **Solution:** `calculateDiscountedPrice`.
2. How many whole hours are in 150 minutes? **Solution:** `150 / 60` gives 2.
3. What is the leftover minute count for 150 minutes? **Solution:** `150 % 60` gives 30.

### Solved coding challenge

Write a method that calculates a rectangle area and call it from main.

```java
class RectangleArea {
    static int calculateArea(int width, int height) {
        return width * height;
    }

    public static void main(String[] args) {
        int area = calculateArea(8, 5);
        System.out.println("Area: " + area);
    }
}
```

| [Previous: Organize Programs with Methods](057-organize-programs-with-methods.md) | [All chapters](../README.md) | [Next: Pass Information with Method Parameters](059-pass-information-with-method-parameters.md) |
| --- | :---: | ---: |
## References

- [Methods in Java](https://dev.java/learn/classes-objects/)
