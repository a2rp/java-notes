# 075 - Share Common Behavior with Inheritance

**Course section:** Inheritance and abstraction  
**Prerequisites:** Chapter 074 - Organize Classes with Packages  
**Core idea:** Share Common Behavior with Inheritance helps organize Java types and control how objects are created or used.

| [Previous: Organize Classes with Packages](074-organize-classes-with-packages.md) | [All chapters](../README.md) | [Next: Customize Behavior with Polymorphism](076-customize-behavior-with-polymorphism.md) |
| --- | :---: | ---: |

## 1. Extend a superclass

Inheritance lets a subclass extend one superclass with `extends`. The subclass inherits accessible members and can add its own behavior.

```java
class Vehicle {
    void start() {
        System.out.println("Vehicle started");
    }
}

class Bicycle extends Vehicle {
    void ringBell() {
        System.out.println("Ring ring");
    }
}
```

## 2. Use inherited behavior

A Bicycle can use the accessible `start` method and its own `ringBell` method.

```java
Bicycle bicycle = new Bicycle();
bicycle.start();
bicycle.ringBell();
```

## 3. Java class inheritance is single

A class can directly extend only one class, though it can implement multiple interfaces. Constructors are not inherited. Use inheritance for a true "is a" relationship; choose composition when one object simply uses another.

### Solved review questions

1. Which keyword makes one class extend another? **Answer:** `extends`.
2. How many classes can a Java class directly extend? **Answer:** One.
3. Are constructors inherited? **Answer:** No.

### Solved exercises

1. Make `ElectricCar` extend `Car`. **Solution:** `class ElectricCar extends Car { }`.
2. Can a subclass add a method of its own? **Answer:** Yes.
3. When may composition be a better choice? **Answer:** When the relationship is "has a" or uses another object rather than "is a".

### Solved coding challenge

Create a general `Appliance` with a method to turn on, then a `Fan` subclass with its own speed setting.

```java
class Appliance {
    void turnOn() {
        System.out.println("Appliance is on");
    }
}

class Fan extends Appliance {
    int speed = 1;

    void showSpeed() {
        System.out.println("Fan speed: " + speed);
    }
}

class FanDemo {
    public static void main(String[] args) {
        Fan fan = new Fan();
        fan.turnOn();
        fan.showSpeed();
    }
}
```

| [Previous: Organize Classes with Packages](074-organize-classes-with-packages.md) | [All chapters](../README.md) | [Next: Customize Behavior with Polymorphism](076-customize-behavior-with-polymorphism.md) |
| --- | :---: | ---: |
## References

- [Inheritance](https://dev.java/learn/inheritance/)
