| [Previous: Keep Values from Being Reassigned with final](013-keep-values-from-being-reassigned-with-final.md) | [All chapters](../README.md) | Course complete |
| --- | :---: | ---: |

# 014 - Use Variables in Practical Calculations

**Course section:** Java variables  
**Prerequisites:** Chapter 013 - Keep Values from Being Reassigned with final  
**Core idea:** Practical programs give values meaningful names, combine them in calculations, and display results with clear labels.

## Calculate a rectangle's area and perimeter

~~~java
public class Main {
    public static void main(String[] args) {
        double length = 8.5;
        double width = 4.0;
        double area = length * width;
        double perimeter = 2 * (length + width);

        System.out.println("Area: " + area);
        System.out.println("Perimeter: " + perimeter);
    }
}
~~~

The area is `34.0` square units and the perimeter is `25.0` units. Names such as `length`, `width`, and `area` make the formula easier to understand than unexplained letters.

## Calculate a simple order total

~~~java
int quantity = 3;
double priceEach = 12.50;
double subtotal = quantity * priceEach;
double deliveryFee = 4.00;
double orderTotal = subtotal + deliveryFee;

System.out.println("Subtotal: " + subtotal);
System.out.println("Delivery: " + deliveryFee);
System.out.println("Total: " + orderTotal);
~~~

The subtotal is `37.5` and the total is `41.5`. This uses `double` to keep the first examples simple. Real financial applications should use a decimal type such as `BigDecimal` and define rounding rules.

## Convert a duration

Integer division and the remainder operator can split seconds into minutes and leftover seconds:

~~~java
int totalSeconds = 367;
int minutes = totalSeconds / 60;
int remainingSeconds = totalSeconds % 60;

System.out.println(minutes + " minutes and " + remainingSeconds + " seconds");
~~~

The result is `6 minutes and 7 seconds`. The `%` operator gives the remainder after division.

## Track a simple study goal

~~~java
String learner = "Ravi";
int goal = 12;
int finished = 7;
int remaining = goal - finished;
double completionPercent = finished * 100.0 / goal;

System.out.println(learner + " has " + remaining + " lessons left.");
System.out.println("Progress: " + completionPercent + "%");
~~~

Using `100.0` makes the division produce a decimal value instead of integer division. With these values the progress is about `58.33` percent.

## Build practical calculations step by step

When turning a real task into Java variables:

1. Identify each input value and give it a descriptive name.
2. Choose a type that can represent the value.
3. Write the formula using those names.
4. Store an important result in its own variable when that improves clarity.
5. Print a labeled result and test with another set of values.

Small examples use fixed values in the source code. Later topics will show how programs can receive input and reuse calculations with methods.

## Solved review questions

1. **Why give variables names such as `length` and `width`?** They communicate what each value represents and make formulas easier to read.
2. **What is the area formula for a rectangle?** `length * width`.
3. **Why use `100.0` in a percentage calculation?** It ensures floating-point division, so fractional percentages are not discarded.
4. **Why is `double` not the best general choice for money?** Binary floating-point can represent some decimal fractions approximately. Financial programs should use deliberate decimal arithmetic and rounding.

## Solved exercises

1. **A room is 5 meters long and 3 meters wide. What area and perimeter result?** The area is `15` square meters. The perimeter is `2 * (5 + 3)`, or `16` meters.
2. **A learner has completed 9 of 15 tasks. How many remain?** `int remaining = 15 - 9;` gives `6`.
3. **How many minutes and seconds are in 502 seconds?** `502 / 60` is `8` minutes, and `502 % 60` is `22` seconds.

## Solved coding challenge

Calculate a small event ticket order. Store the ticket count and price, apply a fixed service fee, and print the subtotal and final total.

~~~java
public class Main {
    public static void main(String[] args) {
        int ticketCount = 4;
        double ticketPrice = 18.00;
        final double serviceFee = 3.50;
        double subtotal = ticketCount * ticketPrice;
        double finalTotal = subtotal + serviceFee;

        System.out.println("Tickets: " + ticketCount);
        System.out.println("Subtotal: " + subtotal);
        System.out.println("Service fee: " + serviceFee);
        System.out.println("Final total: " + finalTotal);
    }
}
~~~

Expected output:

~~~text
Tickets: 4
Subtotal: 72.0
Service fee: 3.5
Final total: 75.5
~~~

| [Previous: Keep Values from Being Reassigned with final](013-keep-values-from-being-reassigned-with-final.md) | [All chapters](../README.md) | Course complete |
| --- | :---: | ---: |
## References

- [Operators in Java programs](https://dev.java/learn/language-basics/)
