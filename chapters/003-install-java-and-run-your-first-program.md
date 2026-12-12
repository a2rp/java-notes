| [Previous: Understand Java and the JVM](002-understand-java-and-the-jvm.md) | [All chapters](../README.md) | [Next: Read the Shape of a Java Program](004-read-the-shape-of-a-java-program.md) |
| --- | :---: | ---: |

# 003 - Install Java and Run Your First Program

**Course section:** Java foundations  
**Prerequisites:** Chapter 002 - Understand Java and the JVM  
**Core idea:** Install a JDK, save a class in a matching source file, compile it with `javac`, then run its class with `java`.

## Install a JDK

Choose a trusted JDK distribution for your operating system and install a current supported version. A JDK provides both `java` and `javac`. An IDE such as IntelliJ IDEA, Eclipse, or VS Code with Java support can make editing easier, but the command line helps you see what the tools do.

After installation, open a new terminal and check that both commands are available:

~~~text
java --version
javac --version
~~~

The exact version output depends on the JDK. If the terminal cannot find a command, the JDK may not be installed or its `bin` directory may not be on the system PATH. Open a new terminal after changing environment settings.

## Create a source file

Create a folder for practice. In it, create a plain text file named `Main.java` with this code:

~~~java
public class Main {
    public static void main(String[] args) {
        System.out.println("My first Java program is running.");
    }
}
~~~

The public class is named `Main`, so the source file is named `Main.java`. Java is case-sensitive: `Main.java` and `main.java` are different names on many systems.

## Compile the program

Open a terminal in the folder containing `Main.java` and run:

~~~text
javac Main.java
~~~

If there are no compiler errors, a `Main.class` file is created. The class file contains bytecode. If there is an error, read the filename and line number first, then check spelling, braces, quotes, and semicolons.

## Run the class

In the same folder, run:

~~~text
java Main
~~~

Use the class name without `.java` or `.class`. The output is:

~~~text
My first Java program is running.
~~~

Some recent Java versions can launch a single source file directly with `java Main.java`. Learning the compile-then-run steps is useful because it makes the compiler and bytecode workflow clear.

## Common setup errors

- **`javac` is not recognized:** Check that a JDK is installed and its `bin` folder is configured on PATH.
- **`file not found: Main.java`:** Check the terminal's current folder and the exact file name.
- **`class Main is public, should be declared in a file named Main.java`:** Match the filename and public class name, including capitalization.
- **`Could not find or load main class Main`:** Run the command from the folder with `Main.class`, or configure the class path correctly.
- **The program prints nothing:** Confirm there is a print statement inside the `main` method and that you ran the latest compiled version.

## Solved review questions

1. **Which command compiles `Main.java`?** `javac Main.java`.
2. **Which command runs the compiled class?** `java Main`.
3. **Why must the file be named `Main.java` in this example?** It contains the public class `Main`.
4. **Does `java Main` include the `.class` suffix?** No.

## Solved exercises

1. **Write the terminal commands to compile and run `Welcome.java` whose public class is `Welcome`.** Run `javac Welcome.java`, then `java Welcome` from the folder containing the compiled class.
2. **`javac` works in one terminal but not a newly opened one. What should you check?** Check whether the JDK `bin` directory is on PATH and whether the new terminal received the updated environment.
3. **The compiler says `Main` should be in `Main.java`, but the file is `main.java`. What is the fix?** Rename the file to `Main.java` or change the public class to match the intended filename.

## Solved coding challenge

Create a class named `Welcome` that prints two lines. Compile and run it.

~~~java
public class Welcome {
    public static void main(String[] args) {
        System.out.println("Welcome to Java.");
        System.out.println("The compiler checks my source code.");
    }
}
~~~

Save it as `Welcome.java`, then run `javac Welcome.java` and `java Welcome`.

~~~text
Welcome to Java.
The compiler checks my source code.
~~~

| [Previous: Understand Java and the JVM](002-understand-java-and-the-jvm.md) | [All chapters](../README.md) | [Next: Read the Shape of a Java Program](004-read-the-shape-of-a-java-program.md) |
| --- | :---: | ---: |
## References

- [Java downloads and getting started](https://dev.java/learn/first-steps/)
