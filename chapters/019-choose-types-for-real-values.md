# 019 - Choose Types for Real Values

**Course section:** Java data types and operators  
**Prerequisites:** Chapter 018 - Store Characters with char  
**Core idea:** Learn the Java type concept through small, practical examples.

| [Previous: Store Characters with char](018-store-characters-with-char.md) | [All chapters](../README.md) | [Next: Understand Reference Types](020-understand-reference-types.md) |
| --- | :---: | ---: |

## 1. Start with what the value means

Choose a type by considering the meaning, range, and precision a value needs. A quantity of items is a whole number; a temperature may need a decimal; a yes-or-no status is boolean.

```java
int itemCount = 6;
double temperatureCelsius = 18.4;
boolean deliveryAvailable = true;
char shelfLabel = 'C';
```

Names should describe the value as well as its type.

## 2. Use suitable numeric ranges

`int` is a sensible default for ordinary counts. Use `long` for values that may exceed about 2.1 billion. Use `double` for approximate measurements.

```java
int seatsInRoom = 120;
long totalViews = 5_000_000_000L;
double distanceKm = 3.75;
```

## 3. Represent money carefully

A `double` can have small rounding errors because its binary representation is approximate. For money that must be exact, Java provides `BigDecimal`.

```java
import java.math.BigDecimal;

class PriceExample {
    public static void main(String[] args) {
        BigDecimal price = new BigDecimal("19.95");
        BigDecimal tax = new BigDecimal("1.60");
        System.out.println(price.add(tax));
    }
}
```

When constructing `BigDecimal` from decimal values, prefer a string constructor to avoid carrying an earlier floating-point approximation.

## 4. Keep groups of related data together

Separate variables are fine for a tiny example. When values consistently describe one thing, a class can group them into a meaningful model.

```java
class Product {
    String name;
    int quantity;
    double weightKg;
    boolean available;
}
```

### Solved review questions

1. Which type is a good default for a normal item count? **Answer:** `int`.
2. Why should exact money not rely on `double`? **Answer:** Binary floating-point cannot represent every decimal fraction exactly.
3. Which literal suffix marks a long number? **Answer:** `L`.

### Solved exercises

1. Store a parcel weight of 2.35 kilograms. **Solution:** `double weightKg = 2.35;`
2. Store 3 billion downloads. **Solution:** `long downloads = 3_000_000_000L;`
3. Store whether a product is in stock. **Solution:** `boolean inStock = true;`

### Solved coding challenge

Model a library book copy with an identifier, number of pages, replacement cost, and availability.

```java
class BookCopy {
    public static void main(String[] args) {
        String identifier = "BK-204";
        int pages = 320;
        double replacementCost = 24.50;
        boolean available = true;

        System.out.println(identifier + " has " + pages + " pages.");
        System.out.println("Replacement cost: $" + replacementCost);
        System.out.println("Available: " + available);
    }
}
```

| [Previous: Store Characters with char](018-store-characters-with-char.md) | [All chapters](../README.md) | [Next: Understand Reference Types](020-understand-reference-types.md) |
| --- | :---: | ---: |
## References

- [Primitive types: floating-point](https://dev.java/learn/language/constructs/basics/primitive-types/)
