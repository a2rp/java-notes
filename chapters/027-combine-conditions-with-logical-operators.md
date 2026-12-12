# 027 - Combine Conditions with Logical Operators

**Course section:** Expressions and operators  
**Prerequisites:** Chapter 026 - Compare Values Correctly  
**Core idea:** Use expressions to calculate values and make Java conditions clear.

| [Previous: Compare Values Correctly](026-compare-values-correctly.md) | [All chapters](../README.md) | [Next: Understand Operator Precedence](028-understand-operator-precedence.md) |
| --- | :---: | ---: |

## 1. AND with &&

The `&&` operator is true only when both sides are true. Java short-circuits: when the left side is false, it does not evaluate the right side.

```java
int age = 22;
boolean hasPass = true;
boolean mayEnter = age >= 18 && hasPass;
```

## 2. OR with ||

The `||` operator is true if either side is true. If its left side is already true, Java does not need to evaluate its right side.

```java
boolean isWeekend = false;
boolean isHoliday = true;
boolean isDayOff = isWeekend || isHoliday;
```

## 3. NOT with !

The `!` operator reverses a boolean value.

```java
boolean isBlocked = false;
boolean canPost = !isBlocked;
```

## 4. Group conditions clearly

Parentheses can make a multi-part rule easier to read.

```java
boolean hasAccount = true;
boolean isGuest = false;
boolean canView = hasAccount || isGuest;
```

### Solved review questions

1. When is `a && b` true? **Answer:** Only when both are true.
2. When is `a || b` false? **Answer:** Only when both are false.
3. What does `!false` evaluate to? **Answer:** true.

### Solved exercises

1. Require a score of at least 70 and completed work. **Solution:** `score >= 70 && workComplete`
2. Permit entry for a member or a guest pass. **Solution:** `isMember || hasGuestPass`
3. Check that a file is not locked. **Solution:** `!isLocked`

### Solved coding challenge

A library visitor may borrow a book when their account is active and either their membership is current or they have a valid day pass.

```java
class BorrowRule {
    public static void main(String[] args) {
        boolean accountActive = true;
        boolean membershipCurrent = false;
        boolean hasDayPass = true;
        boolean mayBorrow = accountActive && (membershipCurrent || hasDayPass);

        System.out.println("May borrow: " + mayBorrow);
    }
}
```

| [Previous: Compare Values Correctly](026-compare-values-correctly.md) | [All chapters](../README.md) | [Next: Understand Operator Precedence](028-understand-operator-precedence.md) |
| --- | :---: | ---: |
## References

- [Boolean operators](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
