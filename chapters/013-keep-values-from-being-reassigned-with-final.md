| [Previous: Choose Valid Variable Names](012-choose-valid-variable-names.md) | [All chapters](../README.md) | [Next: Use Variables in Practical Calculations](014-use-variables-in-practical-calculations.md) |
| --- | :---: | ---: |

# 013 - Keep Values from Being Reassigned with final

**Course section:** Java variables  
**Prerequisites:** Chapter 012 - Choose Valid Variable Names  
**Core idea:** Add `final` to a variable declaration when that variable must not be assigned another value after initialization.

## Declare a final variable

~~~java
final int attemptsAllowed = 3;
~~~

`attemptsAllowed` receives its value once. A later assignment is rejected by the compiler:

~~~java
final int attemptsAllowed = 3;
// attemptsAllowed = 4; // Compile-time error: already assigned.
~~~

Use `final` when changing that particular variable would be a mistake. Do not mark every variable final automatically if the program needs to update it.

## Initialize before reading

A final local variable must receive a value before it is used:

~~~java
final double taxRate = 0.08;
double itemPrice = 25.00;
double tax = itemPrice * taxRate;
System.out.println(tax);
~~~

The tax rate variable is not reassigned. The result is `2.0`.

## A final variable does not mean the value is always known at compile time

A variable can be assigned once using a calculation:

~~~java
int lessonCount = 6;
final int plannedLessons = lessonCount + 2;
~~~

`plannedLessons` is final even though it was calculated from another variable. `final` means the variable cannot be assigned again; it does not necessarily mean its initial value was written as a literal.

## Naming constants clearly

For class-level constants declared with both `static` and `final`, Java convention commonly uses uppercase words separated by underscores:

~~~java
public class CourseInfo {
    static final int MINUTES_PER_HOUR = 60;
}
~~~

For a local final variable, a descriptive camel-case name is also readable:

~~~java
final int dailyGoal = 5;
~~~

The naming convention helps readers recognize constants. Java enforces `final`; it does not require uppercase spelling.

## `final` on a reference

When a reference variable is final, it cannot be pointed at a different object after initialization. This does not always make the object's internal state immutable. Object references are a later topic; for now, use `final` for simple values that should not be reassigned.

## Solved review questions

1. **What does `final` prevent?** Reassigning that variable after it has been initialized.
2. **Must a final local variable be initialized before it is read?** Yes.
3. **Does Java require every final variable name to be uppercase?** No. Uppercase is a naming convention commonly used for class constants.
4. **Does a final reference automatically make its object immutable?** No. It prevents replacing the reference, but the object itself may still be mutable.

## Solved exercises

1. **Declare an integer constant `MAX_TRIES` with value 4.** `final int MAX_TRIES = 4;` (At class level, use `static final` for a class constant.)
2. **Can this compile? `final String language = "Java"; language = "Kotlin";`** No. The final variable is assigned a second time.
3. **Does `final double rate = baseRate / 100;` follow the rule?** Yes, if `baseRate` has already been initialized. The final variable is initialized once from the calculation.

## Solved coding challenge

Calculate the price after a fixed discount rate. Keep the rate and original price from being reassigned, then print the discount and final price.

~~~java
public class Main {
    public static void main(String[] args) {
        final double discountRate = 0.10;
        final double originalPrice = 80.00;
        double discount = originalPrice * discountRate;
        double finalPrice = originalPrice - discount;

        System.out.println("Discount: " + discount);
        System.out.println("Final price: " + finalPrice);
    }
}
~~~

Expected values are a discount of `8.0` and a final price of `72.0`. Real money calculations need deliberate decimal precision and rounding rules, which are covered later.

| [Previous: Choose Valid Variable Names](012-choose-valid-variable-names.md) | [All chapters](../README.md) | [Next: Use Variables in Practical Calculations](014-use-variables-in-practical-calculations.md) |
| --- | :---: | ---: |
## References

- [final variables](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html)
