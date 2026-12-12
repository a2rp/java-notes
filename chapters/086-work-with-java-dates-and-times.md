# 086 - Work with Java Dates and Times

**Course section:** Enums and useful Java APIs  
**Prerequisites:** Chapter 085 - Read Console Input with Scanner  
**Core idea:** Use Java's built-in types and APIs to represent choices, input, and dates safely.

| [Previous: Read Console Input with Scanner](085-read-console-input-with-scanner.md) | [All chapters](../README.md) |
| --- | :---: |

## 1. Prefer java.time for modern programs

Java's `java.time` package provides clear types for dates, times, and time zones. Use `LocalDate` for a calendar date without a time zone.

```java
import java.time.LocalDate;

LocalDate today = LocalDate.now();
LocalDate launchDay = LocalDate.of(2026, 12, 6);
System.out.println(today);
System.out.println(launchDay);
```

## 2. Represent a time or date-time

Use `LocalTime` for a wall-clock time without a date and `LocalDateTime` for a date and time without a time zone.

```java
import java.time.LocalDateTime;
import java.time.LocalTime;

LocalTime opening = LocalTime.of(9, 30);
LocalDateTime appointment = LocalDateTime.of(2026, 12, 6, 9, 30);
```

For a real-world instant tied to a time zone, use `Instant`, `ZonedDateTime`, or `OffsetDateTime` as appropriate.

## 3. Parse, format, and calculate

ISO dates can be parsed with `LocalDate.parse`. Use `DateTimeFormatter` for custom display. Date and time objects are immutable, so operations return a new value.

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

LocalDate dueDate = LocalDate.parse("2026-12-20");
LocalDate reminder = dueDate.minusDays(3);
String display = dueDate.format(DateTimeFormatter.ofPattern("dd MMM uuuu"));
```

## 4. Understand older Date APIs

`java.util.Date` and `Calendar` are older APIs that may appear in existing code. For new code, `java.time` types are generally clearer and safer.

### Solved review questions

1. Which type represents a date without a time? **Answer:** `LocalDate`.
2. Does adding days change an existing LocalDate object? **Answer:** No. It returns a new LocalDate.
3. Which type represents a time-zone-aware date and time? **Answer:** For example, `ZonedDateTime`.

### Solved exercises

1. Create December 25, 2026. **Solution:** `LocalDate.of(2026, 12, 25)`.
2. Parse an ISO date string. **Solution:** `LocalDate.parse("2026-12-20")`.
3. Get the date one week later. **Solution:** `date.plusWeeks(1)`.

### Solved coding challenge

Create a due date, calculate a reminder three days earlier, and print both in a readable format.

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

class ReminderDate {
    public static void main(String[] args) {
        LocalDate dueDate = LocalDate.of(2026, 12, 20);
        LocalDate reminderDate = dueDate.minusDays(3);
        DateTimeFormatter format = DateTimeFormatter.ofPattern("dd MMM uuuu");

        System.out.println("Reminder: " + reminderDate.format(format));
        System.out.println("Due: " + dueDate.format(format));
    }
}
```

| [Previous: Read Console Input with Scanner](085-read-console-input-with-scanner.md) | [All chapters](../README.md) |
| --- | :---: |
## References

- [Date Time API](https://dev.java/learn/date-time/)
