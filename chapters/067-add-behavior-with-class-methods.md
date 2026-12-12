# 067 - Add Behavior with Class Methods

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 066 - Store Object State in Fields  
**Core idea:** Add Behavior with Class Methods helps model related state and behavior with Java classes.

| [Previous: Store Object State in Fields](066-store-object-state-in-fields.md) | [All chapters](../README.md) | [Next: Practice Designing a Class](068-practice-designing-a-class.md) |
| --- | :---: | ---: |

## 1. Methods describe object behavior

A method inside a class can read or update that object's fields. An instance method is called on an object.

```java
class Counter {
    int value;

    void increment() {
        value++;
    }
}
```

## 2. Call an instance method

Use a reference and dot notation to call an instance method.

```java
Counter counter = new Counter();
counter.increment();
counter.increment();
System.out.println(counter.value); // 2
```

Each Counter object has its own value.

## 3. Methods can accept inputs and return results

Class methods can use parameters and return values, just like the methods learned earlier.

```java
class Rectangle {
    int width;
    int height;

    int area() {
        return width * height;
    }
}
```

## 4. Instance methods and static methods

An instance method works with a particular object. A static method belongs to the class and is commonly called with the class name. Use instance methods for behavior that depends on object state.

### Solved review questions

1. How do you call an instance method? **Answer:** Through an object reference and dot notation.
2. Does each instance method operate on a particular object? **Answer:** Yes.
3. What is a common use for static methods? **Answer:** Operations that do not depend on one particular object's state.

### Solved exercises

1. Add a `turnOff` method that sets `isOn` to false. **Solution:** `void turnOff() { isOn = false; }`.
2. Call a method named `printStatus` on `device`. **Solution:** `device.printStatus();`.
3. Return a rectangle's area. **Solution:** `int area() { return width * height; }`.

### Solved coding challenge

Create a `Wallet` whose instance method adds money to its balance and whose other method prints the balance.

```java
class Wallet {
    double balance;

    void add(double amount) {
        balance += amount;
    }

    void printBalance() {
        System.out.println("Balance: $" + balance);
    }
}

class WalletDemo {
    public static void main(String[] args) {
        Wallet wallet = new Wallet();
        wallet.add(20.00);
        wallet.add(7.50);
        wallet.printBalance();
    }
}
```

| [Previous: Store Object State in Fields](066-store-object-state-in-fields.md) | [All chapters](../README.md) | [Next: Practice Designing a Class](068-practice-designing-a-class.md) |
| --- | :---: | ---: |
## References

- [Methods](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
