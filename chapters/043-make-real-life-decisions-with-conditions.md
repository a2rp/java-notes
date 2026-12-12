# 043 - Make Real-Life Decisions with Conditions

**Course section:** Conditions and decisions  
**Prerequisites:** Chapter 042 - Combine Conditions with Logical Tests  
**Core idea:** Turn real requirements into conditions that are clear and predictable.

| [Previous: Combine Conditions with Logical Tests](042-combine-conditions-with-logical-tests.md) | [All chapters](../README.md) | [Next: Choose a Case with switch](044-choose-a-case-with-switch.md) |
| --- | :---: | ---: |

## 1. Translate a rule into a condition

Read a real-world rule, identify its facts, then express them as comparisons and boolean combinations.

```java
int orderTotal = 65;
boolean freeShipping = orderTotal >= 50;
```

## 2. Handle boundaries carefully

Inclusive wording such as "at least 50" maps to `>= 50`; exclusive wording such as "more than 50" maps to `> 50`.

```java
int age = 18;
boolean adult = age >= 18;
boolean olderThanEighteen = age > 18;
```

## 3. Use ordered cases for categories

For ranges, test the highest threshold first so it is selected correctly.

```java
int points = 87;
String reward;
if (points >= 100) {
    reward = "Gold";
} else if (points >= 75) {
    reward = "Silver";
} else {
    reward = "Bronze";
}
```

## 4. Keep calculations and decisions separate

Calculate a value first when it makes the rule easier to understand, then test the result.

### Solved review questions

1. What operator matches "at least 10"? **Answer:** `>=`.
2. Why test high thresholds first in a category chain? **Answer:** So a high score is not captured by a broader lower threshold first.
3. What helps translate a rule into code? **Answer:** Identify the facts, boundary conditions, and combinations first.

### Solved exercises

1. Eligible for free shipping at $75 or more. **Solution:** `total >= 75`.
2. A password reset needs a known account and a verified email. **Solution:** `accountFound && emailVerified`.
3. A discount is available for members or orders over $100. **Solution:** `isMember || total > 100`.

### Solved coding challenge

Calculate whether a room booking is accepted: it needs a positive number of guests, an available room, and either a member account or a paid deposit.

```java
class BookingDecision {
    public static void main(String[] args) {
        int guests = 3;
        boolean roomAvailable = true;
        boolean isMember = false;
        boolean depositPaid = true;

        boolean accepted = guests > 0 && roomAvailable && (isMember || depositPaid);
        System.out.println("Booking accepted: " + accepted);
    }
}
```

| [Previous: Combine Conditions with Logical Tests](042-combine-conditions-with-logical-tests.md) | [All chapters](../README.md) | [Next: Choose a Case with switch](044-choose-a-case-with-switch.md) |
| --- | :---: | ---: |
## References

- [Control flow statements](https://dev.java/learn/language-basics/)
