# 062 - Understand Variable Scope

**Course section:** Methods and scope  
**Prerequisites:** Chapter 061 - Overload Methods for Different Inputs  
**Core idea:** Write reusable methods, understand where names are visible, and recognize when a problem can be broken into smaller calls.

| [Previous: Overload Methods for Different Inputs](061-overload-methods-for-different-inputs.md) | [All chapters](../README.md) | [Next: Solve Problems with Recursion](063-solve-problems-with-recursion.md) |
| --- | :---: | ---: |

## 1. Scope limits where a name can be used

Scope is the part of the program where a declared variable or parameter is visible. A local variable is available only inside its method or block.

```java
static void showMessage() {
    String message = "Hello";
    System.out.println(message);
}
// message is not available here
```

## 2. Parameters are local to their method

A parameter behaves like a local variable created for that method call.

```java
static void printTwice(String text) {
    System.out.println(text);
    System.out.println(text);
}
```

Another method cannot refer to `text` unless it receives its own parameter.

## 3. Block scope

A variable declared inside braces is limited to that block.

```java
if (true) {
    int blockValue = 5;
    System.out.println(blockValue);
}
// blockValue cannot be used here
```

## 4. Fields and local variables

A field belongs to a class or object and can be accessed by its methods according to access rules. Local variables must be assigned before use. Avoid reusing a name that hides another variable because it makes code harder to follow.

```java
class Counter {
    int count; // field

    void addOne() {
        int increment = 1; // local
        count += increment;
    }
}
```

### Solved review questions

1. Where can a local variable be used? **Answer:** Within the method or block where it is declared.
2. Is a method parameter local to that method? **Answer:** Yes.
3. Are fields and local variables identical in scope? **Answer:** No. Fields belong to a class or object; locals belong to a method or block.

### Solved exercises

1. Can a variable inside an if block be used after its closing brace? **Answer:** No.
2. Where is a method parameter visible? **Answer:** In that method's body.
3. Choose a clear name for a local total in a cart method. **Solution:** `cartTotal`.

### Solved coding challenge

Use a field to track a counter and a local variable for the amount to add.

```java
class VisitCounter {
    int visits;

    void addVisits(int amount) {
        int safeAmount = Math.max(0, amount);
        visits += safeAmount;
    }

    public static void main(String[] args) {
        VisitCounter counter = new VisitCounter();
        counter.addVisits(3);
        counter.addVisits(2);
        System.out.println("Visits: " + counter.visits);
    }
}
```

| [Previous: Overload Methods for Different Inputs](061-overload-methods-for-different-inputs.md) | [All chapters](../README.md) | [Next: Solve Problems with Recursion](063-solve-problems-with-recursion.md) |
| --- | :---: | ---: |
## References

- [Scope of a declaration](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html)
