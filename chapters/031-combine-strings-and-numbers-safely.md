# 031 - Combine Strings and Numbers Safely

**Course section:** Text and numeric tools  
**Prerequisites:** Chapter 030 - Join Text with String Concatenation  
**Core idea:** Build confidence with text and numeric values through small Java examples.

| [Previous: Join Text with String Concatenation](030-join-text-with-string-concatenation.md) | [All chapters](../README.md) | [Next: Write Special Characters in Strings](032-write-special-characters-in-strings.md) |
| --- | :---: | ---: |

## 1. A string changes the meaning of +

If either side of `+` is a string, Java concatenates text. That can surprise you when arithmetic was intended.

```java
System.out.println(4 + 5 + " points"); // 9 points
System.out.println("Points: " + 4 + 5); // Points: 45
```

Operations are evaluated from left to right. Use parentheses to state the intended arithmetic.

```java
int apples = 4;
int oranges = 5;
String total = "Fruit count: " + (apples + oranges);
```

## 2. Convert numbers to text deliberately

Concatenation automatically converts a value to text for display. For explicit conversion, use `String.valueOf`.

```java
int code = 204;
String codeText = String.valueOf(code);
```

When reading numeric text back into a number, use parsing methods such as `Integer.parseInt` or `Double.parseDouble`.

```java
int count = Integer.parseInt("12");
```

## 3. Keep calculations separate from presentation

Calculate numeric results in numeric variables first, then build a display string. This avoids mixing calculation intent with formatting.

### Solved review questions

1. What does `"Total " + 2 + 3` produce? **Answer:** `Total 23`.
2. How do you force 2 and 3 to add first? **Answer:** `"Total " + (2 + 3)`.
3. Which method parses integer text? **Answer:** `Integer.parseInt`.

### Solved exercises

1. Make the display `"Sum: 14"` from 9 and 5. **Solution:** `"Sum: " + (9 + 5)`.
2. Convert integer `42` into a string. **Solution:** `String.valueOf(42)`.
3. Convert `"3.5"` into a double. **Solution:** `Double.parseDouble("3.5")`.

### Solved coding challenge

Calculate the total price numerically before constructing a summary line.

```java
class CartSummary {
    public static void main(String[] args) {
        int quantity = 3;
        double priceEach = 4.25;
        double total = quantity * priceEach;
        String summary = "3 notebooks cost $" + total;

        System.out.println(summary);
    }
}
```

| [Previous: Join Text with String Concatenation](030-join-text-with-string-concatenation.md) | [All chapters](../README.md) | [Next: Write Special Characters in Strings](032-write-special-characters-in-strings.md) |
| --- | :---: | ---: |
## References

- [Numbers and strings](https://dev.java/learn/language/constructs/basics/strings/)
