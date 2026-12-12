# 039 - Handle Multiple Cases with else if

**Course section:** Conditions and decisions  
**Prerequisites:** Chapter 038 - Provide an Alternative with else  
**Core idea:** Use conditional logic to choose the correct action for a situation.

| [Previous: Provide an Alternative with else](038-provide-an-alternative-with-else.md) | [All chapters](../README.md) | [Next: Choose Values with the Ternary Operator](040-choose-values-with-the-ternary-operator.md) |
| --- | :---: | ---: |

## 1. Test several cases in order

An `else if` chain lets a program test multiple conditions. Java runs the first branch whose condition is true, then skips the rest.

```java
int score = 84;
if (score >= 90) {
    System.out.println("A");
} else if (score >= 80) {
    System.out.println("B");
} else if (score >= 70) {
    System.out.println("C");
} else {
    System.out.println("Keep practicing");
}
```

## 2. Put specific thresholds in a sensible order

Order matters. A broad condition placed first can make later cases unreachable.

```java
int speed = 45;
if (speed >= 60) {
    System.out.println("Fast");
} else if (speed >= 30) {
    System.out.println("Steady");
} else {
    System.out.println("Slow");
}
```

## 3. Add a final else when there is a default

The final `else` handles any case not matched earlier. It is optional, but useful for a complete set of outcomes.

### Solved review questions

1. Which branch runs when several conditions are true? **Answer:** The first true branch.
2. Can an else-if chain omit a final else? **Answer:** Yes.
3. What is a common mistake with threshold chains? **Answer:** Putting a broad condition before a narrower one.

### Solved exercises

1. Assign "High" for 80+, "Medium" for 50+, else "Low". **Solution:** Test 80 first, then 50, then else.
2. Classify hour 14 as morning (before 12), afternoon (before 18), or evening. **Solution:** `if (hour < 12) ... else if (hour < 18) ... else ...`
3. Select shipping tier based on total ordered from highest threshold downward. **Solution:** Check the largest required total first.

### Solved coding challenge

Classify a score into four bands, checking the highest band first.

```java
class ScoreBand {
    public static void main(String[] args) {
        int score = 76;
        String band;
        if (score >= 90) {
            band = "Excellent";
        } else if (score >= 75) {
            band = "Strong";
        } else if (score >= 60) {
            band = "Developing";
        } else {
            band = "Review needed";
        }
        System.out.println(band);
    }
}
```

| [Previous: Provide an Alternative with else](038-provide-an-alternative-with-else.md) | [All chapters](../README.md) | [Next: Choose Values with the Ternary Operator](040-choose-values-with-the-ternary-operator.md) |
| --- | :---: | ---: |
## References

- [Conditional statements](https://dev.java/learn/language-basics/)
