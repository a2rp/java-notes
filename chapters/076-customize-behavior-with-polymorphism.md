# 076 - Customize Behavior with Polymorphism

**Course section:** Inheritance and abstraction  
**Prerequisites:** Chapter 075 - Share Common Behavior with Inheritance  
**Core idea:** Share common behavior while allowing types to customize their implementation.

| [Previous: Share Common Behavior with Inheritance](075-share-common-behavior-with-inheritance.md) | [All chapters](../README.md) | [Next: Access Parent Behavior with super](077-access-parent-behavior-with-super.md) |
| --- | :---: | ---: |

## 1. One parent type, different child behavior

Polymorphism allows a parent type reference to refer to objects of different subclasses. An overridden instance method runs according to the object's actual class.

```java
class Notification {
    void send() {
        System.out.println("Sending a notification");
    }
}
class EmailNotification extends Notification {
    @Override
    void send() {
        System.out.println("Sending email");
    }
}
class TextNotification extends Notification {
    @Override
    void send() {
        System.out.println("Sending text message");
    }
}
```

## 2. Call through the shared type

```java
Notification first = new EmailNotification();
Notification second = new TextNotification();
first.send();
second.send();
```

The reference type controls which members are available at compile time. The object's runtime class determines which overridden instance method executes.

## 3. Mark overrides

Use `@Override` when a subclass intends to override a parent method. The compiler catches a misspelled or mismatched method signature.

## 4. Use polymorphism to simplify callers

A method can accept a parent type and call its common method without needing a separate branch for each subclass.

### Solved review questions

1. What determines which overridden instance method runs? **Answer:** The object's runtime class.
2. Why use `@Override`? **Answer:** It asks the compiler to verify the override.
3. Can a superclass reference point to a subclass object? **Answer:** Yes.

### Solved exercises

1. Create a `Dog` that overrides `makeSound` from `Animal`. **Solution:** Declare `@Override void makeSound()` in Dog.
2. What does `Animal pet = new Dog()` demonstrate? **Answer:** A parent reference referring to a subclass object.
3. Which members can be called through `pet` directly? **Answer:** Members available on the Animal reference type.

### Solved coding challenge

Store different shapes in a common array and calculate each area through an overridden method.

```java
abstract class Shape {
    abstract double area();
}
class Square extends Shape {
    private final double side;
    Square(double side) { this.side = side; }
    @Override double area() { return side * side; }
}
class Circle extends Shape {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    @Override double area() { return Math.PI * radius * radius; }
}
class ShapeAreas {
    public static void main(String[] args) {
        Shape[] shapes = {new Square(3), new Circle(2)};
        for (Shape shape : shapes) {
            System.out.println(shape.area());
        }
    }
}
```

| [Previous: Share Common Behavior with Inheritance](075-share-common-behavior-with-inheritance.md) | [All chapters](../README.md) | [Next: Access Parent Behavior with super](077-access-parent-behavior-with-super.md) |
| --- | :---: | ---: |
## References

- [Polymorphism](https://dev.java/learn/inheritance/)
