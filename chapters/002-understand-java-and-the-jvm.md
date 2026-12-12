| [Previous: Start the Java Learning Journey](001-start-the-java-learning-journey.md) | [All chapters](../README.md) | [Next: Install Java and Run Your First Program](003-install-java-and-run-your-first-program.md) |
| --- | :---: | ---: |

# 002 - Understand Java and the JVM

**Course section:** Java foundations  
**Prerequisites:** Chapter 001 - Start the Java Learning Journey  
**Core idea:** Java source is compiled into bytecode, and a Java Virtual Machine runs that bytecode on a particular operating system and processor.

## Java is a programming language

A programming language gives you a way to describe operations such as displaying a message, storing a value, or choosing what to do next. Java is statically typed: a variable's declared type helps the compiler check which values and operations are allowed.

~~~java
int seats = 24;
String className = "Java Basics";
~~~

`seats` stores an integer and `className` stores text. Later lessons will explain these types in detail.

## Source code becomes bytecode

The Java compiler, `javac`, reads `.java` source and produces bytecode in `.class` files. Bytecode is designed for a JVM rather than being a direct set of instructions for one specific processor.

~~~text
Main.java  -- javac -->  Main.class  -- JVM -->  program behavior
~~~

This separation helps Java programs run on different systems when a compatible JVM is available. It does not guarantee that every program behaves identically everywhere: operating system features, file paths, native libraries, and runtime versions can matter.

## Know the tool names

- **JDK:** Java Development Kit. It provides development tools, including the compiler and runtime tools.
- **JVM:** Java Virtual Machine. It loads and executes Java bytecode.
- **Bytecode:** Compiled instructions stored in class files.
- **JRE:** A term historically used for a runtime package. Modern JDK distributions commonly bundle the runtime components needed to run Java programs.

For learning and development, install a JDK. You do not need to separately install a compiler called Java.

## Java is not JavaScript

Java and JavaScript are different programming languages with different syntax, ecosystems, and runtimes. Their similar names do not mean that one is a version of the other.

## A small Java example

~~~java
public class Main {
    public static void main(String[] args) {
        String course = "Java";
        System.out.println("Welcome to " + course);
    }
}
~~~

The compiler checks the source. When the program runs, the JVM executes the compiled class and the console displays `Welcome to Java`.

## Solved review questions

1. **What does `javac` produce from Java source?** Java bytecode stored in class files.
2. **What runs Java bytecode?** A Java Virtual Machine.
3. **What should a beginner install to compile programs?** A JDK.
4. **Are Java and JavaScript the same language?** No.

## Solved exercises

1. **Match each term: JDK, JVM, bytecode.** JDK is the development kit, JVM executes bytecode, and bytecode is the compiler output stored in class files.
2. **Why can one Java class file run on more than one operating system?** Each system can provide a compatible JVM that understands Java bytecode.
3. **Will Java always behave identically on every system?** No. File systems, native integrations, configuration, and runtime differences can affect behavior.

## Solved coding challenge

Create a program with an integer and a text variable, then print both in one sentence.

~~~java
public class Main {
    public static void main(String[] args) {
        int chapter = 2;
        String topic = "the JVM";
        System.out.println("Chapter " + chapter + " introduces " + topic + ".");
    }
}
~~~

Expected output:

~~~text
Chapter 2 introduces the JVM.
~~~

| [Previous: Start the Java Learning Journey](001-start-the-java-learning-journey.md) | [All chapters](../README.md) | [Next: Install Java and Run Your First Program](003-install-java-and-run-your-first-program.md) |
| --- | :---: | ---: |
## References

- [The Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/)
