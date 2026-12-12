# 042 - Combine Conditions with Logical Tests

**Course section:** Conditions and decisions  
**Prerequisites:** Chapter 041 - Organize Nested if Conditions  
**Core idea:** Turn real requirements into conditions that are clear and predictable.

| [Previous: Organize Nested if Conditions](041-organize-nested-if-conditions.md) | [All chapters](../README.md) | [Next: Make Real-Life Decisions with Conditions](043-make-real-life-decisions-with-conditions.md) |
| --- | :---: | ---: |

## 1. Use && when every requirement matters

An AND condition requires each joined expression to be true.

```java
int age = 21;
boolean hasId = true;
boolean canEnter = age >= 18 && hasId;
```

## 2. Use || when either option is enough

An OR condition is true when at least one expression is true.

```java
boolean isStaff = false;
boolean hasInvitation = true;
boolean canUseRoom = isStaff || hasInvitation;
```

## 3. Combine AND and OR with parentheses

Parentheses make grouped rules explicit. Java evaluates `&&` before `||`, but parenthesize to communicate the intended grouping.

```java
boolean hasAccess = accountActive && (isMember || hasGuestPass);
```

## 4. Short-circuiting can protect a reference

With `&&`, Java skips the right side if the left is false. This can prevent calling a method on a null reference, provided the null check is first.

```java
String name = null;
if (name != null && name.length() > 0) {
    System.out.println(name);
}
```

### Solved review questions

1. Which operator requires both sides true? **Answer:** `&&`.
2. Which operator accepts either true side? **Answer:** `||`.
3. Why check a reference for null before calling a method? **Answer:** To avoid a NullPointerException.

### Solved exercises

1. Require age 16+ and permission. **Solution:** `age >= 16 && hasPermission`.
2. Allow a staff member or a current member. **Solution:** `isStaff || isCurrentMember`.
3. Allow a member or pass holder only when the room is open. **Solution:** `roomOpen && (isMember || hasPass)`.

### Solved coding challenge

Determine whether a learner may submit work: the account must be active and either the deadline has not passed or an extension was granted.

```java
class SubmissionRule {
    public static void main(String[] args) {
        boolean accountActive = true;
        boolean beforeDeadline = false;
        boolean extensionGranted = true;
        boolean maySubmit = accountActive && (beforeDeadline || extensionGranted);

        System.out.println("May submit: " + maySubmit);
    }
}
```

| [Previous: Organize Nested if Conditions](041-organize-nested-if-conditions.md) | [All chapters](../README.md) | [Next: Make Real-Life Decisions with Conditions](043-make-real-life-decisions-with-conditions.md) |
| --- | :---: | ---: |
## References

- [Conditional-and and conditional-or operators](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
