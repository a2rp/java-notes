| [Previous: Read the Shape of a Java Program](004-read-the-shape-of-a-java-program.md) | [All chapters](../README.md) | [Next: Display Text and Values](006-display-text-and-values.md) |
| --- | :---: | ---: |

# 005 - Follow Statements and Code Blocks

**Course section:** Java foundations  
**Prerequisites:** Chapter 004 - Read the Shape of a Java Program  
**Core idea:** Java statements describe actions, most simple statements end with a semicolon, and statements run in order inside a block.

## A statement is an instruction

These are statements:

~~~java
System.out.println("Start");
int score = 7;
score = score + 2;
~~~

Each line asks Java to do something. A declaration creates a variable, an assignment changes its value, and a method call can display output.

## End simple statements with semicolons

~~~java
System.out.println("This statement ends here");
int hours = 3;
~~~

The semicolon marks the end of each statement. Forgetting it is a common compile-time error:

~~~java
// Incorrect: the statement has no semicolon
System.out.println("Check the ending")
~~~

The correct version is:

~~~java
System.out.println("Check the ending");
~~~

Do not add a semicolon after a class or method declaration's closing brace. The declaration block is formed with braces.

## Statements run in order

~~~java
public class Main {
    public static void main(String[] args) {
        System.out.println("First");
        System.out.println("Second");
        System.out.println("Third");
    }
}
~~~

The output is:

~~~text
First
Second
Third
~~~

For now, the instructions run from top to bottom. Later, conditions and loops will let a program choose or repeat which statements run.

## Braces group statements into blocks

The statements inside the `main` method's braces form its body:

~~~java
public class Main {
    public static void main(String[] args) {
        int apples = 4;
        int oranges = 2;
        System.out.println(apples + oranges);
    }
}
~~~

Indent statements inside their block. Blank lines can separate related ideas, but they do not change how the program runs.

## Several useful statement examples

~~~java
public class Main {
    public static void main(String[] args) {
        String learner = "Sam";
        int lessons = 5;
        lessons = lessons + 1;

        System.out.println(learner);
        System.out.println(lessons);
    }
}
~~~

The statements declare `learner` and `lessons`, update `lessons`, then display both. The output is `Sam` followed by `6`.

## Solved review questions

1. **What ends a simple Java statement?** A semicolon.
2. **What do braces group?** A block of code such as a method body.
3. **In what order do these simple statements run?** In the order they appear, from top to bottom.
4. **Does a blank line change the program's behavior?** No. It only adds visual spacing.

## Solved exercises

1. **Fix this line:** `System.out.println("Ready")` **Answer:** `System.out.println("Ready");`
2. **What is printed by `println("A"); println("B");` when each call is on its own line?** `A` is printed first and `B` on the next line.
3. **Should you add a semicolon after the closing brace of `main`?** No. The brace closes the method block.

## Solved coding challenge

Write three statements that store a city and a temperature, increase the temperature by two, and print both values.

~~~java
public class Main {
    public static void main(String[] args) {
        String city = "Pune";
        int temperature = 28;
        temperature = temperature + 2;

        System.out.println(city);
        System.out.println(temperature);
    }
}
~~~

Expected output:

~~~text
Pune
30
~~~

| [Previous: Read the Shape of a Java Program](004-read-the-shape-of-a-java-program.md) | [All chapters](../README.md) | [Next: Display Text and Values](006-display-text-and-values.md) |
| --- | :---: | ---: |
## References

- [Java Language Specification: blocks and statements](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
