| [Previous: Add Useful Comments](008-add-useful-comments.md) | [All chapters](../README.md) | [Next: Display Variables Clearly](010-display-variables-clearly.md) |
| --- | :---: | ---: |

# 009 - Store Data in Variables

**Course section:** Java variables  
**Prerequisites:** Chapter 008 - Add Useful Comments  
**Core idea:** A variable is a named place for a value. Declare its type and name before using it, and assign a value that matches that type.

## Declare a variable

~~~java
int age;
~~~

This declares `age` as an integer variable. A local variable must be assigned before the program reads it.

~~~java
int age = 19;
~~~

This declares the variable and gives it an initial value in one statement. `int` is its type, `age` is its name, and `19` is its value.

## Store different kinds of values

~~~java
int books = 4;
double price = 12.75;
char section = 'B';
boolean isOpen = true;
String subject = "Java";
~~~

- `int` stores whole numbers within its range.
- `double` stores decimal numbers using floating-point representation.
- `char` stores one character in single quotes.
- `boolean` stores `true` or `false`.
- `String` stores text in double quotes. `String` is a class name and begins with a capital letter.

## Read and update a variable

~~~java
int visits = 2;
visits = 3;
System.out.println(visits);
~~~

The second assignment changes the value stored in `visits`. The output is `3`. A variable declared without `final` can be assigned a new value of the same type.

## Use a variable in an expression

~~~java
int pencils = 5;
int boxes = 3;
int totalPencils = pencils * boxes;
System.out.println(totalPencils);
~~~

The values are combined to calculate `15`. A variable can be used wherever an expression of a compatible type is expected.

## Keep types consistent

~~~java
int score = 12;
score = 15;
~~~

This is valid because both values are integers. Assigning text to `score` is not valid:

~~~java
int score = 12;
// score = "twelve"; // The compiler rejects text for an int variable.
~~~

Java's type checking helps catch this mismatch before the program runs.

## Solved review questions

1. **What three parts appear in `int count = 5;`?** The type is `int`, the name is `count`, and the initial value is `5`.
2. **Which type stores `true` or `false`?** `boolean`.
3. **How are a `char` and a `String` literal written?** A char uses single quotes, such as `'A'`; a String uses double quotes, such as `"Java"`.
4. **Can a local variable be read before it has a value?** No. Assign it before reading it.

## Solved exercises

1. **Declare `rooms` as an integer with value 8.** `int rooms = 8;`
2. **Which type fits a product label, `String` or `boolean`?** `String`.
3. **What does this print: `int level = 1; level = level + 2; System.out.println(level);`?** `3`.

## Solved coding challenge

Store a book title, its page count, and whether it is available. Print a short summary.

~~~java
public class Main {
    public static void main(String[] args) {
        String title = "River Stories";
        int pages = 240;
        boolean available = true;

        System.out.println(title + " has " + pages + " pages.");
        System.out.println("Available: " + available);
    }
}
~~~

Expected output:

~~~text
River Stories has 240 pages.
Available: true
~~~

| [Previous: Add Useful Comments](008-add-useful-comments.md) | [All chapters](../README.md) | [Next: Display Variables Clearly](010-display-variables-clearly.md) |
| --- | :---: | ---: |
## References

- [Creating variables and naming them](https://dev.java/learn/language-basics/variables/)
