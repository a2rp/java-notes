# 103 - Write Bytes with FileOutputStream

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 102-read-bytes-with-fileinputstream - Read Bytes with FileInputStream

**Core idea:** Use FileOutputStream to write raw byte values, and choose whether the target should be replaced or appended to.

| [Previous: Read Bytes with FileInputStream](102-read-bytes-with-fileinputstream.md) | [All chapters](../README.md) | [Next: Read Text with BufferedReader](104-read-text-efficiently-with-bufferedreader.md) |
| --- | :---: | ---: |

## Write bytes to a file

`FileOutputStream` writes bytes to a file. Constructing it with a file path normally creates the file if needed and truncates existing content. Use try-with-resources so it closes even when an exception occurs.

Use `write(int)` for one byte or `write(byte[], offset, length)` for a portion of an array.

## Append when intended

The constructor `new FileOutputStream(file, true)` opens in append mode. With `false`, existing content is replaced. Be explicit because choosing the wrong mode can overwrite user data or duplicate content.

## Keep bytes and text distinct

A byte value is not necessarily a readable character. To write text, use a Writer or a `Files` text method with a charset. For binary formats, preserve the exact bytes and follow that format's specification.

## Solved review questions

1. **What is the default behavior for an existing file?**

   FileOutputStream truncates it when opened without append mode.

2. **How do you append bytes?**

   Use the constructor with its append argument set to true.

3. **Why is FileOutputStream appropriate for image bytes?**

   It writes raw bytes without text encoding or character conversion.

## Solved exercises

1. **Write a three-byte array to a file.**

   Open a FileOutputStream in try-with-resources, then call `output.write(bytes)`.

2. **Does write(int) write a 32-bit integer?**

   No. It writes only the low eight bits as one byte.

3. **Which API is more appropriate for a UTF-8 text message?**

   A Writer or Files.writeString with an explicit charset.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.FileOutputStream;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class WriteBinaryBytes {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("byte-write-");
        Path file = folder.resolve("values.bin");

        try (FileOutputStream output = new FileOutputStream(file.toFile())) {
            output.write(new byte[] {0, 64, (byte) 128, (byte) 255});
        }

        System.out.println("Bytes written: " + Files.size(file));
        Files.deleteIfExists(file);
        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Read Bytes with FileInputStream](102-read-bytes-with-fileinputstream.md) | [All chapters](../README.md) | [Next: Read Text with BufferedReader](104-read-text-efficiently-with-bufferedreader.md) |
| --- | :---: | ---: |
## References

- [FileOutputStream API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/FileOutputStream.html)
