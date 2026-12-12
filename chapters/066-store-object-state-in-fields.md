# 066 - Store Object State in Fields

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 065 - Create Classes and Objects  
**Core idea:** Store Object State in Fields helps model related state and behavior with Java classes.

| [Previous: Create Classes and Objects](065-create-classes-and-objects.md) | [All chapters](../README.md) | [Next: Add Behavior with Class Methods](067-add-behavior-with-class-methods.md) |
| --- | :---: | ---: |

## 1. Fields belong to objects

A field is a variable declared in a class body, outside its methods. A non-static field belongs to each object instance.

```java
class GameCharacter {
    String name;
    int energy;
}
```

## 2. Set and read field values

Use dot notation to set or read a field.

```java
GameCharacter hero = new GameCharacter();
hero.name = "Mira";
hero.energy = 80;
System.out.println(hero.name + " has " + hero.energy + " energy.");
```

## 3. Each instance has its own state

Changing one object's fields does not change another object's fields.

```java
GameCharacter hero = new GameCharacter();
GameCharacter guide = new GameCharacter();
hero.energy = 80;
guide.energy = 40;
```

## 4. Default field values

Fields receive default values when an object is created: numeric primitives are zero, booleans are false, and reference fields are null. Good constructors will establish useful object state; constructors are covered next.

### Solved review questions

1. Where is a field declared? **Answer:** In the class body, outside methods.
2. Does each instance have its own non-static field? **Answer:** Yes.
3. What is the default value of a reference field? **Answer:** null.

### Solved exercises

1. Add a `double price` field to `Product`. **Solution:** Declare `double price;` in the class.
2. Set an object's `quantity` to 5. **Solution:** `product.quantity = 5;`.
3. What is a new object's int field before assignment? **Answer:** 0.

### Solved coding challenge

Represent two plants with separate names and watering needs, then display each.

```java
class Plant {
    String name;
    int daysUntilWater;
}

class PlantShelf {
    public static void main(String[] args) {
        Plant fern = new Plant();
        Plant cactus = new Plant();
        fern.name = "Fern";
        fern.daysUntilWater = 2;
        cactus.name = "Cactus";
        cactus.daysUntilWater = 10;

        System.out.println(fern.name + ": water in " + fern.daysUntilWater + " days");
        System.out.println(cactus.name + ": water in " + cactus.daysUntilWater + " days");
    }
}
```

| [Previous: Create Classes and Objects](065-create-classes-and-objects.md) | [All chapters](../README.md) | [Next: Add Behavior with Class Methods](067-add-behavior-with-class-methods.md) |
| --- | :---: | ---: |
## References

- [Fields](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
