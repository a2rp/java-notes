# 145 - Log and Document Java Programs

**Course section:** Section 22 - Applied Java development

**Prerequisites:** Chapter 144 - Call HTTP APIs and Handle JSON

**Core idea:** Record useful runtime events with logging levels and explain public APIs with Javadoc comments.

| [Previous: Call HTTP APIs and Handle JSON](144-call-http-apis-and-handle-json.md) | [All chapters](../README.md) | [Next: Organize Java Code with Modules](146-organize-java-code-with-modules.md) |
| --- | :---: | ---: |

## Use a logger instead of scattered print calls

`System.out.println` is useful for small demonstrations. In an application, a logger lets you label messages with severity, include context, and configure which messages are shown. The JDK includes `java.util.logging`; projects may also use libraries such as SLF4J with a logging implementation.

```java
import java.util.logging.Logger;

class AccountService {
    private static final Logger LOGGER = Logger.getLogger(AccountService.class.getName());

    void loadAccount(int accountId) {
        LOGGER.info(() -> "Loading account " + accountId);
    }
}
```

Avoid logging passwords, access tokens, payment details, or other sensitive values. Include identifiers that help diagnose a problem, but keep personal data out unless there is a clear need and suitable protection.

## Choose useful logging levels

Common JDK levels include `SEVERE`, `WARNING`, `INFO`, `CONFIG`, `FINE`, and `FINER`. Use a level that reflects the event. A failure that prevents an operation may be severe; an unusual but recoverable condition may be a warning; normal milestones may be informational. Detailed diagnostics belong at lower levels so they can be enabled when investigating a problem.

Do not log and swallow exceptions. Either handle an error meaningfully or log relevant context and propagate it. Avoid duplicate logs at every layer, which make one failure appear many times.

## Document public APIs with Javadoc

Javadoc comments begin with `/**` and describe a declaration. Use tags such as `@param`, `@return`, and `@throws` to explain a method's contract. Describe behavior and constraints that a caller needs to know, not merely repeat the method name.

```java
/** Calculates the total price after applying a percentage discount. */
static double discountedPrice(double price, double discountPercent) {
    return price * (1 - discountPercent / 100);
}
```

For reusable code, document parameters, return values, valid ranges, and exceptions. Javadoc can be generated with the `javadoc` tool.

## Solved review questions

1. **Why use logging instead of only `println`?**

   Logging provides levels, configurable output, and contextual records that are easier to manage in a running application.

2. **Which JDK logger level can report a recoverable concern?**

   `WARNING` is commonly used for an unusual condition that does not stop the program.

3. **Which Javadoc tags describe inputs and outputs?**

   `@param` describes a parameter and `@return` describes a returned value.

## Solved exercises

1. **Choose a level for a routine successful startup message.**

   `INFO` is a reasonable choice.

2. **Choose a level for detailed troubleshooting data.**

   `FINE` or a more detailed level such as `FINER` can be used, depending on how much detail is needed.

3. **What should a method's Javadoc explain?**

   Its behavior and contract, including meaningful parameter requirements, return behavior, and exceptions where relevant.

## Solved coding challenge

Create a documented method and log a successful calculation using the JDK logger.

```java
import java.util.logging.Logger;

/** Demonstrates basic API documentation and application logging. */
class DocumentAndLog {
    private static final Logger LOGGER = Logger.getLogger(DocumentAndLog.class.getName());

    /** Returns the sum of two integer values.
     * @param first the first value
     * @param second the second value
     * @return the sum of the values
     */
    static int add(int first, int second) {
        return first + second;
    }

    public static void main(String[] args) {
        int result = add(12, 8);
        LOGGER.info(() -> "Calculation completed: " + result);
    }
}
```

| [Previous: Call HTTP APIs and Handle JSON](144-call-http-apis-and-handle-json.md) | [All chapters](../README.md) | [Next: Organize Java Code with Modules](146-organize-java-code-with-modules.md) |
| --- | :---: | ---: |
## References

- [System.Logger API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/System.Logger.html)
