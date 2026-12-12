# 078 - Group Related Types with Nested Classes

**Course section:** Inheritance and abstraction  
**Prerequisites:** Chapter 077 - Access Parent Behavior with super  
**Core idea:** Share common behavior while allowing types to customize their implementation.

| [Previous: Access Parent Behavior with super](077-access-parent-behavior-with-super.md) | [All chapters](../README.md) | [Next: Share a Contract with Abstract Classes](079-share-a-contract-with-abstract-classes.md) |
| --- | :---: | ---: |

## 1. A class can be declared inside another class

A nested class is declared inside an enclosing class. It can keep a helper type close to the code it supports.

## 2. Static nested class

A static nested class does not need an instance of the enclosing class.

```java
class Parcel {
    static class Label {
        String text;
    }
}
```

Create it with `Parcel.Label label = new Parcel.Label();`.

## 3. Non-static inner class

An inner class is a non-static nested class. It is associated with an instance of the enclosing class and can access that object's private members.

```java
class House {
    private String address = "12 Cedar Lane";
    class Room {
        void printAddress() {
            System.out.println(address);
        }
    }
}
```

Create it with an outer instance first: `House house = new House(); House.Room room = house.new Room();`.

## 4. Local nested classes

A local class declared inside a method is limited to that method. Use nested classes when the helper type is closely tied to its enclosing type, not simply to avoid creating a separate file.

### Solved review questions

1. Does a static nested class require an outer object? **Answer:** No.
2. What does a non-static inner class relate to? **Answer:** A specific outer instance.
3. How do you create an inner class object? **Answer:** Through an outer object with `outer.new Inner()`.

### Solved exercises

1. Create a static nested class `Point` inside `MapView`. **Solution:** Declare `static class Point` inside MapView.
2. Which nested class can access an instance's private field? **Answer:** A non-static inner class associated with that instance.
3. When are nested types useful? **Answer:** When a helper type is tightly connected to its enclosing class.

### Solved coding challenge

Create a `Computer` with an inner `Drive` that can display the computer's private model name.

```java
class Computer {
    private String model = "Mistral";

    class Drive {
        void printOwnerModel() {
            System.out.println(model);
        }
    }
}

class ComputerDemo {
    public static void main(String[] args) {
        Computer computer = new Computer();
        Computer.Drive drive = computer.new Drive();
        drive.printOwnerModel();
    }
}
```

| [Previous: Access Parent Behavior with super](077-access-parent-behavior-with-super.md) | [All chapters](../README.md) | [Next: Share a Contract with Abstract Classes](079-share-a-contract-with-abstract-classes.md) |
| --- | :---: | ---: |
## References

- [Nested classes](https://dev.java/learn/classes-objects/nested-classes/)
