# 057 - Organize Programs with Methods

**Course section:** Methods and scope  
**Prerequisites:** Chapter 056 - Organize Grid Data in Two-Dimensional Arrays  
**Core idea:** Organize reusable Java tasks and pass information into them clearly.

| [Previous: Organize Grid Data in Two-Dimensional Arrays](056-organize-grid-data-in-two-dimensional-arrays.md) | [All chapters](../README.md) | [Next: Solve Tasks by Planning Methods](058-solve-tasks-by-planning-methods.md) |
| --- | :---: | ---: |

## 1. What a method does

A method is a named block of code that performs a task. Methods help divide a program into smaller parts that are easier to call, read, and reuse.

```java
static void showWelcome() {
    System.out.println("Welcome to Java");
}
```

The example declares a method. It runs only when called.

## 2. Declare and call a method

A method declaration includes modifiers, a return type, a name, parentheses, and a body. Call a static method from `main` by using its name followed by parentheses.

```java
class WelcomeApp {
    static void showWelcome() {
        System.out.println("Welcome to Java");
    }

    public static void main(String[] args) {
        showWelcome();
        showWelcome();
    }
}
```

This prints the welcome message twice.

## 3. Understand static in beginner examples

The examples use `static` so the method can be called from the static `main` method without creating an object. Later, instance methods will be called on objects.

## 4. Give methods clear names

Use a verb or verb phrase that explains the action, such as `printReceipt`, `calculateArea`, or `findHighestScore`. Java method names use lower camel case.

### Solved review questions

1. What is a method? **Answer:** A named block of code that performs a task.
2. Does declaring a method run it? **Answer:** No, it must be called.
3. Why do these examples mark helper methods static? **Answer:** So they can be called from static main without creating an object.

### Solved exercises

1. Declare a static method named `showMenu` that prints "Menu". **Solution:** `static void showMenu() { System.out.println("Menu"); }`
2. Call `showMenu` twice. **Solution:** Put `showMenu();` on two separate lines.
3. Choose a clear name for a method that prints a final score. **Solution:** `printFinalScore`.

### Solved coding challenge

Create a program that calls three small methods to display a course welcome screen.

```java
class CourseWelcome {
    static void showTitle() {
        System.out.println("Java Practice");
    }

    static void showDivider() {
        System.out.println("----------------");
    }

    static void showMessage() {
        System.out.println("Build one idea at a time.");
    }

    public static void main(String[] args) {
        showTitle();
        showDivider();
        showMessage();
    }
}
```

| [Previous: Organize Grid Data in Two-Dimensional Arrays](056-organize-grid-data-in-two-dimensional-arrays.md) | [All chapters](../README.md) | [Next: Solve Tasks by Planning Methods](058-solve-tasks-by-planning-methods.md) |
| --- | :---: | ---: |
## References

- [Methods](https://dev.java/learn/classes-objects/)
