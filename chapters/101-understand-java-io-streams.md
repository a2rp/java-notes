# 101 - Understand Java I/O Streams

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 100-delete-files-safely - Delete Files Safely

**Core idea:** Choose byte streams for raw binary data and character readers or writers for encoded text.

| [Previous: Delete Files Safely](100-delete-files-safely.md) | [All chapters](../README.md) | [Next: Read Text with BufferedReader](104-read-text-efficiently-with-bufferedreader.md) |
| --- | :---: | ---: |

## Input and output directions

An input stream reads data into a program; an output stream writes data out. Byte streams process values from 0 through 255 and are suitable for images, audio, and other binary content.

Character readers and writers process text using a character encoding such as UTF-8. Do not decode arbitrary binary data as text.

## Read and write in chunks

A stream can process one byte at a time or fill a byte array. Chunked processing avoids needing to load a large file entirely into memory. The `read(byte[])` result is the number of bytes read, or -1 when the end has been reached.

Always use try-with-resources for streams created by the current method.

## Choose the right API

Use `InputStream` and `OutputStream` for bytes, `Reader` and `Writer` for characters, and buffered variants to reduce frequent small I/O operations. For common whole-file operations, `Files` methods are often simpler.

Flush output when you need buffered bytes to be sent before closing; closing a resource also flushes output writers and streams.

## Solved review questions

1. **Which API family is suited to raw image bytes?**

   Byte streams such as InputStream and OutputStream.

2. **What indicates end-of-file for InputStream.read()?**

   A return value of -1.

3. **How do text readers differ from byte streams?**

   Readers decode bytes into characters using a charset.

## Solved exercises

1. **Which should read a PNG file: FileReader or FileInputStream?**

   FileInputStream, because a PNG is binary data.

2. **Why process a large file in chunks?**

   To avoid holding the entire file in memory.

3. **What should happen to a stream opened by a method when processing finishes?**

   Close it, preferably with try-with-resources.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;

class CopyByteStream {
    public static void main(String[] args) throws IOException {
        byte[] source = {10, 20, 30, 40};
        ByteArrayOutputStream destination = new ByteArrayOutputStream();

        try (InputStream input = new ByteArrayInputStream(source);
             OutputStream output = destination) {
            byte[] buffer = new byte[2];
            int count;
            while ((count = input.read(buffer)) != -1) {
                output.write(buffer, 0, count);
            }
        }

        for (byte value : destination.toByteArray()) {
            System.out.print(value + " ");
        }
    }
}
```

| [Previous: Delete Files Safely](100-delete-files-safely.md) | [All chapters](../README.md) | [Next: Read Text with BufferedReader](104-read-text-efficiently-with-bufferedreader.md) |
| --- | :---: | ---: |
## References

- [Java I/O tutorial](https://dev.java/learn/java-io/)
