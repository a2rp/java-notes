# 063 - Solve Problems with Recursion

**Course section:** Methods and scope  
**Prerequisites:** Chapter 062 - Understand Variable Scope  
**Core idea:** Write reusable methods, understand where names are visible, and recognize when a problem can be broken into smaller calls.

| [Previous: Understand Variable Scope](062-understand-variable-scope.md) | [All chapters](../README.md) |
| --- | :---: |

## 1. A method can call itself

Recursion happens when a method solves a problem by calling itself with a smaller version of that problem.

```java
static void countDown(int number) {
    if (number == 0) {
        System.out.println("Go!");
    } else {
        System.out.println(number);
        countDown(number - 1);
    }
}
```

Calling `countDown(3)` prints 3, 2, 1, then Go.

## 2. Every recursive method needs a base case

The base case stops recursion. Without a reachable base case, calls continue until the program exhausts its call stack and throws `StackOverflowError`.

## 3. Make each call move toward the base case

The recursive step should make the remaining problem smaller or simpler.

```java
static int sumTo(int number) {
    if (number <= 0) {
        return 0;
    }
    return number + sumTo(number - 1);
}
```

For `sumTo(4)`, the calculation becomes 4 + 3 + 2 + 1 + 0.

## 4. Recursion and loops

Some problems are naturally recursive, such as traversing tree-shaped data. A loop is often simpler and uses less call-stack space for a straightforward count or sum.

### Solved review questions

1. What is recursion? **Answer:** A method calling itself to solve a smaller instance of a problem.
2. What stops recursive calls? **Answer:** A base case.
3. What can happen if recursion never reaches its base case? **Answer:** The call stack can overflow.

### Solved exercises

1. What does `sumTo(3)` return? **Solution:** 6.
2. What is the base case for a factorial method? **Solution:** `factorial(0)` returns 1.
3. For `countDown(5)`, what does each recursive call do? **Solution:** Passes a number one smaller.

### Solved coding challenge

Write a recursive method that calculates a non-negative integer's factorial and demonstrate it.

```java
class FactorialDemo {
    static long factorial(int number) {
        if (number < 0) {
            throw new IllegalArgumentException("Number must be non-negative");
        }
        if (number <= 1) {
            return 1;
        }
        return number * factorial(number - 1);
    }

    public static void main(String[] args) {
        System.out.println("5! = " + factorial(5));
    }
}
```

For the sample, the result is 120. This simple implementation is intended for small inputs; large values can overflow the `long` range, and deep recursion can exhaust the call stack.

| [Previous: Understand Variable Scope](062-understand-variable-scope.md) | [All chapters](../README.md) |
| --- | :---: |
## References

- [Recursion and methods](https://dev.java/learn/classes-objects/)
