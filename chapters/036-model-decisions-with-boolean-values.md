# 036 - Model Decisions with Boolean Values

**Course section:** Text and numeric tools  
**Prerequisites:** Chapter 035 - Represent Truth with Booleans  
**Core idea:** Apply Java text and numeric tools to short, understandable problems.

| [Previous: Represent Truth with Booleans](035-represent-truth-with-booleans.md) | [All chapters](../README.md) | [Next: Choose Actions with if](037-choose-actions-with-if.md) |
| --- | :---: | ---: |

## 1. Describe a real state

A boolean can model a simple state such as whether a light is on, a user is verified, or a task is complete.

```java
boolean taskComplete = false;
boolean emailVerified = true;
boolean lightOn = false;
```

Use names that read clearly in a condition. Prefixes such as `is`, `has`, and `can` often make the meaning obvious.

## 2. Derive state from data

Rather than manually setting a boolean when it can be calculated, derive it from the data.

```java
int remainingSeats = 3;
boolean hasCapacity = remainingSeats > 0;
```

## 3. Combine facts for permissions

A decision often depends on multiple facts. Combine boolean conditions to express the rule.

```java
boolean accountEnabled = true;
boolean emailVerified = true;
boolean canUseService = accountEnabled && emailVerified;
```

### Solved review questions

1. What does a boolean variable represent? **Answer:** A true-or-false fact.
2. What makes a good boolean name? **Answer:** A descriptive name such as `isReady` or `hasAccess`.
3. Can a boolean be calculated from a comparison? **Answer:** Yes.

### Solved exercises

1. Store whether a package is delivered. **Solution:** `boolean packageDelivered = false;`
2. Check if stock is available from a count. **Solution:** `boolean inStock = stockCount > 0;`
3. Permit a download only when paid and published. **Solution:** `boolean canDownload = isPaid && isPublished;`

### Solved coding challenge

Determine whether a member may borrow an item when the account is active and no overdue item remains.

```java
class BorrowStatus {
    public static void main(String[] args) {
        boolean accountActive = true;
        int overdueItems = 0;
        boolean mayBorrow = accountActive && overdueItems == 0;

        System.out.println("May borrow: " + mayBorrow);
    }
}
```

| [Previous: Represent Truth with Booleans](035-represent-truth-with-booleans.md) | [All chapters](../README.md) | [Next: Choose Actions with if](037-choose-actions-with-if.md) |
| --- | :---: | ---: |
## References

- [Boolean expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
