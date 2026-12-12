# 065 - Create Classes and Objects

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 064 - Think in Objects and Responsibilities  
**Core idea:** Create Classes and Objects helps model related state and behavior with Java classes.

| [Previous: Think in Objects and Responsibilities](064-think-in-objects-and-responsibilities.md) | [All chapters](../README.md) | [Next: Store Object State in Fields](066-store-object-state-in-fields.md) |
| --- | :---: | ---: |

## 1. Declare a class

Use the `class` keyword followed by a class name and a body. Class names use UpperCamelCase.

```java
class Notebook {
    String title;
}
```

When a top-level class is public, the source file name must match it. Small examples can place package-private classes together in one file.

## 2. Create an object with new

A variable can refer to an object created with `new`.

```java
Notebook first = new Notebook();
Notebook second = new Notebook();
```

Each instance has its own instance field values.

## 3. Access members with dot notation

Use a dot to access a field or call a method on an object.

```java
first.title = "Java Notes";
System.out.println(first.title);
```

## 4. Reference variables

An object variable stores a reference. Assigning one variable to another copies the reference, so both names can refer to the same object.

```java
Notebook copy = first;
copy.title = "Updated Notes";
System.out.println(first.title); // Updated Notes
```

### Solved review questions

1. Which keyword declares a class? **Answer:** `class`.
2. Which keyword creates an instance? **Answer:** `new`.
3. What does assigning one object variable to another copy? **Answer:** The reference, not a separate object.

### Solved exercises

1. Declare a `Student` class. **Solution:** `class Student { }`.
2. Create an object named `learner`. **Solution:** `Student learner = new Student();`.
3. How do you read an object's field? **Answer:** Use dot notation, such as `learner.name`.

### Solved coding challenge

Create two `Playlist` objects and give each a different title.

```java
class Playlist {
    String title;
}

class PlaylistDemo {
    public static void main(String[] args) {
        Playlist focus = new Playlist();
        Playlist travel = new Playlist();

        focus.title = "Focus Mix";
        travel.title = "Road Trip";
        System.out.println(focus.title);
        System.out.println(travel.title);
    }
}
```

| [Previous: Think in Objects and Responsibilities](064-think-in-objects-and-responsibilities.md) | [All chapters](../README.md) | [Next: Store Object State in Fields](066-store-object-state-in-fields.md) |
| --- | :---: | ---: |
## References

- [Classes and objects](https://dev.java/learn/classes-objects/)
