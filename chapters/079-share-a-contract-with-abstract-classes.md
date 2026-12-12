# 079 - Share a Contract with Abstract Classes

**Course section:** Inheritance and abstraction  
**Prerequisites:** Chapter 078 - Group Related Types with Nested Classes  
**Core idea:** Share common behavior while allowing types to customize their implementation.

| [Previous: Group Related Types with Nested Classes](078-group-related-types-with-nested-classes.md) | [All chapters](../README.md) | [Next: Define Capabilities with Interfaces](080-define-capabilities-with-interfaces.md) |
| --- | :---: | ---: |

## 1. Abstract classes cannot be instantiated

An abstract class is an incomplete base type. It may contain fields, constructors, concrete methods, and abstract methods.

```java
abstract class Payment {
    private final String reference;
    Payment(String reference) {
        this.reference = reference;
    }
    String getReference() {
        return reference;
    }
    abstract boolean process();
}
```

## 2. Subclasses complete abstract methods

A concrete subclass must implement inherited abstract methods.

```java
class CardPayment extends Payment {
    CardPayment(String reference) {
        super(reference);
    }
    @Override
    boolean process() {
        return true;
    }
}
```

## 3. Use a shared base when state or implementation is common

An abstract class is useful when related classes share fields or code and also need to provide specialized behavior. Java classes can extend only one class.

## 4. Abstract methods have no body

An abstract method declaration ends with a semicolon. A concrete class cannot leave required abstract methods unimplemented.

### Solved review questions

1. Can you create an abstract class directly with new? **Answer:** No.
2. Can an abstract class have a constructor? **Answer:** Yes, for initializing its subclasses.
3. What must a concrete subclass do with abstract methods? **Answer:** Implement them.

### Solved exercises

1. Declare an abstract `double area()` method. **Solution:** `abstract double area();`.
2. Can an abstract class contain a concrete helper method? **Answer:** Yes.
3. Which is useful when related classes share state and base implementation? **Answer:** An abstract class.

### Solved coding challenge

Create an abstract `Delivery` with a common destination and a method each subtype implements to estimate days.

```java
abstract class Delivery {
    protected final String destination;
    Delivery(String destination) {
        this.destination = destination;
    }
    abstract int estimatedDays();
    void printEstimate() {
        System.out.println(destination + ": " + estimatedDays() + " days");
    }
}
class ExpressDelivery extends Delivery {
    ExpressDelivery(String destination) {
        super(destination);
    }
    @Override int estimatedDays() {
        return 1;
    }
}
class DeliveryDemo {
    public static void main(String[] args) {
        Delivery delivery = new ExpressDelivery("North Depot");
        delivery.printEstimate();
    }
}
```

| [Previous: Group Related Types with Nested Classes](078-group-related-types-with-nested-classes.md) | [All chapters](../README.md) | [Next: Define Capabilities with Interfaces](080-define-capabilities-with-interfaces.md) |
| --- | :---: | ---: |
## References

- [Abstract classes](https://dev.java/learn/classes-objects/)
