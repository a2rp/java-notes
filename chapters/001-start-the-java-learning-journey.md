| [All chapters](../README.md) | [Next: Understand Java and the JVM](002-understand-java-and-the-jvm.md) |
| :--- | ---: |

# 001 - Start the Java Learning Journey

**Course section:** Java foundations  
**Prerequisites:** None. Curiosity and a text editor are enough to begin.  
**Core idea:** Java lets you describe instructions in source code, compile that code, and run it on a Java runtime.

## What Java is

Java is a general-purpose programming language used to build backend services, desktop tools, Android applications, and other software. A Java program is made from instructions and data. You write those instructions in `.java` source files.

Java code is commonly organized into classes. As you learn more, classes will help you group data and behavior into understandable units. You do not need to know object-oriented programming before writing your first small program.

## How a Java program runs

For a traditional Java program, the basic path is:

1. Write source code in a file such as `Main.java`.
2. The Java compiler checks it and produces bytecode in a `.class` file.
3. The Java Virtual Machine (JVM) runs that bytecode.

The Java Development Kit (JDK) includes the tools to compile and run programs. A code editor helps you write files, but the compiler is what checks Java syntax.

## Your first tiny program

~~~java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
~~~

The class name is `Main`, so save this version in a file named `Main.java`. The `main` method is the starting point for this simple application. `System.out.println` displays a line of text.

Expected output:

~~~text
Hello, Java!
~~~

Do not worry about understanding every keyword yet. The next chapters will explain the setup, structure, statements, output, comments, and variables piece by piece.

## Follow the course in order

This opening section moves through a small complete program:

1. Understand Java and the JVM.
2. Install the tools and run a program.
3. Read the syntax and program structure.
4. Follow statements and code blocks.
5. Display text and numbers.
6. Add comments.
7. Create, name, display, and update variables.
8. Use `final` when a value should not be reassigned.
9. Combine variables in practical calculations.

The next chapters introduce new ideas gradually. Type each example, run it, and change one detail to see what happens.

## Solved review questions

1. **What is Java source code?** Human-readable instructions written in `.java` files.
2. **What does the JVM do?** It runs Java bytecode.
3. **What toolset includes the Java compiler?** The JDK.
4. **Where does a basic Java application begin?** In its `main` method.

## Solved exercises

1. **Name two kinds of software that can be written in Java.** A web service and a desktop application.
2. **What is the correct filename for `public class Main`?** `Main.java`.
3. **Put these in order: JVM runs bytecode, write source, compile source.** Write source, compile source, then the JVM runs bytecode.

## Solved coding challenge

Write a program that prints a greeting and a second line describing what you are learning.

~~~java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, learner!");
        System.out.println("I am learning Java one idea at a time.");
    }
}
~~~

Expected output:

~~~text
Hello, learner!
I am learning Java one idea at a time.
~~~

| [All chapters](../README.md) | [Next: Understand Java and the JVM](002-understand-java-and-the-jvm.md) |
| :--- | ---: |
## References

- [Dev.java learning tutorials](https://dev.java/learn/)
