| [Previous: Display Variables Clearly](010-display-variables-clearly.md) | [All chapters](../README.md) | [Next: Choose Valid Variable Names](012-choose-valid-variable-names.md) |
| --- | :---: | ---: |

# 011 - Declare Related Variables

**Course section:** Java variables  
**Prerequisites:** Chapter 010 - Display Variables Clearly  
**Core idea:** Declare several variables of the same type together when it improves clarity, or use separate declarations when values have different types or purposes.

## Declare same-type variables separately

~~~java
int red = 220;
int green = 80;
int blue = 40;
~~~

Each statement has the same type, but each value has a clear name. Separate lines are often easiest for beginners to read and edit.

## Declare several same-type variables in one statement

~~~java
int red = 220, green = 80, blue = 40;
~~~

The commas separate declarations that share the same type. This form is compact, but can become difficult to scan when names or expressions are long.

~~~java
String firstName = "Ari", city = "Jaipur";
~~~

Only declarations with the same declared type can share this statement.

## Give several variables the same initial value

Declare them together with a shared assignment:

~~~java
int width, height, depth;
width = height = depth = 10;
~~~

After the assignment, all three values are `10`. This is useful only when the values really start the same. If they represent separate measurements, individual assignments may communicate intent better.

## Do not mix different types in one declaration

Use separate declarations for values with different types:

~~~java
String productName = "Water bottle";
int quantity = 2;
double price = 8.75;
boolean inStock = true;
~~~

Each type explains what kind of value the variable holds.

## Use a small example to compare styles

~~~java
public class Main {
    public static void main(String[] args) {
        int morningVisitors = 12;
        int eveningVisitors = 18;
        int totalVisitors = morningVisitors + eveningVisitors;

        System.out.println("Total visitors: " + totalVisitors);
    }
}
~~~

The values are declared separately because each one represents a different part of the total.

## Solved review questions

1. **Can `int` and `double` variables share one declaration statement?** No. A comma-separated declaration uses one shared type.
2. **What does `int x = 1, y = 2;` declare?** Two `int` variables with different initial values.
3. **What values result from `int a, b; a = b = 6;`?** Both `a` and `b` hold `6`.
4. **Is a one-line declaration always easier to read?** No. Separate lines can be clearer when each value has its own meaning.

## Solved exercises

1. **Declare `days` and `weeks` as integers in one statement.** `int days, weeks;`
2. **Declare three integer scores, each starting at zero.** `int scoreOne = 0, scoreTwo = 0, scoreThree = 0;` or use three separate lines.
3. **Can this compile as written: `int count = 3, double price = 2.5;`?** No. Use `int count = 3;` and `double price = 2.5;` as separate declarations.

## Solved coding challenge

Store the number of notebooks, pens, and folders in separate variables, then calculate and print the total number of items.

~~~java
public class Main {
    public static void main(String[] args) {
        int notebooks = 4;
        int pens = 6;
        int folders = 2;
        int totalItems = notebooks + pens + folders;

        System.out.println("Total items: " + totalItems);
    }
}
~~~

Expected output:

~~~text
Total items: 12
~~~

| [Previous: Display Variables Clearly](010-display-variables-clearly.md) | [All chapters](../README.md) | [Next: Choose Valid Variable Names](012-choose-valid-variable-names.md) |
| --- | :---: | ---: |
## References

- [Java Language Specification: variables](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
