# 030 - Join Text with String Concatenation

**Course section:** Text and numeric tools  
**Prerequisites:** Chapter 029 - Build and Inspect Java Strings  
**Core idea:** Build confidence with text and numeric values through small Java examples.

| [Previous: Build and Inspect Java Strings](029-build-and-inspect-java-strings.md) | [All chapters](../README.md) | [Next: Combine Strings and Numbers Safely](031-combine-strings-and-numbers-safely.md) |
| --- | :---: | ---: |

## 1. Concatenate with +

The `+` operator joins strings. Each string remains unchanged because strings are immutable.

```java
String first = "Good";
String second = " morning";
String greeting = first + second;
System.out.println(greeting);
```

## 2. Join variables and literals

Concatenation can combine literals and values to build a sentence.

```java
String name = "Ari";
int lessons = 5;
String summary = name + " completed " + lessons + " lessons.";
System.out.println(summary);
```

## 3. Watch evaluation from left to right

When text appears first, subsequent `+` operations join text. Parentheses can make numeric arithmetic happen first.

```java
System.out.println("Score: " + 6 + 9);     // Score: 69
System.out.println("Score: " + (6 + 9));   // Score: 15
```

For many repeated additions, consider `StringBuilder` instead.

### Solved review questions

1. What operator commonly concatenates strings? **Answer:** `+`.
2. What is `"A" + 2 + 3`? **Answer:** `A23`.
3. How can you add the numbers before joining? **Answer:** Use parentheses, such as `"A" + (2 + 3)`.

### Solved exercises

1. Join `"North"` and `" Star"`. **Solution:** `String title = "North" + " Star";`
2. Build a message with a name and score. **Solution:** `String message = name + " scored " + score;`
3. Make `"Items: 10"` from 4 and 6. **Solution:** `"Items: " + (4 + 6)`.

### Solved coding challenge

Build a readable receipt line from a product, quantity, and unit price.

```java
class ReceiptLine {
    public static void main(String[] args) {
        String product = "Pencil";
        int quantity = 4;
        double unitPrice = 0.75;
        double total = quantity * unitPrice;

        String line = product + " x " + quantity + " = $" + total;
        System.out.println(line);
    }
}
```

| [Previous: Build and Inspect Java Strings](029-build-and-inspect-java-strings.md) | [All chapters](../README.md) | [Next: Combine Strings and Numbers Safely](031-combine-strings-and-numbers-safely.md) |
| --- | :---: | ---: |
## References

- [String concatenation](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
