# 143 - Connect Java to Databases with JDBC

**Course section:** Section 22 - Applied Java development

**Prerequisites:** Chapter 142-format-and-parse-java-dates-and-times - Format and Parse Java Dates and Times

**Core idea:** Use JDBC connections and prepared statements to send SQL safely, process results, and manage transactions.

| [Previous: Format and Parse Java Dates and Times](142-format-and-parse-java-dates-and-times.md) | [All chapters](../README.md) | [Next: Call HTTP APIs and Handle JSON](144-call-http-apis-and-handle-json.md) |
| --- | :---: | ---: |

## Connect through a JDBC driver

JDBC provides standard interfaces such as Connection, PreparedStatement, and ResultSet. A database vendor's JDBC driver implements communication for that database. Add the driver as a project dependency and obtain credentials from configuration or environment variables, not source code.

## Use parameterized SQL

Create a PreparedStatement with placeholders, then bind values with methods such as `setInt` and `setString`. This separates SQL structure from user-supplied data and helps prevent SQL injection. Do not build SQL by concatenating untrusted values.

Use try-with-resources to close connections, statements, and result sets.

## Read rows and manage transactions

Execute SELECT statements with `executeQuery` and inspect rows using `ResultSet.next()`. Use `executeUpdate` for INSERT, UPDATE, or DELETE statements. By default, JDBC connections commonly commit each statement; for a multi-step transaction, disable auto-commit, commit on success, and roll back on failure.

Catch or declare SQLException and give the caller useful context.

## Solved review questions

1. **What is a JDBC driver for?**

   It implements communication between JDBC APIs and a particular database.

2. **Why use PreparedStatement parameters?**

   They keep user values separate from SQL syntax and reduce injection risk.

3. **How do you read the next ResultSet row?**

   Call `resultSet.next()`.

## Solved exercises

1. **Which method runs a SELECT query?**

   `executeQuery()`.

2. **Which method is commonly used for INSERT or UPDATE?**

   `executeUpdate()`.

3. **What should a transaction do after a failure in a multi-step update?**

   Roll back the transaction when appropriate.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Optional;

class MemberRepository {
    static Optional<String> findName(Connection connection, int memberId) throws SQLException {
        String sql = "SELECT name FROM members WHERE id = ?";
        try (PreparedStatement statement = connection.prepareStatement(sql)) {
            statement.setInt(1, memberId);
            try (ResultSet results = statement.executeQuery()) {
                if (results.next()) {
                    return Optional.of(results.getString("name"));
                }
                return Optional.empty();
            }
        }
    }

    public static void main(String[] args) {
        System.out.println("Pass a configured JDBC Connection to findName.");
    }
}
```

| [Previous: Format and Parse Java Dates and Times](142-format-and-parse-java-dates-and-times.md) | [All chapters](../README.md) | [Next: Call HTTP APIs and Handle JSON](144-call-http-apis-and-handle-json.md) |
| --- | :---: | ---: |
## References

- [JDBC basics](https://docs.oracle.com/javase/tutorial/jdbc/basics/)
