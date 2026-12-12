# 053 - Store Groups of Values in Arrays

**Course section:** Java arrays  
**Prerequisites:** Chapter 052 - Control Loop Exits with break  
**Core idea:** Organize related values and process them safely with indexes and loops.

| [Previous: Control Loop Exits with break](052-control-loop-exits-with-break.md) | [All chapters](../README.md) | [Next: Process Array Elements with Loops](054-process-array-elements-with-loops.md) |
| --- | :---: | ---: |

## 1. Create an array

An array stores a fixed number of values of one declared type. Use square brackets in the type and provide the values inside braces.

```java
int[] scores = {78, 91, 84};
String[] names = {"Ava", "Noah", "Mina"};
```

## 2. Access an item by index

Array indexes begin at zero. For an array of length three, valid indexes are 0, 1, and 2.

```java
int[] scores = {78, 91, 84};
System.out.println(scores[0]); // 78
scores[1] = 95;
```

An invalid index causes `ArrayIndexOutOfBoundsException`.

## 3. Fixed length and default values

An array's length is fixed after creation. The `length` field gives its size; it is not a method.

```java
int[] values = new int[4];
System.out.println(values.length); // 4
```

New primitive arrays receive default values such as zero or false. Reference arrays receive null elements.

## 4. Declare before assigning

You can create an array with a chosen length and fill its positions later.

```java
String[] tasks = new String[2];
tasks[0] = "Read";
tasks[1] = "Practice";
```

For a variable with no array value yet, it can be declared as `int[] values;` and assigned an array later.

### Solved review questions

1. What index is the first array item? **Answer:** 0.
2. Is array `length` a method? **Answer:** No, it is a field.
3. Can an array grow after creation? **Answer:** No, its length is fixed.

### Solved exercises

1. Create an array with 3, 6, and 9. **Solution:** `int[] values = {3, 6, 9};`
2. Read the second item from `values`. **Solution:** `values[1]`.
3. Create five empty integer positions. **Solution:** `int[] counts = new int[5];`

### Solved coding challenge

Create an array of four temperatures, update one entry, and print its size and final entry.

```java
class TemperatureLog {
    public static void main(String[] args) {
        double[] temperatures = {18.5, 20.0, 19.25, 17.75};
        temperatures[2] = 21.0;

        System.out.println("Readings: " + temperatures.length);
        System.out.println("Updated reading: " + temperatures[2]);
    }
}
```

| [Previous: Control Loop Exits with break](052-control-loop-exits-with-break.md) | [All chapters](../README.md) | [Next: Process Array Elements with Loops](054-process-array-elements-with-loops.md) |
| --- | :---: | ---: |
## References

- [Arrays in Java](https://dev.java/learn/language-basics/)
