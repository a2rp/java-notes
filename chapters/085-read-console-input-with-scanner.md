# 085 - Read Console Input with Scanner

**Course section:** Enums and useful Java APIs  
**Prerequisites:** Chapter 084 - Add Data to Enum Constants  
**Core idea:** Use Java's built-in types and APIs to represent choices, input, and dates safely.

| [Previous: Add Data to Enum Constants](084-add-data-to-enum-constants.md) | [All chapters](../README.md) | [Next: Work with Java Dates and Times](086-work-with-java-dates-and-times.md) |
| --- | :---: | ---: |

## 1. Create a Scanner for standard input

The `Scanner` class reads input from a source. To read keyboard input, construct it with `System.in` and import it from `java.util`.

```java
import java.util.Scanner;

class NamePrompt {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Your name: ");
        String name = input.nextLine();
        System.out.println("Hello, " + name);
    }
}
```

## 2. Read a whole line

`nextLine()` reads the rest of the current line, including spaces. This works well for names and sentences.

## 3. Read numeric input

Methods such as `nextInt()` and `nextDouble()` parse tokens. Invalid input can throw `InputMismatchException`.

```java
System.out.print("Age: ");
if (input.hasNextInt()) {
    int age = input.nextInt();
    System.out.println("Next year: " + (age + 1));
} else {
    System.out.println("Please enter a whole number");
}
```

## 4. Watch the nextInt and nextLine boundary

After `nextInt()`, the line ending remains unread. A following `nextLine()` may consume that remainder immediately. Consume it before reading the next full line.

```java
int count = input.nextInt();
input.nextLine(); // consume the remainder of the numeric line
String note = input.nextLine();
```

Closing a Scanner wrapping `System.in` also closes standard input. In a tiny standalone program that reads once, this is often acceptable at the end; shared applications should manage the input source deliberately.

### Solved review questions

1. Which import provides Scanner? **Answer:** `java.util.Scanner`.
2. Which method reads a full line? **Answer:** `nextLine()`.
3. Why might nextLine appear to skip after nextInt? **Answer:** The newline left by nextInt is consumed by nextLine.

### Solved exercises

1. Read a full name. **Solution:** Use `input.nextLine()`.
2. Check if the next token is an integer. **Solution:** `input.hasNextInt()`.
3. Which exception can invalid numeric Scanner input cause? **Answer:** `InputMismatchException`.

### Solved coding challenge

Ask for a learner's name and number of completed lessons, validate the integer input, and print a summary.

```java
import java.util.Scanner;

class LearnerPrompt {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.print("Name: ");
        String name = input.nextLine();

        System.out.print("Completed lessons: ");
        if (input.hasNextInt()) {
            int completed = input.nextInt();
            System.out.println(name + " completed " + completed + " lessons.");
        } else {
            System.out.println("Lesson count must be a whole number.");
        }
    }
}
```

| [Previous: Add Data to Enum Constants](084-add-data-to-enum-constants.md) | [All chapters](../README.md) | [Next: Work with Java Dates and Times](086-work-with-java-dates-and-times.md) |
| --- | :---: | ---: |
## References

- [Scanner API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Scanner.html)
