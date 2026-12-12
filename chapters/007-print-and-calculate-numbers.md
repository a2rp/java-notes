| [Previous: Display Text and Values](006-display-text-and-values.md) | [All chapters](../README.md) | [Next: Add Useful Comments](008-add-useful-comments.md) |
| --- | :---: | ---: |

# 007 - Print and Calculate Numbers

**Course section:** Java foundations  
**Prerequisites:** Chapter 006 - Display Text and Values  
**Core idea:** Print numeric values without quotes, and place arithmetic expressions inside `println` when you want Java to calculate before displaying.

## Print numeric values

~~~java
System.out.println(7);
System.out.println(1250);
System.out.println(-4);
System.out.println(3.5);
~~~

Numbers are not wrapped in quotation marks. An integer such as `7` is a numeric value. The quoted value `"7"` is text, even though it looks like a number.

## Calculate inside an output call

~~~java
System.out.println(8 + 4);
System.out.println(8 - 4);
System.out.println(8 * 4);
System.out.println(8 / 4);
~~~

Java calculates each expression before printing it. The output is `12`, `4`, `32`, and `2` on separate lines.

## Use parentheses to show the intended order

~~~java
System.out.println(2 + 3 * 4);
System.out.println((2 + 3) * 4);
~~~

Multiplication is performed before addition in the first expression, so it prints `14`. Parentheses change the order in the second expression, which prints `20`.

## Numbers and text use different plus behavior

If both sides are numbers, `+` adds them:

~~~java
System.out.println(6 + 9);
~~~

If one side is a string, `+` joins text:

~~~java
System.out.println("Score: " + 6 + 9);
System.out.println("Score: " + (6 + 9));
~~~

The first line prints `Score: 69`, because after text concatenation begins, the later number is converted to text. The second prints `Score: 15`, because parentheses calculate the sum first.

## Integer division is not decimal division

When both operands are integers, integer division drops the fractional part:

~~~java
System.out.println(7 / 2);
System.out.println(7.0 / 2);
~~~

The output is `3` and `3.5`. Use a floating-point operand when a decimal result is needed. Choose number types carefully for money and precision-sensitive calculations.

## Solved review questions

1. **Should numeric values be placed in quotes to print them?** No. Quotes turn the content into text.
2. **What does `println(8 + 4)` print?** `12`.
3. **What does `println("Total: " + 4 + 5)` print?** `Total: 45` because string concatenation happens from left to right.
4. **What does integer division `7 / 2` produce?** `3`.

## Solved exercises

1. **Write an expression that prints the result of 9 times 6.** `System.out.println(9 * 6);` prints `54`.
2. **Make this print `Total: 15`:** `System.out.println("Total: " + 6 + 9);` **Answer:** `System.out.println("Total: " + (6 + 9));`
3. **Why does `11 / 4` print `2` when both literals are integers?** Integer division discards the fractional part.

## Solved coding challenge

Display the area of a rectangular desk that is 120 centimeters long and 60 centimeters wide. Show the calculation and a labeled result.

~~~java
public class Main {
    public static void main(String[] args) {
        int length = 120;
        int width = 60;
        int area = length * width;

        System.out.println("Length: " + length + " cm");
        System.out.println("Width: " + width + " cm");
        System.out.println("Area: " + area + " square cm");
    }
}
~~~

The area is `7200` square centimeters. The variables will be introduced in the next chapter.

| [Previous: Display Text and Values](006-display-text-and-values.md) | [All chapters](../README.md) | [Next: Add Useful Comments](008-add-useful-comments.md) |
| --- | :---: | ---: |
## References

- [Java language basics](https://dev.java/learn/language-basics/)
