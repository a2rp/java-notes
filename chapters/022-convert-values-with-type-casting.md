# 022 - Convert Values with Type Casting

**Course section:** Java data types and operators  
**Prerequisites:** Chapter 021 - Infer Local Variable Types with var  
**Core idea:** Learn the Java type concept through small, practical examples.

| [Previous: Infer Local Variable Types with var](021-infer-local-variable-types-with-var.md) | [All chapters](../README.md) | [Next: Use Java Operators in Expressions](023-use-java-operators-in-expressions.md) |
| --- | :---: | ---: |

## 1. Widening conversions

A widening numeric conversion moves to a type that can represent a broader range or precision. Java permits many widening conversions automatically.

```java
int count = 42;
double measurement = count;
System.out.println(measurement); // 42.0
```

## 2. Narrowing conversions

A narrowing conversion needs an explicit cast because information may be lost. A decimal part can be discarded, and a value outside the target range may wrap.

```java
double price = 8.99;
int wholePart = (int) price;
System.out.println(wholePart); // 8
```

Casting is not rounding. Use `Math.round` if the desired behavior is rounding.

```java
double rating = 4.7;
long rounded = Math.round(rating); // 5
```

## 3. Convert between text and numbers

A cast changes compatible numeric types. It does not parse text. Use parsing methods to convert numeric text.

```java
String input = "125";
int quantity = Integer.parseInt(input);
double distance = Double.parseDouble("3.75");
```

Invalid numeric text causes `NumberFormatException`, so real programs should validate or handle input errors.

## 4. Reference casts

Reference casts are different from numeric casts. A downcast can fail at runtime if the referenced object is not actually an instance of the requested type. Learn class relationships before using one.

### Solved review questions

1. Does widening from int to double need a cast? **Answer:** Usually no; it is an automatic widening conversion.
2. Does `(int) 8.9` round to 9? **Answer:** No. It discards the fractional part and becomes 8.
3. Which method parses a string into an integer? **Answer:** `Integer.parseInt`.

### Solved exercises

1. Convert an integer to a double. **Solution:** `double result = 12;`
2. Keep only the whole part of 6.4. **Solution:** `int result = (int) 6.4;`
3. Parse the text `"42"`. **Solution:** `int answer = Integer.parseInt("42");`

### Solved coding challenge

Read a numeric value represented as text, convert it, and calculate the remaining stock after a sale.

```java
class StockUpdate {
    public static void main(String[] args) {
        String stockText = "48";
        String soldText = "13";
        int stock = Integer.parseInt(stockText);
        int sold = Integer.parseInt(soldText);
        int remaining = stock - sold;

        System.out.println("Remaining: " + remaining);
    }
}
```

| [Previous: Infer Local Variable Types with var](021-infer-local-variable-types-with-var.md) | [All chapters](../README.md) | [Next: Use Java Operators in Expressions](023-use-java-operators-in-expressions.md) |
| --- | :---: | ---: |
## References

- [Type conversions and promotions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html)
