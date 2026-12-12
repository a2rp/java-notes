# 105 - Write Text with BufferedWriter

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 104-read-text-efficiently-with-bufferedreader - Read Text with BufferedReader

**Core idea:** Write decoded text efficiently with BufferedWriter, a chosen charset, and explicit create, replace, or append behavior.

| [Previous: Read Text with BufferedReader](104-read-text-efficiently-with-bufferedreader.md) | [All chapters](../README.md) |
| --- | :---: |

## Wrap a writer with buffering

`BufferedWriter` wraps a `Writer` and buffers characters before sending them to the destination. For a file, `Files.newBufferedWriter(path, UTF_8)` creates a buffered writer that uses the selected charset.

Declare a writer in try-with-resources so it closes automatically. Closing also flushes any buffered characters.

## Write lines clearly

Use `write(text)` to add characters and `newLine()` to add the platform's line separator. The writer does not add a newline automatically.

```java
writer.write("First line");
writer.newLine();
writer.write("Second line");
```

For a short complete message, `Files.writeString` may be simpler. BufferedWriter is helpful when generating text piece by piece or line by line.

## Choose file options deliberately

`Files.newBufferedWriter` creates or truncates an existing file by default. Pass `CREATE` and `APPEND` to add to the end, or use `CREATE` and `TRUNCATE_EXISTING` to make replacement explicit.

Always decide whether repeated runs should replace old output or append to it. File operations can throw `IOException`, so handle it usefully or declare it.

## Solved review questions

1. **Does BufferedWriter.write automatically add a line break?**

   No. Call `newLine()` when a line separator is needed.

2. **What happens to buffered text when the writer closes?**

   The writer is flushed and closed.

3. **How can a writer append to an existing file?**

   Use `Files.newBufferedWriter` with `StandardOpenOption.CREATE` and `StandardOpenOption.APPEND`.

## Solved exercises

1. **Write two lines to a text file.**

   Call `write`, then `newLine`, then write the second line inside a try-with-resources block.

2. **Which charset should a portable text example use?**

   `StandardCharsets.UTF_8`.

3. **What exception should file-writing code account for?**

   `IOException`.

## Solved coding challenge

**Challenge:** Write a short list of items to a UTF-8 file using BufferedWriter, read it back, and remove the temporary file safely.

**Solution:**

```java
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

class WriteTextLines {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("buffered-write-");
        Path file = folder.resolve("shopping.txt");

        try (BufferedWriter writer = Files.newBufferedWriter(file, StandardCharsets.UTF_8)) {
            writer.write("Apples");
            writer.newLine();
            writer.write("Bread");
        }

        System.out.println(Files.readString(file, StandardCharsets.UTF_8));
        Files.deleteIfExists(file);
        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Read Text with BufferedReader](104-read-text-efficiently-with-bufferedreader.md) | [All chapters](../README.md) |
| --- | :---: |
## References

- [BufferedWriter API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedWriter.html)
