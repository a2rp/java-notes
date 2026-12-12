# 069 - Initialize Objects with Constructors

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 068 - Practice Designing a Class  
**Core idea:** Design objects with meaningful state, behavior, and controlled access.

| [Previous: Practice Designing a Class](068-practice-designing-a-class.md) | [All chapters](../README.md) | [Next: Refer to the Current Object with this](070-refer-to-the-current-object-with-this.md) |
| --- | :---: | ---: |

## 1. A constructor initializes a new object

A constructor has the same name as its class and has no return type. Java runs it when an object is created with `new`.

```java
class Ticket {
    String event;

    Ticket() {
        event = "Community Meetup";
    }
}
```

## 2. Pass starting values

Parameters let callers provide the initial state.

```java
class Ticket {
    String event;
    int seat;

    Ticket(String eventName, int seatNumber) {
        event = eventName;
        seat = seatNumber;
    }
}

Ticket ticket = new Ticket("Design Night", 12);
```

## 3. Default constructor rule

If a class declares no constructors, Java provides a no-argument default constructor. Once you declare any constructor, Java does not add that default constructor automatically.

## 4. Overload constructors

A class can have multiple constructors with different parameter lists. One constructor can delegate to another with `this(...)`; that constructor call must be the first statement.

```java
class Badge {
    String label;

    Badge() {
        this("New member");
    }

    Badge(String label) {
        this.label = label;
    }
}
```

### Solved review questions

1. Does a constructor have a return type? **Answer:** No, not even `void`.
2. When does a constructor run? **Answer:** When a new object is created.
3. Does Java keep providing a no-argument default constructor after you declare a constructor? **Answer:** No.

### Solved exercises

1. Write a no-argument constructor for `Lamp`. **Solution:** `Lamp() { }`.
2. Initialize a `Book` title from a parameter. **Solution:** `Book(String title) { this.title = title; }`.
3. How can a constructor call another constructor in the same class? **Answer:** With `this(...)` as its first statement.

### Solved coding challenge

Create a `Course` class with a title and lesson count, initialize both in a constructor, and print a summary.

```java
class Course {
    String title;
    int lessons;

    Course(String title, int lessons) {
        this.title = title;
        this.lessons = lessons;
    }

    void printSummary() {
        System.out.println(title + " has " + lessons + " lessons.");
    }
}

class CourseDemo {
    public static void main(String[] args) {
        Course course = new Course("Java Starter", 12);
        course.printSummary();
    }
}
```

| [Previous: Practice Designing a Class](068-practice-designing-a-class.md) | [All chapters](../README.md) | [Next: Refer to the Current Object with this](070-refer-to-the-current-object-with-this.md) |
| --- | :---: | ---: |
## References

- [Constructors](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
