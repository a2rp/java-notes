# 104 - Read Text with BufferedReader

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 103-write-bytes-with-fileoutputstream - Write Bytes with FileOutputStream

**Core idea:** Read decoded text efficiently one line at a time with BufferedReader and a known character set.

| [Previous: Write Bytes with FileOutputStream](103-write-bytes-with-fileoutputstream.md) | [All chapters](../README.md) | [Next: Write Text with BufferedWriter](105-write-text-efficiently-with-bufferedwriter.md) |
| --- | :---: | ---: |

## Wrap a character reader

`BufferedReader` wraps a `Reader` and buffers characters so the program can read efficiently. For a file, prefer `Files.newBufferedReader(path, UTF_8)` which already returns a buffered reader.

Use try-with-resources around a reader that your method opens.

## Loop until end-of-file

`readLine()` returns a line without its line-ending characters. It returns null when there are no more lines. This means an empty line is represented by an empty String, not null.

```java
String line;
while ((line = reader.readLine()) != null) {
    System.out.println(line);
}
```

## Decide how to process each line

A reader can count lines, search for a word, or parse structured text. Handle malformed lines deliberately. Reading line-by-line is memory-friendly, but a program still needs a strategy if a single line is extremely large.

## Solved review questions

1. **Does readLine include the line separator?**

   No. It returns the line text without the line-ending characters.

2. **How is an empty line different from end-of-file?**

   An empty line is an empty String; end-of-file is null.

3. **How do you ensure the file uses UTF-8?**

   Create it with `Files.newBufferedReader(path, StandardCharsets.UTF_8)`.

## Solved exercises

1. **Count lines in a file using BufferedReader.**

   Set count to zero and increment it once for each non-null result from readLine.

2. **What should happen if one line has invalid numeric text?**

   Report or skip it according to the program's stated policy; do not let the failure go unnoticed.

3. **Why use try-with-resources with a file reader?**

   It closes the underlying file handle on normal completion and exceptions.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

class CountTextLines {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("buffered-read-");
        Path file = folder.resolve("items.txt");
        Files.writeString(file, "Apple\nPear\nPlum", StandardCharsets.UTF_8);

        int count = 0;
        try (BufferedReader reader = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
            String line;
            while ((line = reader.readLine()) != null) {
                count++;
                System.out.println(count + ": " + line);
            }
        }

        System.out.println("Total lines: " + count);
        Files.deleteIfExists(file);
        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Write Bytes with FileOutputStream](103-write-bytes-with-fileoutputstream.md) | [All chapters](../README.md) | [Next: Write Text with BufferedWriter](105-write-text-efficiently-with-bufferedwriter.md) |
| --- | :---: | ---: |
## References

- [BufferedReader API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/BufferedReader.html)
