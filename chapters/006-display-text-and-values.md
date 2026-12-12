| [Previous: Follow Statements and Code Blocks](005-follow-statements-and-code-blocks.md) | [All chapters](../README.md) | [Next: Print and Calculate Numbers](007-print-and-calculate-numbers.md) |
| --- | :---: | ---: |

# 006 - Display Text and Values

**Course section:** Java foundations  
**Prerequisites:** Chapter 005 - Follow Statements and Code Blocks  
**Core idea:** `System.out.println` writes a value and then moves to a new line, while `System.out.print` writes without adding a line break.

## Print a line of text

~~~java
System.out.println("Hello, Java!");
System.out.println("I am practicing output.");
~~~

Text values, also called string literals, are surrounded by double quotation marks. Each `println` call starts its output on a new line.

~~~text
Hello, Java!
I am practicing output.
~~~

## Print without a line break

~~~java
System.out.print("Good ");
System.out.print("morning");
System.out.println("!");
~~~

The first two calls stay on the same line. The final `println` ends that line. Spaces inside the quoted text are printed exactly as written.

~~~text
Good morning!
~~~

## Print characters that need escaping

Use an escape sequence for a quote inside a string and for a line break inside one string:

~~~java
System.out.println("She said, \"Hello!\"");
System.out.println("First line\nSecond line");
~~~

The backslash tells Java that the next character has a special meaning. The output is:

~~~text
She said, "Hello!"
First line
Second line
~~~

## Print a value stored in a variable

~~~java
String learner = "Asha";
System.out.println(learner);
System.out.println("Welcome, " + learner + "!");
~~~

The first call prints the variable's text. The second combines string pieces with `+` and prints one greeting. Variables are covered in more detail in later chapters.

## Common output mistakes

- Text must be inside double quotes: `System.out.println("Ready");`.
- A variable name is written without quotes: `System.out.println(learner);`.
- `print` and `println` both display values, but only `println` adds a line break.
- A missing space inside a string is not inserted automatically. Write `"Good "` if the following text needs a space.

## Solved review questions

1. **What does `println` do after displaying a value?** It moves to a new line.
2. **What does `print` do?** It displays a value without automatically starting a new line.
3. **How do you place a double quote inside a Java string?** Escape it with a backslash, as in `\"`.
4. **Does Java add spaces when joining strings?** No. Add spaces inside the string literals where needed.

## Solved exercises

1. **Which call prints the word `Ready` and then ends the line?** `System.out.println("Ready");`
2. **What is printed by `System.out.print("A"); System.out.print("B");`?** `AB` on the current line.
3. **Fix this string so the quotation marks appear in the output:** `System.out.println("I like "Java"");` **Answer:** `System.out.println("I like \"Java\"");`

## Solved coding challenge

Print a two-line menu with a quoted item name on the first line and a welcome message on the second.

~~~java
public class Main {
    public static void main(String[] args) {
        System.out.println("Menu item: \"Java Basics\"");
        System.out.println("Welcome to the course.");
    }
}
~~~

Expected output:

~~~text
Menu item: "Java Basics"
Welcome to the course.
~~~

| [Previous: Follow Statements and Code Blocks](005-follow-statements-and-code-blocks.md) | [All chapters](../README.md) | [Next: Print and Calculate Numbers](007-print-and-calculate-numbers.md) |
| --- | :---: | ---: |
## References

- [Java output with PrintStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/PrintStream.html)
