# 099 - Read Text from Files

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 098-write-text-to-files - Write Text to Files

**Core idea:** Read small UTF-8 files with Files.readString, and process larger text incrementally with a reader.

| [Previous: Write Text to Files](098-write-text-to-files.md) | [All chapters](../README.md) | [Next: Read Bytes with FileInputStream](102-read-bytes-with-fileinputstream.md) |
| --- | :---: | ---: |

## Read a small file at once

Java 11's `Files.readString(path, UTF_8)` reads the entire file into one String. It is simple for configuration, notes, and other reasonably small files. A missing file or access problem can produce an IOException.

## Read line by line

For larger text, use `Files.newBufferedReader(path, UTF_8)` inside try-with-resources and call `readLine()` until it returns `null`. This avoids keeping a second full copy of the file as one large String.

```java
try (var reader = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}
```

## Handle empty files and encoding

An empty file is valid and returns an empty string with `readString`. A line reader returns null immediately at end of file. Choose a charset explicitly, and decide what the program should do when the file is missing rather than silently returning unrelated data.

## Solved review questions

1. **What does readLine return at end of file?**

   It returns null.

2. **Which API is convenient for a small complete text file?**

   `Files.readString(path, StandardCharsets.UTF_8)`.

3. **Why prefer a buffered reader for large text?**

   It lets the program process lines incrementally instead of loading all text at once.

## Solved exercises

1. **What does reading an empty file with readString return?**

   An empty String.

2. **How do you select UTF-8 when creating a reader?**

   Call `Files.newBufferedReader(path, StandardCharsets.UTF_8)`.

3. **Should an IOException from a missing file be ignored?**

   No. Handle it with a useful message or allow the caller to decide.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

class ReadLines {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("read-lines-");
        Path file = folder.resolve("sample.txt");
        Files.writeString(file, "One\nTwo\nThree", StandardCharsets.UTF_8);

        try (BufferedReader reader = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
            String line;
            while ((line = reader.readLine()) != null) {
                System.out.println("Line: " + line);
            }
        }

        Files.deleteIfExists(file);
        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Write Text to Files](098-write-text-to-files.md) | [All chapters](../README.md) | [Next: Read Bytes with FileInputStream](102-read-bytes-with-fileinputstream.md) |
| --- | :---: | ---: |
## References

- [Files.readString()](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html)
