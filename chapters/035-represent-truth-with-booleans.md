# 035 - Represent Truth with Booleans

**Course section:** Text and numeric tools  
**Prerequisites:** Chapter 034 - Solve Number Problems with Math  
**Core idea:** Apply Java text and numeric tools to short, understandable problems.

| [Previous: Solve Number Problems with Math](034-solve-number-problems-with-math.md) | [All chapters](../README.md) | [Next: Model Decisions with Boolean Values](036-model-decisions-with-boolean-values.md) |
| --- | :---: | ---: |

## 1. Boolean values describe truth

A boolean represents a fact that is either true or false. Use a boolean variable when a value describes a state or result.

```java
boolean isLoggedIn = true;
boolean hasUnreadMessages = false;
```

## 2. Comparisons create boolean results

A comparison such as `score >= 60` evaluates to true or false and can be stored or used directly.

```java
int score = 72;
boolean passed = score >= 60;
System.out.println(passed);
```

## 3. Use a boolean as a condition

Java requires boolean expressions in `if` and loop conditions. It does not automatically convert numbers or strings into boolean values.

```java
if (passed) {
    System.out.println("Continue to the next lesson");
}
```

### Solved review questions

1. What two values can boolean hold? **Answer:** `true` and `false`.
2. What does `count > 0` produce? **Answer:** A boolean.
3. Can the number 1 be used as an if condition in Java? **Answer:** No.

### Solved exercises

1. Store whether a door is open. **Solution:** `boolean doorOpen = false;`
2. Store whether a score meets 80. **Solution:** `boolean earnedDistinction = score >= 80;`
3. Check a boolean named `isAvailable`. **Solution:** `if (isAvailable) { ... }`

### Solved coding challenge

Use comparisons to determine whether a learner passed and whether they earned a distinction.

```java
class ResultStatus {
    public static void main(String[] args) {
        int score = 86;
        boolean passed = score >= 50;
        boolean distinction = score >= 80;

        System.out.println("Passed: " + passed);
        System.out.println("Distinction: " + distinction);
    }
}
```

| [Previous: Solve Number Problems with Math](034-solve-number-problems-with-math.md) | [All chapters](../README.md) | [Next: Model Decisions with Boolean Values](036-model-decisions-with-boolean-values.md) |
| --- | :---: | ---: |
## References

- [Primitive types: boolean](https://dev.java/learn/language/constructs/basics/primitive-types/)
