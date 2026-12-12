# 064 - Think in Objects and Responsibilities

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 063 - Solve Problems with Recursion  
**Core idea:** Think in Objects and Responsibilities helps model related state and behavior with Java classes.

| [Previous: Solve Problems with Recursion](063-solve-problems-with-recursion.md) | [All chapters](../README.md) | [Next: Create Classes and Objects](065-create-classes-and-objects.md) |
| --- | :---: | ---: |

## 1. Model a program with objects

Object-oriented programming organizes software around objects. An object combines state, stored in fields, with behavior, provided by methods.

A library book might store a title and page count, and provide behavior such as printing a label. An object is one particular book; a class describes what its book objects have in common.

## 2. Class as a blueprint, object as an instance

A class defines a type. Each object created from that class has its own instance fields.

```java
class Lamp {
    String color;
    boolean isOn;

    void turnOn() {
        isOn = true;
    }
}
```

Two Lamp objects can hold different colors and on/off states while sharing the same class definition.

## 3. Give each class a clear responsibility

A class should represent one concept that makes sense in the program. Keep related data and behavior together. Avoid making one class responsible for unrelated tasks.

## 4. OOP is a set of useful tools

Classes and objects are the foundation. Encapsulation controls access to state; inheritance reuses and specializes a type; polymorphism lets different objects respond through a shared type. These ideas will be introduced separately.

### Solved review questions

1. What does a class describe? **Answer:** A type and the fields and behavior its objects can have.
2. What is an object? **Answer:** A particular instance of a class.
3. What are state and behavior? **Answer:** State is stored data; behavior is work performed by methods.

### Solved exercises

1. Name two fields for a bicycle object. **Solution:** `brand` and `gearCount`.
2. Name a behavior for a bicycle. **Solution:** `changeGear` or `ringBell`.
3. Which concept controls access to an object's data? **Answer:** Encapsulation.

### Solved coding challenge

Create a simple `Light` class with state and behavior, then use an object to switch it on.

```java
class Light {
    boolean isOn;

    void turnOn() {
        isOn = true;
    }
}

class LightDemo {
    public static void main(String[] args) {
        Light deskLight = new Light();
        deskLight.turnOn();
        System.out.println("Light on: " + deskLight.isOn);
    }
}
```

| [Previous: Solve Problems with Recursion](063-solve-problems-with-recursion.md) | [All chapters](../README.md) | [Next: Create Classes and Objects](065-create-classes-and-objects.md) |
| --- | :---: | ---: |
## References

- [Object-oriented programming](https://dev.java/learn/classes-objects/)
