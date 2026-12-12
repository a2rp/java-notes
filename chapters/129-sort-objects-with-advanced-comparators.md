# 129 - Sort Objects with Advanced Comparators

**Course section:** Section 18 - Advanced Java tools

**Prerequisites:** Chapter 128-handle-optional-values-clearly - Handle Optional Values Clearly

**Core idea:** Combine comparator rules to sort objects by multiple fields and define a deliberate order for exceptional values.

| [Previous: Handle Optional Values Clearly](128-handle-optional-values-clearly.md) | [All chapters](../README.md) | [Next: Solve Common Java How-to Tasks](130-solve-common-java-how-to-tasks.md) |
| --- | :---: | ---: |

## Build a comparator by field

Use `Comparator.comparing` for comparable fields and `comparingInt` or `comparingDouble` for primitive keys. Chain a tie-breaker with `thenComparing` so equal primary values have a predictable secondary order.

```java
products.sort(Comparator.comparing(Product::category)
    .thenComparingInt(Product::price));
```

## Reverse one part or the whole order

Calling `reversed()` on the complete comparator reverses the entire ordering. To reverse only one sort key, reverse that key's comparator before chaining the next key. Put the chain in a named variable when it becomes hard to read.

## Handle nulls explicitly

Use `Comparator.nullsFirst` or `Comparator.nullsLast` when a field or whole item can be null. Sorting with a comparator that does not define null handling may throw NullPointerException.

List.sort modifies the list and is stable, so items that compare equally keep their relative order.

## Solved review questions

1. **What does thenComparing do?**

   It adds a secondary comparison when the previous comparator considers two values equal.

2. **How can null names be placed last?**

   Use `Comparator.nullsLast(...)` for that field's comparator.

3. **Does reversed on a complete chain reverse every key?**

   Yes. It reverses the ordering produced by the whole comparator.

## Solved exercises

1. **Sort employees by department, then salary ascending.**

   Chain `comparing(Employee::department).thenComparingInt(Employee::salary)`.

2. **Sort only the primary key descending and keep a secondary key ascending.**

   Reverse the primary comparator before calling thenComparing on the secondary key.

3. **What happens if List.sort is called on an unmodifiable list?**

   It throws UnsupportedOperationException.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

class Product {
    private final String category;
    private final String name;
    private final int price;

    Product(String category, String name, int price) {
        this.category = category;
        this.name = name;
        this.price = price;
    }

    String category() { return category; }
    String name() { return name; }
    int price() { return price; }

    public String toString() {
        return category + " " + name + " (" + price + ")";
    }
}

class AdvancedProductSort {
    public static void main(String[] args) {
        List<Product> products = new ArrayList<>(List.of(
            new Product("Tools", "Brush", 12),
            new Product("Books", "Atlas", 24),
            new Product("Books", "Basics", 14)
        ));

        Comparator<Product> order = Comparator.comparing(Product::category)
            .thenComparingInt(Product::price)
            .thenComparing(Product::name);
        products.sort(order);
        products.forEach(System.out::println);
    }
}
```

| [Previous: Handle Optional Values Clearly](128-handle-optional-values-clearly.md) | [All chapters](../README.md) | [Next: Solve Common Java How-to Tasks](130-solve-common-java-how-to-tasks.md) |
| --- | :---: | ---: |
## References

- [Comparator API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Comparator.html)
