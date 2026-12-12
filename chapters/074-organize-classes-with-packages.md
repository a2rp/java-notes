# 074 - Organize Classes with Packages

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 073 - Protect Object State with Encapsulation  
**Core idea:** Organize Classes with Packages helps organize Java types and control how objects are created or used.

| [Previous: Protect Object State with Encapsulation](073-protect-object-state-with-encapsulation.md) | [All chapters](../README.md) | [Next: Share Common Behavior with Inheritance](075-share-common-behavior-with-inheritance.md) |
| --- | :---: | ---: |

## 1. A package groups related types

Packages organize classes into named groups and help avoid name conflicts. Package names are usually lowercase and often follow a reversed domain convention.

```java
package com.example.library;

public class Book {
}
```

The package declaration appears at the top of the source file, before imports and the class.

## 2. Match package names to folders

A source file in package `com.example.library` is normally stored under folders `com/example/library` relative to the source root. Build tools configure source roots for you.

## 3. Import types from another package

An import lets code use a type by its simple name instead of writing its fully qualified name.

```java
import java.util.ArrayList;

class Shelf {
    ArrayList<String> titles = new ArrayList<>();
}
```

Types in the same package do not need to import each other.

## 4. Access and packages work together

Package-private members are available inside the same package. Public members can be used from other packages, subject to class visibility.

### Solved review questions

1. Where does a package declaration go? **Answer:** At the top of the source file.
2. How are package names conventionally written? **Answer:** Lowercase.
3. What does an import do? **Answer:** Makes a type available by its simple name in the file.

### Solved exercises

1. Write a package declaration for `com.example.shop`. **Solution:** `package com.example.shop;`
2. Which package contains `ArrayList`? **Answer:** `java.util`.
3. Can code in another package access a package-private field? **Answer:** No.

### Solved coding challenge

Write a small class that imports ArrayList and stores two course titles.

```java
import java.util.ArrayList;

class CourseShelf {
    public static void main(String[] args) {
        ArrayList<String> courses = new ArrayList<>();
        courses.add("Java Basics");
        courses.add("Object Design");
        System.out.println(courses);
    }
}
```

| [Previous: Protect Object State with Encapsulation](073-protect-object-state-with-encapsulation.md) | [All chapters](../README.md) | [Next: Share Common Behavior with Inheritance](075-share-common-behavior-with-inheritance.md) |
| --- | :---: | ---: |
## References

- [Packages](https://dev.java/learn/packages/)
