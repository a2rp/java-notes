# 070 - Refer to the Current Object with this

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 069 - Initialize Objects with Constructors  
**Core idea:** Design objects with meaningful state, behavior, and controlled access.

| [Previous: Initialize Objects with Constructors](069-initialize-objects-with-constructors.md) | [All chapters](../README.md) | [Next: Control Access with Access Modifiers](071-control-access-with-access-modifiers.md) |
| --- | :---: | ---: |

## 1. What this refers to

Inside an instance method or constructor, `this` refers to the current object. It can distinguish an object's field from a parameter with the same name.

```java
class Member {
    String name;

    Member(String name) {
        this.name = name;
    }
}
```

The left side is the field; the right side is the constructor parameter.

## 2. Call another instance method

You can use `this` to make it explicit that a method belongs to the current object. It is often optional.

```java
class Lamp {
    boolean isOn;

    void turnOn() {
        this.isOn = true;
    }
}
```

## 3. Chain constructors

Use `this(arguments)` to call another constructor in the same class. It must appear as the first constructor statement.

```java
class Member {
    String name;
    int points;

    Member(String name) {
        this(name, 0);
    }

    Member(String name, int points) {
        this.name = name;
        this.points = points;
    }
}
```

## 4. Limits of this

`this` refers to an instance, so it cannot be used in a static method where no current object exists.

### Solved review questions

1. What does `this` refer to in an instance method? **Answer:** The current object.
2. Why write `this.name = name` in a constructor? **Answer:** To distinguish the field from the same-named parameter.
3. Where must `this(...)` appear in a constructor? **Answer:** First.

### Solved exercises

1. Assign a parameter `age` to a field `age`. **Solution:** `this.age = age;`.
2. Can a static method use `this`? **Answer:** No.
3. Delegate a one-argument constructor to a two-argument one. **Solution:** `this(value, defaultCount);` as the first statement.

### Solved coding challenge

Create a `Book` with overloaded constructors, using `this` to supply a default page count.

```java
class Book {
    String title;
    int pages;

    Book(String title) {
        this(title, 100);
    }

    Book(String title, int pages) {
        this.title = title;
        this.pages = pages;
    }

    void printDetails() {
        System.out.println(this.title + " - " + this.pages + " pages");
    }
}

class BookDemo {
    public static void main(String[] args) {
        Book shortBook = new Book("Quick Java");
        Book longBook = new Book("Java in Depth", 420);
        shortBook.printDetails();
        longBook.printDetails();
    }
}
```

| [Previous: Initialize Objects with Constructors](069-initialize-objects-with-constructors.md) | [All chapters](../README.md) | [Next: Control Access with Access Modifiers](071-control-access-with-access-modifiers.md) |
| --- | :---: | ---: |
## References

- [this keyword](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
