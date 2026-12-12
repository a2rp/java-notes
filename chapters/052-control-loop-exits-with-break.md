# 052 - Control Loop Exits with break

**Course section:** Loops and arrays  
**Prerequisites:** Chapter 051 - Repeat Real-Life Tasks with for  
**Core idea:** Use repetition and loop control to solve common tasks clearly.

| [Previous: Repeat Real-Life Tasks with for](051-repeat-real-life-tasks-with-for.md) | [All chapters](../README.md) | [Next: Store Groups of Values in Arrays](053-store-groups-of-values-in-arrays.md) |
| --- | :---: | ---: |

## 1. Exit a loop early with break

The `break` statement immediately exits the nearest loop.

```java
for (int number = 1; number <= 10; number++) {
    if (number == 5) {
        break;
    }
    System.out.println(number);
}
```

This prints 1 through 4.

## 2. Search until a match appears

Break is useful when a search can stop after finding the first match.

```java
int[] ids = {14, 27, 35, 49};
int target = 35;
boolean found = false;
for (int id : ids) {
    if (id == target) {
        found = true;
        break;
    }
}
```

## 3. Difference from continue

`break` exits the loop. `continue` skips the rest of the current iteration and moves to the next one.

```java
for (int number = 1; number <= 5; number++) {
    if (number == 3) {
        continue;
    }
    System.out.println(number);
}
```

Use either only when it makes the loop easier to understand.

### Solved review questions

1. What does break exit? **Answer:** The nearest enclosing loop or switch.
2. Does continue exit the whole loop? **Answer:** No. It advances to the next iteration.
3. When is break useful in a search? **Answer:** When the needed match has already been found.

### Solved exercises

1. Stop a loop when a counter reaches 8. **Solution:** Use `if (counter == 8) break;`.
2. Skip printing multiples of 2. **Solution:** Use continue when `number % 2 == 0`.
3. Search an array for a target and stop after finding it. **Solution:** Set a found flag and break.

### Solved coding challenge

Find the first negative daily measurement and report its index.

```java
class FindNegative {
    public static void main(String[] args) {
        int[] readings = {4, 7, 3, -2, 9};
        int foundIndex = -1;
        for (int index = 0; index < readings.length; index++) {
            if (readings[index] < 0) {
                foundIndex = index;
                break;
            }
        }
        System.out.println("First negative index: " + foundIndex);
    }
}
```

| [Previous: Repeat Real-Life Tasks with for](051-repeat-real-life-tasks-with-for.md) | [All chapters](../README.md) | [Next: Store Groups of Values in Arrays](053-store-groups-of-values-in-arrays.md) |
| --- | :---: | ---: |
## References

- [break statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
