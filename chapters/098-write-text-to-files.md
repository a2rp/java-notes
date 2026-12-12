# 098 - Write Text to Files

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 097-create-files-and-directories - Create Files and Directories

**Core idea:** Write text with an explicit character set and choose whether to create, replace, or append to a file.

| [Previous: Create Files and Directories](097-create-files-and-directories.md) | [All chapters](../README.md) | [Next: Understand Java I/O Streams](101-understand-java-io-streams.md) |
| --- | :---: | ---: |

## Write a complete string

Since Java 11, `Files.writeString(path, text, UTF_8)` writes text using the specified encoding. Without options, the method creates a missing file or truncates an existing file before writing.

Use an explicit charset such as `StandardCharsets.UTF_8` so text is interpreted consistently across systems.

## Append instead of replacing

Pass `StandardOpenOption.CREATE` and `StandardOpenOption.APPEND` to add content at the end. `CREATE` allows a missing file to be made. For replacement, `CREATE` with `TRUNCATE_EXISTING` makes the intention explicit.

Choose append only when preserving existing content is intended; otherwise repeated runs can duplicate data.

## Write multiple lines safely

Build content with line breaks or use a buffered writer for incremental output. A `StringBuilder` is useful when preparing several lines before one write. File operations can throw `IOException`, which should be handled meaningfully.

## Solved review questions

1. **What does the default Files.writeString behavior do to an existing file?**

   It truncates the file before writing the new string.

2. **Which option adds text without replacing existing content?**

   `StandardOpenOption.APPEND`, usually combined with `CREATE`.

3. **Why specify UTF-8?**

   It makes text encoding behavior explicit and portable.

## Solved exercises

1. **Write `Hello` to a new file or replace its old contents.**

   Use `Files.writeString(path, "Hello", StandardCharsets.UTF_8)`.

2. **Append a newline and `Done` to an existing file.**

   Use `Files.writeString(path, System.lineSeparator() + "Done", UTF_8, CREATE, APPEND)`.

3. **Which exception commonly needs handling for a file write?**

   IOException.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

class WriteNotes {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("write-notes-");
        Path file = folder.resolve("notes.txt");

        Files.writeString(file, "First note", StandardCharsets.UTF_8);
        Files.writeString(
            file,
            System.lineSeparator() + "Second note",
            StandardCharsets.UTF_8,
            StandardOpenOption.CREATE,
            StandardOpenOption.APPEND
        );

        System.out.println(Files.readString(file, StandardCharsets.UTF_8));
        Files.deleteIfExists(file);
        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Create Files and Directories](097-create-files-and-directories.md) | [All chapters](../README.md) | [Next: Understand Java I/O Streams](101-understand-java-io-streams.md) |
| --- | :---: | ---: |
## References

- [Files.writeString()](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html)
