# 045 - Repeat Work with while

**Course section:** Loops and arrays  
**Prerequisites:** Chapter 044 - Choose a Case with switch  
**Core idea:** Repeat instructions safely while tracking progress toward a stopping point.

| [Previous: Choose a Case with switch](044-choose-a-case-with-switch.md) | [All chapters](../README.md) | [Next: Run a Loop at Least Once with do-while](046-run-a-loop-at-least-once-with-do-while.md) |
| --- | :---: | ---: |

## 1. Repeat while a condition is true

A `while` loop checks its condition before each iteration. If the condition is false initially, its body runs zero times.

```java
int count = 1;
while (count <= 4) {
    System.out.println(count);
    count++;
}
```

## 2. Make progress toward stopping

A loop needs a condition that can eventually become false. Update the state used by the condition.

```java
int remaining = 3;
while (remaining > 0) {
    System.out.println("Remaining: " + remaining);
    remaining--;
}
```

If the update is missing, the loop may never stop.

## 3. Use while when repetitions are not fixed

A while loop is useful when the number of iterations depends on a condition, such as repeatedly processing until a value reaches a target.

### Solved review questions

1. When is a while condition checked? **Answer:** Before each iteration.
2. Can the body run zero times? **Answer:** Yes.
3. What prevents an accidental endless loop? **Answer:** Make progress toward a condition that eventually becomes false.

### Solved exercises

1. Print numbers 1 through 5 with while. **Solution:** Start at 1, loop while `number <= 5`, increment each time.
2. Count down from 3. **Solution:** Start at 3, continue while positive, decrement.
3. Print "Ready" while a counter is below 2. **Solution:** Use a counter that starts at 0 and increments inside the loop.

### Solved coding challenge

Count how many times a balance can pay a 7-unit fee before falling below the fee.

```java
class FeeCounter {
    public static void main(String[] args) {
        int balance = 25;
        int fee = 7;
        int payments = 0;

        while (balance >= fee) {
            balance -= fee;
            payments++;
        }
        System.out.println("Payments: " + payments);
        System.out.println("Remaining: " + balance);
    }
}
```

| [Previous: Choose a Case with switch](044-choose-a-case-with-switch.md) | [All chapters](../README.md) | [Next: Run a Loop at Least Once with do-while](046-run-a-loop-at-least-once-with-do-while.md) |
| --- | :---: | ---: |
## References

- [while statement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html)
