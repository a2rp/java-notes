# 083 - Use Enums for Fixed Choices

**Course section:** Java types and APIs  
**Prerequisites:** Chapter 082 - Visualize Classes and Object Relationships  
**Core idea:** Understand shared contracts and relationships between Java types and objects.

| [Previous: Visualize Classes and Object Relationships](082-visualize-classes-and-object-relationships.md) | [All chapters](../README.md) | [Next: Add Data to Enum Constants](084-add-data-to-enum-constants.md) |
| --- | :---: | ---: |

## 1. Define a fixed set of values

An enum defines a type whose values are a known set of named constants.

```java
enum Season {
    SPRING, SUMMER, AUTUMN, WINTER
}
```

Enum constant names are conventionally uppercase.

## 2. Declare and compare enum values

Use the enum type when declaring a variable. Enum values can be compared with `==`.

```java
Season current = Season.SUMMER;
if (current == Season.SUMMER) {
    System.out.println("Warm season");
}
```

## 3. Use enums in switch

A switch can handle the enum values. Within a switch on Season, use constant labels such as `case WINTER`.

```java
String advice = switch (current) {
    case SPRING -> "Carry a light layer";
    case SUMMER -> "Bring water";
    case AUTUMN -> "Enjoy cool walks";
    case WINTER -> "Wear a warm coat";
};
```

## 4. Useful enum methods

`values()` returns the declared constants in order. `valueOf("NAME")` finds a constant with the exact name and throws an exception if the name is invalid.

### Solved review questions

1. What does an enum represent? **Answer:** A fixed set of named values.
2. How can enum values be compared? **Answer:** With `==`.
3. What does `Season.values()` provide? **Answer:** An array of the declared constants.

### Solved exercises

1. Define an enum for order state with NEW, PACKED, SENT. **Solution:** Declare those constants inside `enum OrderState`.
2. Get the number of values in `Season`. **Solution:** `Season.values().length`.
3. Convert the text `"WINTER"` to a Season. **Solution:** `Season.valueOf("WINTER")`.

### Solved coding challenge

Print a short instruction for each delivery status using an enum and enhanced for loop.

```java
enum DeliveryStatus {
    PREPARING, IN_TRANSIT, DELIVERED
}

class DeliveryStatusDemo {
    public static void main(String[] args) {
        for (DeliveryStatus status : DeliveryStatus.values()) {
            System.out.println(status + ": " + instructionFor(status));
        }
    }

    static String instructionFor(DeliveryStatus status) {
        return switch (status) {
            case PREPARING -> "The parcel is being packed.";
            case IN_TRANSIT -> "Track the parcel.";
            case DELIVERED -> "Check the delivery location.";
        };
    }
}
```

| [Previous: Visualize Classes and Object Relationships](082-visualize-classes-and-object-relationships.md) | [All chapters](../README.md) | [Next: Add Data to Enum Constants](084-add-data-to-enum-constants.md) |
| --- | :---: | ---: |
## References

- [Enum types](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
