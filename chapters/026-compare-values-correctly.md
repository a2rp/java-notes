# 026 - Compare Values Correctly

**Course section:** Expressions and operators  
**Prerequisites:** Chapter 025 - Update Values with Assignment Operators  
**Core idea:** Use expressions to calculate values and make Java conditions clear.

| [Previous: Update Values with Assignment Operators](025-update-values-with-assignment-operators.md) | [All chapters](../README.md) | [Next: Combine Conditions with Logical Operators](027-combine-conditions-with-logical-operators.md) |
| --- | :---: | ---: |

## 1. Compare numbers

Comparison operators return a boolean: less than `<`, greater than `>`, less-or-equal `<=`, greater-or-equal `>=`, equal `==`, and not equal `!=`.

```java
int age = 18;
System.out.println(age >= 18); // true
System.out.println(age == 21); // false
```

Do not confuse comparison `==` with assignment `=`.

## 2. Compare primitive values

For primitive values, `==` checks whether the values are equal.

```java
int first = 7;
int second = 7;
boolean same = first == second;
```

## 3. Compare strings by content

For strings, use `.equals()` to check matching text. `==` checks reference identity, not textual content.

```java
String answer = "yes";
boolean accepted = answer.equals("yes");
```

Use `equalsIgnoreCase` if the task should ignore letter case.

### Solved review questions

1. What value type does `age >= 18` produce? **Answer:** boolean.
2. Which operator means not equal? **Answer:** `!=`.
3. How should two string contents be compared? **Answer:** With `.equals()`.

### Solved exercises

1. Test whether 12 equals 12. **Solution:** `boolean same = 12 == 12;`
2. Test whether a score is below 50. **Solution:** `boolean needsHelp = score < 50;`
3. Check whether a name is "Mina". **Solution:** `name.equals("Mina")`

### Solved coding challenge

Compare a score with a passing score and print the result.

```java
class PassCheck {
    public static void main(String[] args) {
        int score = 74;
        int passingScore = 60;
        boolean passed = score >= passingScore;

        System.out.println("Passed: " + passed);
    }
}
```

| [Previous: Update Values with Assignment Operators](025-update-values-with-assignment-operators.md) | [All chapters](../README.md) | [Next: Combine Conditions with Logical Operators](027-combine-conditions-with-logical-operators.md) |
| --- | :---: | ---: |
## References

- [Java relational operators](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html)
