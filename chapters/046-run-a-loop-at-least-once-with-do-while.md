# 046 - Run a Loop at Least Once with do-while

**Course section:** Loops and arrays  
**Prerequisites:** Chapter 045 - Repeat Work with while  
**Core idea:** Repeat instructions safely while tracking progress toward a stopping point.

| [Previous: Repeat Work with while](045-repeat-work-with-while.md) | [All chapters](../README.md) | [Next: Repeat Real-Life Tasks with while](047-repeat-real-life-tasks-with-while.md) |
| --- | :---: | ---: |

## 1. Check the condition after the body

A `do-while` loop runs its body first and checks the condition afterward. It always runs at least once.

```java
int attempt = 1;
do {
    System.out.println("Attempt " + attempt);
    attempt++;
} while (attempt <= 3);
```

Notice the semicolon after the while condition.

## 2. Compare with while

A while loop can skip its body when the condition starts false. A do-while loop still runs once.

```java
int value = 5;
while (value < 5) {
    System.out.println("while");
}
do {
    System.out.println("do-while runs once");
} while (value < 5);
```

## 3. Pick it for one initial action

Use do-while when an action must happen before the first check, such as showing a menu once before deciding whether to show it again.

### Solved review questions

1. Does do-while check before or after its body? **Answer:** After.
2. How many times does a do-while run at minimum? **Answer:** Once.
3. What punctuation follows the while condition in a do-while loop? **Answer:** A semicolon.

### Solved exercises

1. Print a prompt at least once. **Solution:** Put the print in a do block, followed by the continuation condition.
2. Use do-while for three attempts. **Solution:** Start at 1, increment inside, continue while attempt is at most 3.
3. What happens when the condition starts false? **Solution:** The body still runs one time.

### Solved coding challenge

Display a menu three times using a do-while loop.

```java
class MenuLoop {
    public static void main(String[] args) {
        int displayCount = 0;
        do {
            System.out.println("1. View lessons");
            displayCount++;
        } while (displayCount < 3);
    }
}
```

| [Previous: Repeat Work with while](045-repeat-work-with-while.md) | [All chapters](../README.md) | [Next: Repeat Real-Life Tasks with while](047-repeat-real-life-tasks-with-while.md) |
| --- | :---: | ---: |
## References

- [do statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
