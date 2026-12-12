# 140 - Use Modern Java Language Features

**Course section:** Section 21 - Java streams, testing, builds, and modern syntax

**Prerequisites:** Chapter 139-build-java-projects-with-maven - Build Java Projects with Maven

**Core idea:** Use modern Java syntax to model data and decisions more clearly, while declaring the Java release your project supports.

| [Previous: Build Java Projects with Maven](139-build-java-projects-with-maven.md) | [All chapters](../README.md) | [Next: Manage Concurrent Tasks Safely](141-manage-concurrent-tasks-safely.md) |
| --- | :---: | ---: |

## Records for data carriers

A record declares components in its header and supplies a canonical constructor, accessors, and value-based equals, hashCode, and toString. Records are shallowly immutable: component references cannot be reassigned, though referenced mutable objects may still change.

```java
record Point(int x, int y) {}
```

## Switch expressions and text blocks

A switch expression returns a value and uses arrow labels without fall-through. Text blocks use triple quotes for readable multiline strings. These features can reduce boilerplate while preserving clear behavior.

## Pattern matching and sealed types

Pattern matching for instanceof can test a type and introduce a scoped variable. Sealed classes and interfaces restrict which types may extend or implement them. These features are available in modern Java releases; avoid preview features unless the project explicitly enables them.

Set a project release level and ensure the installed JDK supports the chosen syntax.

## Solved review questions

1. **What methods does a record generate?**

   Accessors, a canonical constructor, and value-oriented equals, hashCode, and toString implementations.

2. **Do arrow labels in a switch expression fall through?**

   No.

3. **What do sealed types restrict?**

   Which classes or interfaces may extend or implement them.

## Solved exercises

1. **Declare a record with name and age.**

   `record Person(String name, int age) {}`.

2. **Use a switch expression for weekday name.**

   Assign the result of `switch (day) { case 1 -> "Monday"; default -> "Other"; }`.

3. **What must be checked before using a new language feature?**

   The project's target Java release and available JDK version.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
sealed interface Delivery permits Pickup, Courier {}
record Pickup(String location) implements Delivery {}
record Courier(String trackingCode) implements Delivery {}

class ModernJavaDemo {
    static String describe(Delivery delivery) {
        return switch (delivery) {
            case Pickup pickup -> "Collect at " + pickup.location();
            case Courier courier -> "Track " + courier.trackingCode();
        };
    }

    public static void main(String[] args) {
        String greeting = """
            Java can represent
            multiline text clearly.
            """;
        System.out.println(greeting);
        System.out.println(describe(new Courier("ZX-204")));
    }
}
```

| [Previous: Build Java Projects with Maven](139-build-java-projects-with-maven.md) | [All chapters](../README.md) | [Next: Manage Concurrent Tasks Safely](141-manage-concurrent-tasks-safely.md) |
| --- | :---: | ---: |
## References

- [Java release documentation](https://dev.java/learn/)
