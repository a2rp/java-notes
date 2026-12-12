# 095 - Plan Small Java Projects

**Course section:** Section 15 - Errors, debugging, and problem solving

**Prerequisites:** Chapter 094-test-programs-with-cases - Test Programs with Cases

**Core idea:** Turn a small idea into a runnable program by defining its purpose, dividing responsibilities, and planning a simple folder structure.

| [Previous: Test Programs with Cases](094-test-programs-with-cases.md) | [All chapters](../README.md) | [Next: Write Text to Files](098-write-text-to-files.md) |
| --- | :---: | ---: |

## Define a small, finished goal

Choose one outcome a beginner can complete, such as a unit converter or reading list. Write down who uses it, what input it accepts, and what result it produces. Keep a first version narrow and list optional features separately.

## Separate responsibilities

A small program can start with one `Main` class, then grow into classes with clear jobs. For example, a `Task` can hold task data, a `TaskList` can manage tasks, and `Main` can coordinate console interaction. Avoid splitting every line into a new class.

## Organize and run the project

A conventional source tree keeps source files under `src` and package directories match package names. For a package named `app`, `Main.java` belongs in `src/app/`. Compile from the project root with `javac -d out src/app/Main.java` and run with `java -cp out app.Main`.

A useful project README explains its purpose, JDK requirement, compile/run commands, and example behavior.

## Solved review questions

1. **What makes a beginner project scope manageable?**

   It has one clear core outcome and postpones optional features.

2. **Where should `package app; public class Main` be stored in a simple source tree?**

   In `src/app/Main.java`.

3. **What should a project README include?**

   Purpose, required JDK, how to compile and run, and a sample of what the program does.

## Solved exercises

1. **Plan a temperature converter's first version.**

   Input a Celsius value, convert using `fahrenheit = celsius * 9.0 / 5.0 + 32`, and display Fahrenheit.

2. **Which class should own the calculation in a simple budget tracker?**

   A focused calculator/service class or a clearly named method, separate from console prompting as the project grows.

3. **Name two optional features to defer in a first task-list app.**

   Saving to a database and user accounts.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class TemperatureProject {
    static double toFahrenheit(double celsius) {
        return celsius * 9.0 / 5.0 + 32.0;
    }

    public static void main(String[] args) {
        double inputCelsius = 20.0;
        System.out.println(inputCelsius + " C = " + toFahrenheit(inputCelsius) + " F");
    }
}
```

| [Previous: Test Programs with Cases](094-test-programs-with-cases.md) | [All chapters](../README.md) | [Next: Write Text to Files](098-write-text-to-files.md) |
| --- | :---: | ---: |
## References

- [Getting started with Java projects](https://dev.java/learn/)
