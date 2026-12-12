# 080 - Define Capabilities with Interfaces

**Course section:** Inheritance and abstraction  
**Prerequisites:** Chapter 079 - Share a Contract with Abstract Classes  
**Core idea:** Understand shared contracts and relationships between Java types and objects.

| [Previous: Share a Contract with Abstract Classes](079-share-a-contract-with-abstract-classes.md) | [All chapters](../README.md) | [Next: Create One-Off Behavior with Anonymous Classes](081-create-one-off-behavior-with-anonymous-classes.md) |
| --- | :---: | ---: |

## 1. An interface defines a contract

An interface describes behavior that implementing classes agree to provide. A class uses `implements`.

```java
interface Printable {
    void print();
}
class Report implements Printable {
    @Override
    public void print() {
        System.out.println("Report contents");
    }
}
```

An implementing method must be public because interface methods are public.

## 2. A class can implement multiple interfaces

A class can extend one class and implement multiple interfaces.

```java
interface Saveable {
    void save();
}
interface Shareable {
    void share();
}
class Document implements Saveable, Shareable {
    public void save() { System.out.println("Saved"); }
    public void share() { System.out.println("Shared"); }
}
```

## 3. Use interface references

An interface reference can point to any object whose class implements that interface. This allows code to depend on a capability rather than one concrete class.

```java
Printable item = new Report();
item.print();
```

## 4. Interface features

Interfaces can declare abstract methods and constants. Modern Java also supports default and static methods in interfaces. Learn those after basic contracts are comfortable.

### Solved review questions

1. Which keyword connects a class to an interface? **Answer:** `implements`.
2. Can a class implement more than one interface? **Answer:** Yes.
3. What access level must an implementation method use for a public interface method? **Answer:** public.

### Solved exercises

1. Create a `Playable` interface with `play()`. **Solution:** `interface Playable { void play(); }`.
2. Can an interface reference point to a class implementing it? **Answer:** Yes.
3. Which is better for a shared capability across unrelated classes, interface or superclass? **Answer:** An interface.

### Solved coding challenge

Create a `Chargeable` interface and implement it for two devices.

```java
interface Chargeable {
    void charge();
}
class Phone implements Chargeable {
    public void charge() {
        System.out.println("Phone charging");
    }
}
class Headphones implements Chargeable {
    public void charge() {
        System.out.println("Headphones charging");
    }
}
class ChargeDemo {
    public static void main(String[] args) {
        Chargeable[] devices = {new Phone(), new Headphones()};
        for (Chargeable device : devices) {
            device.charge();
        }
    }
}
```

| [Previous: Share a Contract with Abstract Classes](079-share-a-contract-with-abstract-classes.md) | [All chapters](../README.md) | [Next: Create One-Off Behavior with Anonymous Classes](081-create-one-off-behavior-with-anonymous-classes.md) |
| --- | :---: | ---: |
## References

- [Interfaces](https://dev.java/learn/interfaces/)
