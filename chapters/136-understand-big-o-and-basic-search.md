# 136 - Understand Big O and Basic Search

**Course section:** Section 20 - Core Java extensions

**Prerequisites:** Chapter 135-work-with-java-queues-and-priority-queues - Work with Java Queues and Priority Queues

**Core idea:** Estimate how an algorithm's work grows with input size, then select a correct search method for the data.

| [Previous: Work with Java Queues and Priority Queues](135-work-with-java-queues-and-priority-queues.md) | [All chapters](../README.md) | [Next: Process Collections with Java Streams](137-process-collections-with-java-streams.md) |
| --- | :---: | ---: |

## Read common growth rates

Big O describes how work or memory grows as input size increases, ignoring constants and smaller terms. O(1) is constant work, O(log n) grows slowly, O(n) scans items once, O(n log n) is common for efficient comparison sorting, and O(n²) often comes from nested full scans.

Big O is a growth model, not a stopwatch prediction. Real performance also depends on data, hardware, and implementation.

## Linear search

Linear search checks items from beginning to end and works on unsorted data. In the worst case it checks every item, so its time complexity is O(n).

## Binary search needs sorted input

Binary search compares with the middle item and discards half the remaining range each step. It takes O(log n) comparisons, but the input must already be sorted using the same ordering. Java provides `Collections.binarySearch` and `Arrays.binarySearch` for appropriate sorted data.

## Solved review questions

1. **What is linear search's worst-case time growth?**

   O(n).

2. **What condition must hold before binary search?**

   The data must be sorted according to the same ordering.

3. **Does O(n) say the exact number of milliseconds?**

   No. It describes growth as input size changes.

## Solved exercises

1. **Which search works on an unsorted array without preprocessing?**

   Linear search.

2. **For 1,024 sorted items, roughly how many halving steps does binary search need?**

   About 10, because 2^10 is 1,024.

3. **What is the time complexity of two nested loops each visiting n values?**

   Typically O(n²).

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
class SearchMethods {
    static int linearSearch(int[] values, int target) {
        for (int index = 0; index < values.length; index++) {
            if (values[index] == target) return index;
        }
        return -1;
    }

    static int binarySearch(int[] sortedValues, int target) {
        int low = 0;
        int high = sortedValues.length - 1;
        while (low <= high) {
            int middle = low + (high - low) / 2;
            if (sortedValues[middle] == target) return middle;
            if (sortedValues[middle] < target) low = middle + 1;
            else high = middle - 1;
        }
        return -1;
    }

    public static void main(String[] args) {
        int[] unsorted = {8, 3, 12, 5};
        int[] sorted = {3, 5, 8, 12};
        System.out.println(linearSearch(unsorted, 12));
        System.out.println(binarySearch(sorted, 12));
    }
}
```

| [Previous: Work with Java Queues and Priority Queues](135-work-with-java-queues-and-priority-queues.md) | [All chapters](../README.md) | [Next: Process Collections with Java Streams](137-process-collections-with-java-streams.md) |
| --- | :---: | ---: |
## References

- [Algorithms and data structures in Java](https://dev.java/learn/api/collections-framework/)
