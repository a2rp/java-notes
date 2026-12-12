# 139 - Build Java Projects with Maven

**Course section:** Section 21 - Java streams, testing, builds, and modern syntax

**Prerequisites:** Chapter 138-test-java-code-with-junit - Test Java Code with JUnit

**Core idea:** Use Maven to describe a Java project, resolve declared dependencies, run build phases, and package repeatable output.

| [Previous: Test Java Code with JUnit](138-test-java-code-with-junit.md) | [All chapters](../README.md) | [Next: Use Modern Java Language Features](140-use-modern-java-language-features.md) |
| --- | :---: | ---: |

## Project layout and pom.xml

A standard Maven project keeps production source in `src/main/java`, test source in `src/test/java`, and project configuration in `pom.xml`. The POM names the project, sets compiler properties, declares dependencies, and can configure plugins.

Maven's conventional layout lets tools find files without custom path settings.

## Run the build lifecycle

Common commands include `mvn compile`, `mvn test`, `mvn package`, and `mvn clean`. The `package` phase runs earlier phases first, then creates an artifact such as a JAR. Maven downloads declared dependencies into its local repository when needed.

## Declare versions and inspect failures

Set a Java release target explicitly so the compiler uses the intended language level. Declare dependency versions rather than relying on accidental machine state. Read the first meaningful compiler or test failure in the build output.

A build tool automates steps; it does not eliminate the need to understand compiler errors and tests.

## Solved review questions

1. **Where is the Maven project configuration stored?**

   In `pom.xml` at the project root.

2. **Where do production Java source files normally live?**

   `src/main/java`.

3. **What does mvn package do?**

   It runs earlier lifecycle phases and packages the project artifact, typically a JAR.

## Solved exercises

1. **Which command compiles test code and runs tests?**

   `mvn test`.

2. **Where should a JUnit test class go?**

   Under `src/test/java`.

3. **Why specify the compiler release?**

   To make the language and API target explicit and consistent.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
package demo;

public class Main {
    static int totalPrice(int unitPrice, int quantity) {
        if (unitPrice < 0 || quantity < 0) {
            throw new IllegalArgumentException("values must not be negative");
        }
        return unitPrice * quantity;
    }

    public static void main(String[] args) {
        System.out.println(totalPrice(12, 3));
    }
}
```

| [Previous: Test Java Code with JUnit](138-test-java-code-with-junit.md) | [All chapters](../README.md) | [Next: Use Modern Java Language Features](140-use-modern-java-language-features.md) |
| --- | :---: | ---: |
## References

- [Maven getting started guide](https://maven.apache.org/guides/getting-started/)
