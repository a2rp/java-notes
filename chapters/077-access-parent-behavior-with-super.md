# 077 - Access Parent Behavior with super

**Course section:** Inheritance and abstraction  
**Prerequisites:** Chapter 076 - Customize Behavior with Polymorphism  
**Core idea:** Share common behavior while allowing types to customize their implementation.

| [Previous: Customize Behavior with Polymorphism](076-customize-behavior-with-polymorphism.md) | [All chapters](../README.md) | [Next: Group Related Types with Nested Classes](078-group-related-types-with-nested-classes.md) |
| --- | :---: | ---: |

## 1. Refer to the superclass

The keyword `super` refers to the direct parent class part of the current object. It can call a parent constructor or access a parent implementation that a subclass overrides.

## 2. Call a parent constructor

A superclass constructor call with `super(arguments)` must be the first statement in a subclass constructor.

```java
class Person {
    String name;
    Person(String name) {
        this.name = name;
    }
}
class Learner extends Person {
    int level;
    Learner(String name, int level) {
        super(name);
        this.level = level;
    }
}
```

If omitted, Java attempts to call a no-argument parent constructor. That fails if the parent has no accessible no-argument constructor.

## 3. Call the parent implementation

```java
class Message {
    void print() {
        System.out.println("Message");
    }
}
class Alert extends Message {
    @Override
    void print() {
        super.print();
        System.out.println("Alert");
    }
}
```

## 4. Distinguish this and super

`this` refers to the current object; `super` accesses the direct superclass implementation. A constructor cannot begin with both calls, so use constructor delegation carefully.

### Solved review questions

1. What does `super(...)` call? **Answer:** A superclass constructor.
2. Where must a superclass constructor call appear? **Answer:** First in the subclass constructor.
3. What can `super.method()` do? **Answer:** Invoke the parent implementation of that method.

### Solved exercises

1. Call a parent constructor that accepts a String name. **Solution:** `super(name);` as the first statement.
2. Call the overridden parent `print` method. **Solution:** `super.print();`.
3. Does a child inherit its parent's constructors? **Answer:** No.

### Solved coding challenge

Create a `PremiumMember` subclass that initializes the parent member name and adds a benefit label.

```java
class Member {
    String name;
    Member(String name) {
        this.name = name;
    }
}
class PremiumMember extends Member {
    String benefit;
    PremiumMember(String name, String benefit) {
        super(name);
        this.benefit = benefit;
    }
    void printDetails() {
        System.out.println(name + " receives " + benefit);
    }
}
class MemberDemo {
    public static void main(String[] args) {
        PremiumMember member = new PremiumMember("Ari", "priority support");
        member.printDetails();
    }
}
```

| [Previous: Customize Behavior with Polymorphism](076-customize-behavior-with-polymorphism.md) | [All chapters](../README.md) | [Next: Group Related Types with Nested Classes](078-group-related-types-with-nested-classes.md) |
| --- | :---: | ---: |
## References

- [super keyword](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
