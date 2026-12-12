# 061 - Overload Methods for Different Inputs

**Course section:** Methods and scope  
**Prerequisites:** Chapter 060 - Return Results from Methods  
**Core idea:** Write reusable methods, understand where names are visible, and recognize when a problem can be broken into smaller calls.

| [Previous: Return Results from Methods](060-return-results-from-methods.md) | [All chapters](../README.md) | [Next: Understand Variable Scope](062-understand-variable-scope.md) |
| --- | :---: | ---: |

## 1. Same name, different parameter list

Method overloading lets a class define methods with the same name but different parameter lists.

```java
static int area(int side) {
    return side * side;
}

static int area(int width, int height) {
    return width * height;
}
```

Java selects the overload based on the number, types, and order of arguments.

## 2. Return type alone is not enough

Two methods cannot be overloaded only by changing the return type. The parameter lists must differ.

```java
static int score() { return 10; }
// static double score() { return 10.0; } // Invalid duplicate signature
```

## 3. Use overloads for related actions

Overloads are useful when the same operation naturally supports different inputs. Keep the meaning consistent so callers can predict what each version does.

```java
static void printLabel(String label) {
    System.out.println(label);
}

static void printLabel(String label, int quantity) {
    System.out.println(label + " x " + quantity);
}
```

### Solved review questions

1. What must differ to overload a method? **Answer:** Its parameter list.
2. Can return type alone distinguish overloads? **Answer:** No.
3. How does Java choose among overloads? **Answer:** It matches the call's argument count, types, and order.

### Solved exercises

1. Overload `greet` for no name and for a name. **Solution:** Define `greet()` and `greet(String name)`.
2. Can `sum(int, int)` and `sum(double, double)` be overloads? **Answer:** Yes.
3. Can `getCount()` returning int and `getCount()` returning long coexist? **Answer:** No.

### Solved coding challenge

Create overloaded methods that calculate a rectangle or square area.

```java
class ShapeArea {
    static double area(double side) {
        return side * side;
    }

    static double area(double width, double height) {
        return width * height;
    }

    public static void main(String[] args) {
        System.out.println("Square: " + area(4.0));
        System.out.println("Rectangle: " + area(4.0, 7.0));
    }
}
```

| [Previous: Return Results from Methods](060-return-results-from-methods.md) | [All chapters](../README.md) | [Next: Understand Variable Scope](062-understand-variable-scope.md) |
| --- | :---: | ---: |
## References

- [Overloading](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html)
