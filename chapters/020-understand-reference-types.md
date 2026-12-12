# 020 - Understand Reference Types

**Course section:** Java data types and operators  
**Prerequisites:** Chapter 019 - Choose Types for Real Values  
**Core idea:** Learn the Java type concept through small, practical examples.

| [Previous: Choose Types for Real Values](019-choose-types-for-real-values.md) | [All chapters](../README.md) | [Next: Infer Local Variable Types with var](021-infer-local-variable-types-with-var.md) |
| --- | :---: | ---: |

## 1. Values and references

Primitive variables hold primitive values. A reference variable holds a reference to an object. `String`, arrays, and class instances are reference types.

```java
int score = 85;              // primitive value
String learner = "Sam";      // reference to a String object
int[] scores = {85, 92, 78}; // reference to an array
```

A reference can be `null`, which means it currently refers to no object. Attempting to use a method through a null reference causes a `NullPointerException`.

## 2. Objects and fields

Classes define the fields and methods an object can have. The `new` keyword creates an object for a class.

```java
class Badge {
    String label;
    int level;
}

class BadgeExample {
    public static void main(String[] args) {
        Badge badge = new Badge();
        badge.label = "Helper";
        badge.level = 2;
        System.out.println(badge.label);
    }
}
```

Object fields receive default values if not assigned: numeric fields become zero, boolean fields become false, and reference fields become null.

## 3. Assignment copies the reference

Assigning one reference variable to another copies the reference, not the object. Both variables can then refer to the same object.

```java
int[] first = {2, 4, 6};
int[] second = first;
second[0] = 9;
System.out.println(first[0]); // 9
```

This differs from primitive assignment, which copies the primitive value.

## 4. Compare object contents appropriately

For strings, `equals` compares text contents. The `==` operator compares whether references point to the same object.

```java
String one = new String("Java");
String two = new String("Java");
System.out.println(one.equals(two)); // true
System.out.println(one == two);      // usually false here
```

### Solved review questions

1. Is `String` primitive? **Answer:** No, it is a reference type.
2. What does `null` represent? **Answer:** A reference that points to no object.
3. What does assigning an array variable to another variable copy? **Answer:** The reference to the array.

### Solved exercises

1. Declare a reference to a string containing `"Welcome"`. **Solution:** `String message = "Welcome";`
2. Create an array of three scores. **Solution:** `int[] scores = {70, 80, 90};`
3. Compare text by content. **Solution:** `firstName.equals(secondName)`

### Solved coding challenge

Create a simple profile object and print its fields.

```java
class Profile {
    String displayName;
    int points;
}

class ProfileDemo {
    public static void main(String[] args) {
        Profile profile = new Profile();
        profile.displayName = "Jordan";
        profile.points = 120;
        System.out.println(profile.displayName + " has " + profile.points + " points.");
    }
}
```

| [Previous: Choose Types for Real Values](019-choose-types-for-real-values.md) | [All chapters](../README.md) | [Next: Infer Local Variable Types with var](021-infer-local-variable-types-with-var.md) |
| --- | :---: | ---: |
## References

- [Java objects and classes](https://dev.java/learn/classes-objects/)
