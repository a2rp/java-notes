# 017 - Represent True and False with Booleans

**Course section:** Java data types and operators  
**Prerequisites:** Chapter 016 - Store Whole and Decimal Numbers  
**Core idea:** Represent True and False with Booleans builds on the previous lesson with practical Java examples.

| [Previous: Store Whole and Decimal Numbers](016-store-whole-and-decimal-numbers.md) | [All chapters](../README.md) | [Next: Store Characters with char](018-store-characters-with-char.md) |
| --- | :---: | ---: |

## 1. The boolean type

A `boolean` stores only `true` or `false`. These values are lowercase Java keywords.

```java
boolean hasTicket = true;
boolean isLibraryClosed = false;
System.out.println(hasTicket);
```

Java does not treat numbers or strings as truthy or falsy. An `if` condition must be a boolean expression.

## 2. Comparisons produce booleans

Operators such as `<`, `>`, `<=`, `>=`, `==`, and `!=` produce a boolean result.

```java
int seatsAvailable = 4;
boolean canJoin = seatsAvailable > 0;
System.out.println(canJoin); // true
```

Use a comparison directly as a condition when that is clearer:

```java
if (seatsAvailable > 0) {
    System.out.println("A seat is available");
}
```

## 3. Combine boolean expressions

Use `&&` for AND, `||` for OR, and `!` for NOT.

```java
int age = 20;
boolean hasConsent = true;
boolean mayRegister = age >= 18 && hasConsent;
System.out.println(mayRegister);
```

Choose clear names such as `mayRegister` or `isReady` instead of a vague name like `flag`.

## 4. Use boolean values in decisions

A boolean variable can go directly in an `if`. Writing `if (isReady == true)` works but is longer than `if (isReady)`.

```java
boolean isReady = true;
if (isReady) {
    System.out.println("Starting");
}
if (!isReady) {
    System.out.println("Waiting");
}
```

### Solved review questions

1. How many values can a boolean store? **Answer:** Two, `true` and `false`.
2. Does Java allow `if (1)`? **Answer:** No. An if condition must be boolean.
3. What does `!` do? **Answer:** It reverses a boolean value.

### Solved exercises

1. Create a variable for whether the user is signed in. **Solution:** `boolean isSignedIn = false;`
2. Test whether a temperature is below freezing. **Solution:** `boolean belowFreezing = temperature < 0;`
3. Require items in a cart and enabled checkout. **Solution:** `boolean canCheckout = itemCount > 0 && checkoutEnabled;`

### Solved coding challenge

Determine whether a learner can access a lesson that requires enrollment and an active account.

```java
class LessonAccess {
    public static void main(String[] args) {
        boolean isEnrolled = true;
        boolean accountActive = true;
        boolean canAccessLesson = isEnrolled && accountActive;

        System.out.println("Lesson access: " + canAccessLesson);
    }
}
```

| [Previous: Store Whole and Decimal Numbers](016-store-whole-and-decimal-numbers.md) | [All chapters](../README.md) | [Next: Store Characters with char](018-store-characters-with-char.md) |
| --- | :---: | ---: |
## References

- [Primitive types: boolean](https://dev.java/learn/language/constructs/basics/primitive-types/)
