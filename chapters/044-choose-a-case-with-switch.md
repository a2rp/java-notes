# 044 - Choose a Case with switch

**Course section:** Conditions and decisions  
**Prerequisites:** Chapter 043 - Make Real-Life Decisions with Conditions  
**Core idea:** Turn real requirements into conditions that are clear and predictable.

| [Previous: Make Real-Life Decisions with Conditions](043-make-real-life-decisions-with-conditions.md) | [All chapters](../README.md) | [Next: Repeat Work with while](045-repeat-work-with-while.md) |
| --- | :---: | ---: |

## 1. Select among discrete values

A `switch` is useful when one value is matched against several discrete cases, such as a menu option or a day name.

```java
int menuChoice = 2;
switch (menuChoice) {
    case 1:
        System.out.println("Start");
        break;
    case 2:
        System.out.println("Settings");
        break;
    default:
        System.out.println("Unknown option");
}
```

## 2. Classic switch and break

In a classic colon-style switch, `break` exits the switch. Without it, execution can fall through into later case bodies. `default` handles unmatched values.

```java
String day = "Saturday";
switch (day) {
    case "Saturday":
    case "Sunday":
        System.out.println("Weekend");
        break;
    default:
        System.out.println("Weekday");
}
```

## 3. Modern switch expressions

Modern Java supports arrow cases and switch expressions. Arrow cases do not fall through. Switch expressions return a value.

```java
int dayNumber = 6;
String kind = switch (dayNumber) {
    case 6, 7 -> "Weekend";
    case 1, 2, 3, 4, 5 -> "Weekday";
    default -> "Invalid day";
};
System.out.println(kind);
```

Use syntax supported by the JDK version for the project.

### Solved review questions

1. What does `default` do? **Answer:** It handles a value that matches no case.
2. Why is `break` used in classic switch statements? **Answer:** To exit the switch instead of falling through.
3. Do arrow switch cases fall through? **Answer:** No.

### Solved exercises

1. Print "Add" for choice 1 and "Remove" for choice 2. **Solution:** Add two cases and a default.
2. Map month number 12 to "December". **Solution:** `case 12 -> "December";`
3. Group Saturday and Sunday as weekend in a classic switch. **Solution:** Let both labels share a body before a single break.

### Solved coding challenge

Use a switch expression to return a readable label for a one-to-five rating.

```java
class RatingLabel {
    public static void main(String[] args) {
        int rating = 4;
        String label = switch (rating) {
            case 1 -> "Needs work";
            case 2 -> "Fair";
            case 3 -> "Good";
            case 4 -> "Very good";
            case 5 -> "Excellent";
            default -> "Invalid rating";
        };
        System.out.println(label);
    }
}
```

| [Previous: Make Real-Life Decisions with Conditions](043-make-real-life-decisions-with-conditions.md) | [All chapters](../README.md) | [Next: Repeat Work with while](045-repeat-work-with-while.md) |
| --- | :---: | ---: |
## References

- [switch statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
