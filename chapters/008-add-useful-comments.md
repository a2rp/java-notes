| [Previous: Print and Calculate Numbers](007-print-and-calculate-numbers.md) | [All chapters](../README.md) | [Next: Store Data in Variables](009-store-data-in-variables.md) |
| --- | :---: | ---: |

# 008 - Add Useful Comments

**Course section:** Java foundations  
**Prerequisites:** Chapter 007 - Print and Calculate Numbers  
**Core idea:** Comments are notes for people reading source code. The compiler ignores comment text, so comments can explain intent without changing the program's output.

## Write a single-line comment

Start a line comment with `//`. The comment continues to the end of that line.

~~~java
// Display a welcome message.
System.out.println("Welcome!");
~~~

A comment may also follow a statement:

~~~java
System.out.println("Welcome!"); // Show the first screen message.
~~~

## Write a block comment

Use `/*` to begin and `*/` to end a block comment. It can span several lines.

~~~java
/*
   This program introduces console output.
   It prints a short message for the learner.
*/
System.out.println("Output practice");
~~~

Java also supports documentation comments that begin with `/**` and end with `*/`. They can be used by documentation tools when documenting declarations. For now, use `//` for short notes and a block comment for a short explanation that spans lines.

## Comments do not run

~~~java
public class Main {
    public static void main(String[] args) {
        // This text is not printed.
        System.out.println("Only this statement runs.");
        /* This line is also ignored by the compiler. */
    }
}
~~~

The program prints only `Only this statement runs.`

## Comment out code temporarily

A comment can temporarily disable a line while you test another version:

~~~java
public class Main {
    public static void main(String[] args) {
        // System.out.println("Old message");
        System.out.println("New message");
    }
}
~~~

Do not leave commented-out old code in a finished program. Remove it or use version control to keep its history.

## Make comments useful

Prefer a comment that explains why something is done or what a non-obvious rule means. A comment that merely repeats the code can become stale:

~~~java
// Add 1 to count.
count = count + 1;
~~~

The code already shows that it adds one. A useful comment would explain a less obvious reason for the update.

## Solved review questions

1. **What starts a single-line comment?** `//`.
2. **What marks the beginning and end of a block comment?** `/*` and `*/`.
3. **Do comments affect the program's output?** No. Java ignores comment text when compiling the program.
4. **Should finished code keep large sections of disabled old code as comments?** Usually not. Remove unused code and rely on version control for history.

## Solved exercises

1. **Comment out `System.out.println("Testing");` without deleting it.** Write `// System.out.println("Testing");`.
2. **Write a two-line note above a print statement.** Use `/*` on the first line, the note on the next lines, and `*/` before the statement.
3. **Which comment is more useful?** `// Print the name` above `System.out.println(name);` repeats the code. A note explaining why the name must be shown would add more context.

## Solved coding challenge

Write a short program with a useful block comment describing its goal and a single-line comment above the output statement.

~~~java
public class Main {
    /*
       This small program introduces a new learner
       to a friendly Java message.
    */
    public static void main(String[] args) {
        // Display the welcome text.
        System.out.println("You are ready to learn variables.");
    }
}
~~~

The comments explain the purpose and do not appear in the output.

| [Previous: Print and Calculate Numbers](007-print-and-calculate-numbers.md) | [All chapters](../README.md) | [Next: Store Data in Variables](009-store-data-in-variables.md) |
| --- | :---: | ---: |
## References

- [Java Language Specification: comments](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html)
