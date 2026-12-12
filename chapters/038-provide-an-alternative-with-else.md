# 038 - Provide an Alternative with else

**Course section:** Conditions and decisions  
**Prerequisites:** Chapter 037 - Choose Actions with if  
**Core idea:** Use conditional logic to choose the correct action for a situation.

| [Previous: Choose Actions with if](037-choose-actions-with-if.md) | [All chapters](../README.md) | [Next: Handle Multiple Cases with else if](039-handle-multiple-cases-with-else-if.md) |
| --- | :---: | ---: |

## 1. Choose between two paths

An `else` block runs when the preceding `if` condition is false.

```java
int temperature = 16;
if (temperature >= 20) {
    System.out.println("Light jacket");
} else {
    System.out.println("Bring a warmer coat");
}
```

Only one of the two branches runs.

## 2. Keep the alternative connected

The `else` belongs directly to its `if`. Braces help show which statements belong to each branch.

```java
boolean isMember = false;
if (isMember) {
    System.out.println("Member price");
} else {
    System.out.println("Standard price");
}
```

## 3. Store a selected value

An if-else can assign a value according to a condition.

```java
int age = 17;
String access = age >= 18 ? "Adult" : "Youth";
```

For a full statement, if-else is often clearer than a ternary expression.

### Solved review questions

1. When does else run? **Answer:** When its matching if condition is false.
2. Can both branches of one if-else run? **Answer:** No, exactly one branch runs.
3. Does else have its own condition? **Answer:** No.

### Solved exercises

1. Print pass or retry for a score of 60. **Solution:** `if (score >= 60) { ... } else { ... }`
2. Choose a light or warm coat at 20 degrees. **Solution:** `if (temperature >= 20) { ... } else { ... }`
3. Set a discount label based on membership. **Solution:** Assign one label in each branch.

### Solved coding challenge

Tell a learner whether they reached the required attendance percentage.

```java
class Attendance {
    public static void main(String[] args) {
        int attendancePercent = 76;
        int requiredPercent = 75;

        if (attendancePercent >= requiredPercent) {
            System.out.println("Attendance requirement met");
        } else {
            System.out.println("More attendance is needed");
        }
    }
}
```

| [Previous: Choose Actions with if](037-choose-actions-with-if.md) | [All chapters](../README.md) | [Next: Handle Multiple Cases with else if](039-handle-multiple-cases-with-else-if.md) |
| --- | :---: | ---: |
## References

- [if-then-else statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
