# 123 - Write Reusable Code with Generics

**Course section:** Section 18 - Advanced Java tools

**Prerequisites:** Chapter 122-use-java-wrapper-classes - Use Java Wrapper Classes

**Core idea:** Use type parameters to write reusable classes and methods while retaining compile-time type safety.

| [Previous: Use Java Wrapper Classes](122-use-java-wrapper-classes.md) | [All chapters](../README.md) | [Next: Describe Code with Java Annotations](124-describe-code-with-java-annotations.md) |
| --- | :---: | ---: |

## Type parameters prevent unsafe casts

A generic type declares a placeholder such as `T`, then uses it for values it stores or returns. `List<String>` tells the compiler that the list contains strings, so callers do not need to cast each result.

Common type parameter names include T for a type, E for an element, K for a key, and V for a value. These are conventions, not keywords.

## Write a generic class

Declare a class parameter after its name: `class Box<T>`. A `Box<String>` stores a String, while a `Box<Integer>` stores an Integer. Java generics use reference types, so primitive values use wrappers.

## Write methods and bounds

A generic method declares its own type parameter before the return type, such as `<T> T first(T left, T right)`. Bounds constrain operations: `<T extends Number>` allows methods available on Number. `? extends T` is useful for reading a subtype collection; `? super T` is useful for adding values of T.

## Solved review questions

1. **What does the T in Box<T> represent?**

   A type parameter supplied when the generic class is used.

2. **Can List<double> be declared?**

   No. Use List<Double>.

3. **What does `<T extends Number>` allow?**

   It restricts T to Number or a subclass, so Number operations are available.

## Solved exercises

1. **Declare a box that holds a String.**

   `Box<String> box = new Box<>();`

2. **Why are generics safer than an untyped Object list?**

   The compiler checks the element types and reduces runtime casting errors.

3. **Which wildcard is useful when a method only reads numbers from a list of subtypes?**

   `? extends Number`.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class Box<T> {
    private T value;

    void set(T value) {
        this.value = value;
    }

    T get() {
        return value;
    }
}

class GenericPair {
    public static void main(String[] args) {
        Box<String> message = new Box<>();
        message.set("Generics keep types clear");
        System.out.println(message.get());

        Box<Integer> count = new Box<>();
        count.set(3);
        System.out.println(count.get());
    }
}
```

| [Previous: Use Java Wrapper Classes](122-use-java-wrapper-classes.md) | [All chapters](../README.md) | [Next: Describe Code with Java Annotations](124-describe-code-with-java-annotations.md) |
| --- | :---: | ---: |
## References

- [Generics tutorial](https://dev.java/learn/generics/)
