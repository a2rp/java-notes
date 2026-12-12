# 142 - Format and Parse Java Dates and Times

**Course section:** Section 22 - Applied Java development

**Prerequisites:** Chapter 141-manage-concurrent-tasks-safely - Manage Concurrent Tasks Safely

**Core idea:** Use java.time types that match the information needed, and format or parse them with an explicit formatter and time zone.

| [Previous: Manage Concurrent Tasks Safely](141-manage-concurrent-tasks-safely.md) | [All chapters](../README.md) | [Next: Connect Java to Databases with JDBC](143-connect-java-to-databases-with-jdbc.md) |
| --- | :---: | ---: |

## Choose the right time type

`LocalDate` represents a calendar date without a time or zone. `LocalDateTime` combines a date and wall-clock time but still has no zone. `Instant` represents a point on the UTC timeline. `ZonedDateTime` includes a region time zone and its daylight-saving rules.

## Parse and format deliberately

Use `DateTimeFormatter` to parse and format known patterns. `DateTimeFormatter.ISO_LOCAL_DATE` handles ISO dates such as `2026-12-06`. A custom formatter can parse a documented format, but invalid input throws DateTimeParseException.

Prefer immutable java.time objects over the older mutable Date and Calendar APIs for new code.

## Do arithmetic with date methods

Use operations such as `plusDays`, `minusMonths`, `withDayOfMonth`, and `Period.between`. For elapsed time between timestamps, use Duration or compare Instants. For a global event, store an Instant and convert to the viewer's zone for display.

## Solved review questions

1. **Does LocalDateTime include a time zone?**

   No.

2. **Which type represents an exact UTC timeline point?**

   Instant.

3. **What can parsing an invalid date string throw?**

   DateTimeParseException.

## Solved exercises

1. **Parse `2026-12-06` as a date.**

   Use `LocalDate.parse("2026-12-06")`.

2. **Add seven days to a LocalDate.**

   Call `date.plusDays(7)`.

3. **Which type should represent a meeting in a named region such as Europe/Paris?**

   ZonedDateTime.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

class DateFormatting {
    public static void main(String[] args) {
        DateTimeFormatter inputFormat = DateTimeFormatter.ofPattern("dd/MM/uuuu");
        LocalDate start = LocalDate.parse("06/12/2026", inputFormat);
        LocalDate due = start.plusDays(14);

        System.out.println("Start: " + start.format(DateTimeFormatter.ISO_LOCAL_DATE));
        System.out.println("Due: " + due.format(DateTimeFormatter.ofPattern("EEE, d MMM uuuu")));
    }
}
```

| [Previous: Manage Concurrent Tasks Safely](141-manage-concurrent-tasks-safely.md) | [All chapters](../README.md) | [Next: Connect Java to Databases with JDBC](143-connect-java-to-databases-with-jdbc.md) |
| --- | :---: | ---: |
## References

- [DateTimeFormatter API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html)
