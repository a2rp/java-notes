# 082 - Visualize Classes and Object Relationships

**Course section:** Inheritance and abstraction  
**Prerequisites:** Chapter 081 - Create One-Off Behavior with Anonymous Classes  
**Core idea:** Understand shared contracts and relationships between Java types and objects.

| [Previous: Create One-Off Behavior with Anonymous Classes](081-create-one-off-behavior-with-anonymous-classes.md) | [All chapters](../README.md) | [Next: Use Enums for Fixed Choices](083-use-enums-for-fixed-choices.md) |
| --- | :---: | ---: |

## 1. Read a simple class diagram

A class diagram shows types, fields, methods, and relationships. A plus sign commonly marks public members; a minus sign marks private members.

```mermaid
classDiagram
    class LibraryCard {
        -String owner
        -int booksBorrowed
        +borrowBook()
        +returnBook()
    }
    class Book {
        -String title
        +getTitle()
    }
    LibraryCard --> Book : borrows
```

## 2. Recognize common relationships

- Inheritance means one type specializes another, often described as "is a".
- Association means objects collaborate or know about each other.
- Composition means one object owns or contains another object's lifecycle as part of its state.

Choose relationships based on the domain meaning, not only on code reuse.

## 3. Sketch before coding

Write class names, important state, and behavior first. Add arrows only when a relationship is useful to explain the design.

## 4. Trace a method call visually

A sequence diagram can show which object calls which method and in what order. For a small program, a few notes or a sketch may be enough.

### Solved review questions

1. What does a class diagram show? **Answer:** Classes, their members, and relationships.
2. What does inheritance usually model? **Answer:** An "is a" specialization relationship.
3. What is composition often used to express? **Answer:** An object containing or owning another object as part of its design.

### Solved exercises

1. Choose a relationship for a car and an engine. **Solution:** Composition is a natural model because a car has an engine.
2. Choose a relationship for a manager and employee who are both people. **Solution:** Inheritance can model both as specialized people if they share a meaningful person type.
3. What symbols often mark public and private diagram members? **Answer:** Plus for public and minus for private.

### Solved coding challenge

Sketch the following structure as a Mermaid class diagram: a course has a title, a course contains lessons, and each lesson has a name.

**Solution:**

```mermaid
classDiagram
    class Course {
        -String title
    }
    class Lesson {
        -String name
    }
    Course *-- Lesson : contains
```

| [Previous: Create One-Off Behavior with Anonymous Classes](081-create-one-off-behavior-with-anonymous-classes.md) | [All chapters](../README.md) | [Next: Use Enums for Fixed Choices](083-use-enums-for-fixed-choices.md) |
| --- | :---: | ---: |
## References

- [Classes and objects](https://dev.java/learn/classes-objects/)
