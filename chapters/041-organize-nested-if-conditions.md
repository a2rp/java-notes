# 041 - Organize Nested if Conditions

**Course section:** Conditions and decisions  
**Prerequisites:** Chapter 040 - Choose Values with the Ternary Operator  
**Core idea:** Turn real requirements into conditions that are clear and predictable.

| [Previous: Choose Values with the Ternary Operator](040-choose-values-with-the-ternary-operator.md) | [All chapters](../README.md) | [Next: Combine Conditions with Logical Tests](042-combine-conditions-with-logical-tests.md) |
| --- | :---: | ---: |

## 1. Put a decision inside another decision

A nested `if` is an if statement inside another if or else block. It is useful when the inner test matters only after the outer requirement passes.

```java
boolean accountActive = true;
boolean emailVerified = true;

if (accountActive) {
    if (emailVerified) {
        System.out.println("Account ready");
    }
}
```

## 2. Use nesting for dependent rules

For example, first check that a user is signed in, then check which page they may open.

```java
if (isSignedIn) {
    if (isAdmin) {
        System.out.println("Admin settings");
    } else {
        System.out.println("Member page");
    }
}
```

## 3. Keep nesting manageable

Deep nesting can become difficult to read. When conditions are independent, combine them with `&&`. For complicated rules, use well-named boolean variables or helper methods.

### Solved review questions

1. What is a nested if? **Answer:** An if statement inside another conditional block.
2. When is nesting useful? **Answer:** When an inner test is relevant only after an outer condition passes.
3. How can deep nesting be reduced? **Answer:** Combine clear conditions or extract a named helper.

### Solved exercises

1. Check for a non-empty cart, then check payment success. **Solution:** Put the payment condition inside `if (itemCount > 0)`.
2. Check that the user is signed in, then test admin access. **Solution:** Nest `if (isAdmin)` inside `if (isSignedIn)`.
3. Combine two independent requirements. **Solution:** `if (hasTicket && doorsOpen) { ... }`

### Solved coding challenge

Show a course lesson only if the learner has an active account; display a certificate message for graduates.

```java
class CourseAccess {
    public static void main(String[] args) {
        boolean accountActive = true;
        boolean courseComplete = true;

        if (accountActive) {
            System.out.println("Lesson content available");
            if (courseComplete) {
                System.out.println("Certificate available");
            }
        }
    }
}
```

| [Previous: Choose Values with the Ternary Operator](040-choose-values-with-the-ternary-operator.md) | [All chapters](../README.md) | [Next: Combine Conditions with Logical Tests](042-combine-conditions-with-logical-tests.md) |
| --- | :---: | ---: |
## References

- [if statements](https://dev.java/learn/language-basics/)
