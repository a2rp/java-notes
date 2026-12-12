# 056 - Organize Grid Data in Two-Dimensional Arrays

**Course section:** Java arrays  
**Prerequisites:** Chapter 055 - Use Arrays in Practical Programs  
**Core idea:** Organize related values and process them safely with indexes and loops.

| [Previous: Use Arrays in Practical Programs](055-use-arrays-in-practical-programs.md) | [All chapters](../README.md) |
| --- | :---: |

## 1. Arrays of arrays

A two-dimensional array is an array whose elements are themselves arrays. It is often used for grids, schedules, and tables.

```java
int[][] seats = {
    {1, 0, 1},
    {0, 1, 1}
};
```

The first index selects a row; the second selects a column.

```java
System.out.println(seats[0][2]); // 1
seats[1][0] = 1;
```

## 2. Read rows and columns

Each row has its own `length`. For a rectangular array, all rows have the same number of columns.

```java
for (int row = 0; row < seats.length; row++) {
    for (int column = 0; column < seats[row].length; column++) {
        System.out.print(seats[row][column] + " ");
    }
    System.out.println();
}
```

## 3. Arrays can be jagged

Java does not require every nested array to have the same length. Such an array is called jagged.

```java
int[][] stepsByDay = {
    {3, 4},
    {5, 6, 7},
    {8}
};
```

Use each row's own length when iterating.

## 4. Choose meaningful dimensions

A grid can model rows and columns, but names such as row and column make index meaning clearer. Check both indexes against their matching array lengths.

### Solved review questions

1. What does the first index select? **Answer:** A row in a two-dimensional array.
2. What does `matrix[row].length` provide? **Answer:** The number of elements in that row.
3. Must all rows have equal lengths? **Answer:** No. Java supports jagged arrays.

### Solved exercises

1. Read row 2, column 1 from a 2D array. **Solution:** `grid[1][0]`.
2. Print all values in a matrix. **Solution:** Use a nested loop and bound the inner loop by `grid[row].length`.
3. Create a 2-row array with 3 columns each. **Solution:** `int[][] grid = new int[2][3];`

### Solved coding challenge

Calculate the total seats and occupied seats in a small room layout where 1 means occupied.

```java
class RoomLayout {
    public static void main(String[] args) {
        int[][] seats = {
            {1, 0, 1},
            {0, 1, 0}
        };
        int totalSeats = 0;
        int occupiedSeats = 0;

        for (int row = 0; row < seats.length; row++) {
            for (int column = 0; column < seats[row].length; column++) {
                totalSeats++;
                if (seats[row][column] == 1) {
                    occupiedSeats++;
                }
            }
        }

        System.out.println("Total seats: " + totalSeats);
        System.out.println("Occupied seats: " + occupiedSeats);
    }
}
```

| [Previous: Use Arrays in Practical Programs](055-use-arrays-in-practical-programs.md) | [All chapters](../README.md) |
| --- | :---: |
## References

- [Multidimensional arrays](https://docs.oracle.com/javase/specs/jls/se25/html/jls-10.html)
