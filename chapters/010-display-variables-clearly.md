| [Previous: Store Data in Variables](009-store-data-in-variables.md) | [All chapters](../README.md) | [Next: Declare Related Variables](011-declare-related-variables.md) |
| --- | :---: | ---: |

# 010 - Display Variables Clearly

**Course section:** Java variables  
**Prerequisites:** Chapter 009 - Store Data in Variables  
**Core idea:** Pass a variable to `print` or `println` to display its current value, and combine text and values with `+` when making a labeled message.

## Print one variable

~~~java
String learner = "Maya";
int lessonsCompleted = 4;

System.out.println(learner);
System.out.println(lessonsCompleted);
~~~

Write the variable name without quotation marks. If you write `"learner"`, Java prints the word `learner` rather than reading the variable.

## Add labels to values

~~~java
String course = "Java";
int chapter = 10;

System.out.println("Course: " + course);
System.out.println("Chapter: " + chapter);
~~~

The `+` operator joins each text part and value into one printed line.

## Combine more than one variable

~~~java
String item = "notebook";
int quantity = 3;
double priceEach = 2.50;

System.out.println(quantity + " " + item + "s at " + priceEach + " each");
~~~

Each `+` connects the next value. Spaces and punctuation must be included in the string literals.

## Calculate before adding a label

~~~java
int quizzes = 3;
int pointsPerQuiz = 10;

System.out.println("Possible points: " + (quizzes * pointsPerQuiz));
~~~

Parentheses make it clear that multiplication is calculated before the result is joined to the text. Without parentheses, a string on the left side of `+` would start concatenation.

## Printing versus changing values

Printing a variable does not modify it:

~~~java
int score = 8;
System.out.println(score);
System.out.println(score);
~~~

Both lines show `8`. To change the stored value, assign a new value. Output only displays the current value.

## Solved review questions

1. **How do you print the value in `name`?** Use `System.out.println(name);` without quotes around the variable name.
2. **What happens in `System.out.println("name");`?** The word `name` is printed as literal text.
3. **How do you put a space between two joined values?** Include a space in one of the text strings, such as `" "`.
4. **Does printing a variable change its stored value?** No.

## Solved exercises

1. **Print `score` with a label.** `System.out.println("Score: " + score);`
2. **Why does `System.out.println("Total: " + 3 + 4);` show `Total: 34`?** String joining begins at the text, so each number is appended as text.
3. **Print the sum of `first` and `second` with a label.** `System.out.println("Sum: " + (first + second));`

## Solved coding challenge

Store a learner name, completed lessons, and a target. Print a readable progress line with the difference remaining.

~~~java
public class Main {
    public static void main(String[] args) {
        String learner = "Maya";
        int completed = 4;
        int target = 10;

        System.out.println(learner + " completed " + completed + " of " + target + " lessons.");
        System.out.println("Lessons remaining: " + (target - completed));
    }
}
~~~

Expected output:

~~~text
Maya completed 4 of 10 lessons.
Lessons remaining: 6
~~~

| [Previous: Store Data in Variables](009-store-data-in-variables.md) | [All chapters](../README.md) | [Next: Declare Related Variables](011-declare-related-variables.md) |
| --- | :---: | ---: |
## References

- [Formatting output with printf](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/PrintStream.html)
