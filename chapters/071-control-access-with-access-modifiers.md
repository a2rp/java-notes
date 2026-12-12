# 071 - Control Access with Access Modifiers

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 070 - Refer to the Current Object with this  
**Core idea:** Design objects with meaningful state, behavior, and controlled access.

| [Previous: Refer to the Current Object with this](070-refer-to-the-current-object-with-this.md) | [All chapters](../README.md) | [Next: Use Non-Access Modifiers](072-use-non-access-modifiers.md) |
| --- | :---: | ---: |

## 1. Why access matters

Access modifiers control which code can use a class, field, constructor, or method. Good access boundaries make a program easier to maintain.

## 2. The four member access levels

- `public` is accessible from any package.
- `protected` is accessible within its package and by subclasses under Java's protected-access rules.
- No modifier, called package-private, allows access within the same package.
- `private` allows access only within the declaring top-level class.

```java
class Account {
    public String owner;
    protected String category;
    int internalCode; // package-private
    private double balance;
}
```

Avoid making fields public when callers should use methods to preserve rules.

## 3. Top-level class access

A top-level class can be `public` or package-private. It cannot be declared `private` or `protected`. A public top-level class normally belongs in a file with the same name.

## 4. Choose the narrowest useful access

Expose the members that other code needs. Keep implementation details private or package-private when possible.

### Solved review questions

1. Which modifier gives access only inside its declaring class? **Answer:** `private`.
2. What is the default member access when no modifier is written? **Answer:** Package-private.
3. Can a top-level class be private? **Answer:** No.

### Solved exercises

1. Mark a helper method accessible only inside its class. **Solution:** `private`.
2. Mark a class available across packages. **Solution:** `public class`.
3. What access allows other classes in the same package? **Answer:** Package-private.

### Solved coding challenge

Create an account with a private balance and a public method to display it without exposing the field directly.

```java
class SafeAccount {
    private double balance;

    SafeAccount(double startingBalance) {
        balance = startingBalance;
    }

    public void printBalance() {
        System.out.println("Balance: $" + balance);
    }
}

class AccountDemo {
    public static void main(String[] args) {
        SafeAccount account = new SafeAccount(125.00);
        account.printBalance();
    }
}
```

| [Previous: Refer to the Current Object with this](070-refer-to-the-current-object-with-this.md) | [All chapters](../README.md) | [Next: Use Non-Access Modifiers](072-use-non-access-modifiers.md) |
| --- | :---: | ---: |
## References

- [Access control](https://docs.oracle.com/javase/specs/jls/se25/html/jls-6.html)
