# 072 - Use Non-Access Modifiers

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 071 - Control Access with Access Modifiers  
**Core idea:** Use Non-Access Modifiers helps organize Java types and control how objects are created or used.

| [Previous: Control Access with Access Modifiers](071-control-access-with-access-modifiers.md) | [All chapters](../README.md) | [Next: Protect Object State with Encapsulation](073-protect-object-state-with-encapsulation.md) |
| --- | :---: | ---: |

## 1. Access and non-access modifiers differ

Access modifiers control where a member can be used. Non-access modifiers add other behavior, such as making a member belong to a class or preventing reassignment.

## 2. static belongs to the class

A static field is shared by the class rather than stored separately in every instance. A static method can be called with the class name and cannot directly use instance fields.

```java
class Visit {
    static int totalVisits;

    Visit() {
        totalVisits++;
    }
}
```

## 3. final restricts changes

A final variable can be assigned once. A final method cannot be overridden, and a final class cannot be subclassed.

```java
class Settings {
    static final int MAX_RETRIES = 3;
}
```

A final reference cannot point to a different object after assignment, but the referenced object's contents may still be mutable.

## 4. abstract marks incomplete behavior

An abstract class cannot be instantiated directly. An abstract method declares behavior that a concrete subclass must implement.

```java
abstract class Appliance {
    abstract void turnOn();
}
```

## 5. Other modifiers have focused roles

`synchronized` controls concurrent access through a monitor. `transient` marks a field to be skipped by default Java serialization. Learn these when working with threads or serialization.

### Solved review questions

1. Does static state belong to each instance? **Answer:** No, it belongs to the class.
2. Can a final local variable be reassigned after initialization? **Answer:** No.
3. Can an abstract class be instantiated directly? **Answer:** No.

### Solved exercises

1. Declare a constant for 60 seconds per minute. **Solution:** `static final int SECONDS_PER_MINUTE = 60;`
2. Which keyword makes a class non-instantiable as an abstract base? **Answer:** `abstract`.
3. Which modifier is associated with a class-level shared counter? **Answer:** `static`.

### Solved coding challenge

Track the number of created `Badge` objects with a static counter and give each badge a final serial number.

```java
class Badge {
    private static int nextSerial = 1;
    private final int serial;

    Badge() {
        serial = nextSerial++;
    }

    int getSerial() {
        return serial;
    }

    static int getCreatedCount() {
        return nextSerial - 1;
    }
}

class BadgeDemo {
    public static void main(String[] args) {
        Badge first = new Badge();
        Badge second = new Badge();
        System.out.println(first.getSerial());
        System.out.println(second.getSerial());
        System.out.println("Created: " + Badge.getCreatedCount());
    }
}
```

| [Previous: Control Access with Access Modifiers](071-control-access-with-access-modifiers.md) | [All chapters](../README.md) | [Next: Protect Object State with Encapsulation](073-protect-object-state-with-encapsulation.md) |
| --- | :---: | ---: |
## References

- [Class modifiers](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
