# 084 - Add Data to Enum Constants

**Course section:** Enums and useful Java APIs  
**Prerequisites:** Chapter 083 - Use Enums for Fixed Choices  
**Core idea:** Use Java's built-in types and APIs to represent choices, input, and dates safely.

| [Previous: Use Enums for Fixed Choices](083-use-enums-for-fixed-choices.md) | [All chapters](../README.md) | [Next: Read Console Input with Scanner](085-read-console-input-with-scanner.md) |
| --- | :---: | ---: |

## 1. Give each enum constant data

An enum can store fields and define methods. Each constant can pass values to the enum constructor.

```java
enum Priority {
    LOW(1), NORMAL(2), HIGH(3);

    private final int level;

    Priority(int level) {
        this.level = level;
    }

    int getLevel() {
        return level;
    }
}
```

## 2. Enum constructors are not called with new

Enum constructors are implicitly private. You cannot create arbitrary enum instances with `new`; Java creates the declared constants.

```java
System.out.println(Priority.HIGH.getLevel()); // 3
```

## 3. Use final fields for constant data

An enum constant's field is commonly final when its value is assigned during construction and should not change.

## 4. Add behavior when it belongs to the values

An enum method can derive a label or behavior from its stored data. Keep the enum focused on information shared by its constants.

### Solved review questions

1. How does an enum constant pass data to its constructor? **Answer:** With arguments in the constant declaration, such as `HIGH(3)`.
2. Can you call `new Priority(4)`? **Answer:** No.
3. What access is an enum constructor allowed to have? **Answer:** It is implicitly private and cannot be public or protected.

### Solved exercises

1. Add a code value to enum states. **Solution:** Declare constants with arguments and store the value in a field.
2. Read the level for `Priority.NORMAL`. **Solution:** `Priority.NORMAL.getLevel()`.
3. Why is an enum field often final? **Answer:** It represents fixed data for each constant.

### Solved coding challenge

Create a `Planet` enum with each planet's approximate distance from the sun in million kilometers, then print Earth's value.

```java
enum Planet {
    MERCURY(58),
    VENUS(108),
    EARTH(150),
    MARS(228);

    private final int distanceMillionKm;

    Planet(int distanceMillionKm) {
        this.distanceMillionKm = distanceMillionKm;
    }

    int getDistanceMillionKm() {
        return distanceMillionKm;
    }
}

class PlanetDemo {
    public static void main(String[] args) {
        System.out.println(Planet.EARTH.getDistanceMillionKm() + " million km");
    }
}
```

| [Previous: Use Enums for Fixed Choices](083-use-enums-for-fixed-choices.md) | [All chapters](../README.md) | [Next: Read Console Input with Scanner](085-read-console-input-with-scanner.md) |
| --- | :---: | ---: |
## References

- [Enum types and members](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
