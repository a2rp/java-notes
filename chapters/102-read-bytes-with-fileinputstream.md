# 102 - Read Bytes with FileInputStream

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 101-understand-java-io-streams - Understand Java I/O Streams

**Core idea:** Use FileInputStream to read raw file bytes, preferably in chunks and with automatic resource closing.

| [Previous: Understand Java I/O Streams](101-understand-java-io-streams.md) | [All chapters](../README.md) | [Next: Write Bytes with FileOutputStream](103-write-bytes-with-fileoutputstream.md) |
| --- | :---: | ---: |

## Open a file for byte input

`FileInputStream` reads raw bytes from a file. It accepts a file path string or a `File` object. For modern code with `Path`, call `path.toFile()`.

The one-byte `read()` method returns the next byte as an int from 0 to 255, or -1 at end-of-file. Convert to byte only after checking for -1.

## Read a buffer at a time

For efficiency, pass a byte array to `read(buffer)`. The result tells you how many bytes are valid in the array; it can be less than the buffer length. Keep reading until the result is -1.

```java
byte[] buffer = new byte[4096];
int count;
while ((count = input.read(buffer)) != -1) {
    // process buffer[0] through buffer[count - 1]
}
```

## Use this for binary data

Images, PDFs, and compressed files are bytes, not text. Use a text reader only when you know the file's character encoding. Close the stream with try-with-resources and handle IOException.

## Solved review questions

1. **What does read return when there are no more bytes?**

   It returns -1.

2. **Why should a buffer read use the returned count?**

   Only that number of bytes in the buffer belongs to the current read.

3. **Should FileInputStream decode text as UTF-8?**

   No. It supplies bytes; use a reader or decoder for text.

## Solved exercises

1. **How do you open a Path with FileInputStream?**

   Use `new FileInputStream(path.toFile())`.

2. **Why is `while ((value = input.read()) != -1)` correct?**

   It stops at the documented end-of-file marker before converting the int value to a byte.

3. **What exception can occur while opening or reading?**

   IOException, including file-not-found conditions.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class CopyWithFileInputStream {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("byte-read-");
        Path source = folder.resolve("source.bin");
        Path copy = folder.resolve("copy.bin");
        Files.write(source, new byte[] {5, 10, 15, 20, 25});

        try (FileInputStream input = new FileInputStream(source.toFile());
             FileOutputStream output = new FileOutputStream(copy.toFile())) {
            byte[] buffer = new byte[3];
            int count;
            while ((count = input.read(buffer)) != -1) {
                output.write(buffer, 0, count);
            }
        }

        System.out.println("Copied bytes: " + Files.size(copy));
        Files.deleteIfExists(source);
        Files.deleteIfExists(copy);
        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Understand Java I/O Streams](101-understand-java-io-streams.md) | [All chapters](../README.md) | [Next: Write Bytes with FileOutputStream](103-write-bytes-with-fileoutputstream.md) |
| --- | :---: | ---: |
## References

- [FileInputStream API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/FileInputStream.html)
