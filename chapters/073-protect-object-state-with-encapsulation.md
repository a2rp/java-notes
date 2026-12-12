# 073 - Protect Object State with Encapsulation

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 072 - Use Non-Access Modifiers  
**Core idea:** Protect Object State with Encapsulation helps organize Java types and control how objects are created or used.

| [Previous: Use Non-Access Modifiers](072-use-non-access-modifiers.md) | [All chapters](../README.md) | [Next: Organize Classes with Packages](074-organize-classes-with-packages.md) |
| --- | :---: | ---: |

## 1. Keep fields private

Encapsulation means keeping an object's internal state behind a clear public interface. Start by making fields private.

```java
class Thermostat {
    private double temperature;
}
```

Other code cannot assign directly to this field.

## 2. Expose intentional operations

Use methods to read or update state. A setter can validate values before storing them.

```java
class Thermostat {
    private double temperature;

    public double getTemperature() {
        return temperature;
    }

    public void setTemperature(double value) {
        if (value >= -50 && value <= 60) {
            temperature = value;
        }
    }
}
```

## 3. Prefer meaningful methods when they protect a rule

Not every field needs a setter. A method such as `increaseTemperature` may express allowed behavior better than a generic setter.

## 4. Encapsulation supports change

Callers depend on the public methods, not on the private storage details. The class can later change its implementation while keeping its contract stable.

### Solved review questions

1. What is a common first step in encapsulation? **Answer:** Make fields private.
2. Why validate in a setter? **Answer:** To prevent invalid state from entering the object.
3. Does every private field require a public setter? **Answer:** No.

### Solved exercises

1. Make a `balance` field private. **Solution:** `private double balance;`.
2. Reject a negative quantity in a setter. **Solution:** Assign only when `value >= 0`.
3. Why expose methods instead of public fields? **Answer:** Methods can enforce rules and hide implementation details.

### Solved coding challenge

Create an encapsulated `VolumeControl` that only accepts levels from 0 through 10.

```java
class VolumeControl {
    private int level;

    public int getLevel() {
        return level;
    }

    public void setLevel(int requestedLevel) {
        if (requestedLevel >= 0 && requestedLevel <= 10) {
            level = requestedLevel;
        }
    }
}

class VolumeDemo {
    public static void main(String[] args) {
        VolumeControl volume = new VolumeControl();
        volume.setLevel(7);
        volume.setLevel(15);
        System.out.println("Volume: " + volume.getLevel());
    }
}
```

| [Previous: Use Non-Access Modifiers](072-use-non-access-modifiers.md) | [All chapters](../README.md) | [Next: Organize Classes with Packages](074-organize-classes-with-packages.md) |
| --- | :---: | ---: |
## References

- [Encapsulation](https://dev.java/learn/classes-objects/)
