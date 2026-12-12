| [Previous: Declare Related Variables](011-declare-related-variables.md) | [All chapters](../README.md) | [Next: Keep Values from Being Reassigned with final](013-keep-values-from-being-reassigned-with-final.md) |
| --- | :---: | ---: |

# 012 - Choose Valid Variable Names

**Course section:** Java variables  
**Prerequisites:** Chapter 011 - Declare Related Variables  
**Core idea:** A variable identifier must follow Java's naming rules, and a descriptive name makes code easier to understand.

## Basic identifier rules

Java identifiers are names for variables and other program elements. For beginner code, follow these practical rules:

- Begin with a letter, underscore `_`, or dollar sign `$`, not a digit.
- After the first character, digits may also be used.
- Do not include spaces or punctuation such as hyphens.
- Do not use a Java keyword such as `class`, `int`, or `public` as a variable name.
- Names are case-sensitive, so `score` and `Score` are different identifiers.

Java allows more identifier characters than this beginner list, but simple letter-based names are easier to read and share.

## Valid and invalid examples

| Name | Valid? | Reason |
| --- | --- | --- |
| `age` | Yes | Starts with a letter |
| `totalScore2` | Yes | A digit appears after the first character |
| `_draft` | Yes | Starts with an underscore |
| `2ndPlace` | No | Starts with a digit |
| `first name` | No | Contains a space |
| `first-name` | No | Contains a hyphen |
| `class` | No | `class` is a Java keyword |

## Use camel case for ordinary variable names

Start the first word with a lowercase letter and capitalize the first letter of each following word:

~~~java
int studentCount = 24;
double averageScore = 87.5;
String homeTown = "Kochi";
~~~

Avoid names that are technically valid but unclear:

~~~java
int x = 24;
double a = 87.5;
~~~

Short names can be suitable for a tiny, familiar loop counter later, but meaningful names are better for values such as `studentCount` and `averageScore`.

## Choose names that match the value

~~~java
int itemsInCart = 3;
boolean isMember = true;
String deliveryCity = "Indore";
~~~

A question-like name such as `isMember` helps readers expect a boolean value. Do not name a value `price` if it actually stores a page count.

## Keywords cannot be identifiers

This does not compile:

~~~java
// int class = 5; // 'class' is reserved by Java.
~~~

Choose a descriptive alternative:

~~~java
int classNumber = 5;
~~~

## Solved review questions

1. **Can an identifier start with a digit?** No.
2. **Can an identifier contain a space?** No.
3. **Are `total` and `Total` the same identifier?** No. Java is case-sensitive.
4. **Why avoid names such as `x1` for important values?** They do not explain what the value represents.

## Solved exercises

1. **Is `book_count` valid?** Yes. An underscore is allowed, though Java code commonly uses camel case such as `bookCount`.
2. **Fix `int 3items = 3;`.** Use `int items3 = 3;`.
3. **Give a descriptive camel-case name for the number of unread messages.** `unreadMessageCount`.

## Solved coding challenge

Rewrite unclear or invalid names in this inventory example using valid descriptive camel-case identifiers.

~~~java
public class Main {
    public static void main(String[] args) {
        int itemCount = 8;
        double itemPrice = 4.25;
        double totalCost = itemCount * itemPrice;

        System.out.println("Items: " + itemCount);
        System.out.println("Total cost: " + totalCost);
    }
}
~~~

The identifiers begin with letters, contain no spaces, and describe their values.

| [Previous: Declare Related Variables](011-declare-related-variables.md) | [All chapters](../README.md) | [Next: Keep Values from Being Reassigned with final](013-keep-values-from-being-reassigned-with-final.md) |
| --- | :---: | ---: |
## References

- [Java naming variables](https://dev.java/learn/language-basics/variables/)
