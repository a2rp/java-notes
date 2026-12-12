| [Previous: Install Java and Run Your First Program](003-install-java-and-run-your-first-program.md) | [All chapters](../README.md) | [Next: Follow Statements and Code Blocks](005-follow-statements-and-code-blocks.md) |
| --- | :---: | ---: |

# 004 - Read the Shape of a Java Program

**Course section:** Java foundations  
**Prerequisites:** Chapter 003 - Install Java and Run Your First Program  
**Core idea:** A small Java application uses a class containing a `main` method, and braces show where each block begins and ends.

## Start with a class

~~~java
public class Main {
    // The class body goes here.
}
~~~

`class` declares a class. `Main` is its name. When a top-level class is declared `public`, the source filename must match the class name, including uppercase and lowercase letters.

## Find the program entry point

~~~java
public class Main {
    public static void main(String[] args) {
        System.out.println("The program starts here.");
    }
}
~~~

For the simple console programs in this course, the JVM starts by calling `main`. The method header has required Java syntax. `String[] args` can receive command-line text, which will be studied later. For now, learn the complete line as the entry-point declaration.

## Read braces from the outside inward

The outer `{ }` enclose the class body. The inner `{ }` enclose the method body. Statements inside `main` run when the program starts.

~~~java
public class Main {                 // begin class
    public static void main(String[] args) { // begin method
        System.out.println("Hi");   // method statement
    }                               // end method
}                                   // end class
~~~

Indentation does not change Java's meaning, but consistent indentation makes nested code easier to read and helps you see which brace closes which block.

## Java is case-sensitive

Names must use the same capitalization everywhere:

~~~java
public class Main {
    public static void main(String[] args) {
        System.out.println("Correct capitalization");
    }
}
~~~

`Main`, `main`, and `MAIN` are different identifiers. The standard entry point uses lowercase `main`.

## A second class name example

If you name the public class `Greeting`, save the file as `Greeting.java`:

~~~java
public class Greeting {
    public static void main(String[] args) {
        System.out.println("A matching class and file name.");
    }
}
~~~

## Solved review questions

1. **What keyword declares a class?** `class`.
2. **Where does a basic Java application begin?** In the `main` method.
3. **What do braces enclose?** A block such as a class body or method body.
4. **Must a public class match its source filename?** Yes, for a top-level public class such as the examples here.

## Solved exercises

1. **How many code blocks are in the basic `Main` example?** Two: the class block and the `main` method block.
2. **Is `public static void Main(String[] args)` the standard entry point?** No. Java's conventional method name is lowercase `main`.
3. **What filename matches `public class Greeting`?** `Greeting.java`.

## Solved coding challenge

Write a class named `Profile` with a valid `main` method that prints a two-line message.

~~~java
public class Profile {
    public static void main(String[] args) {
        System.out.println("Program: Profile");
        System.out.println("Entry point: main");
    }
}
~~~

Save the source as `Profile.java`. The public class and filename match, and both code blocks close correctly.

| [Previous: Install Java and Run Your First Program](003-install-java-and-run-your-first-program.md) | [All chapters](../README.md) | [Next: Follow Statements and Code Blocks](005-follow-statements-and-code-blocks.md) |
| --- | :---: | ---: |
## References

- [Your first Java code](https://dev.java/learn/first-steps/)
