# 100 - Delete Files Safely

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 099-read-text-from-files - Read Text from Files

**Core idea:** Delete only a path the program has intentionally identified, and choose between delete and deleteIfExists.

| [Previous: Read Text from Files](099-read-text-from-files.md) | [All chapters](../README.md) | [Next: Write Bytes with FileOutputStream](103-write-bytes-with-fileoutputstream.md) |
| --- | :---: | ---: |

## Delete a known file

`Files.delete(path)` deletes a file or an empty directory and throws when the path does not exist or cannot be removed. `Files.deleteIfExists(path)` returns false when nothing existed and true when it deleted an entry.

Both methods can throw IOException. A non-empty directory cannot be removed with these methods.

## Check what you are about to remove

Before deletion, ensure the path is the intended target. Resolve child paths from a known directory and do not trust arbitrary input as a deletion target. Check that the path is within the expected base when accepting user-provided names.

An existence check can help with a user-facing message, but it does not replace handling exceptions because the file can change between the check and deletion.

## Keep cleanup narrow

A beginner cleanup task should delete a specific temporary file, not recursively erase a directory tree. For temporary demo files, use a known temporary directory and remove the exact file and then its empty parent when finished.

Never delete a broad path based only on a string prefix; normalize paths and check the intended relationship when path traversal is possible.

## Solved review questions

1. **What value does deleteIfExists return?**

   True if it deleted an entry, false if the entry was absent.

2. **Can Files.delete remove a non-empty directory?**

   No. The directory must be empty.

3. **Why is an existence check not enough before deletion?**

   The file can change after the check, and permissions or other failures can still occur.

## Solved exercises

1. **Choose a safe deletion API when absence is acceptable.**

   Use `Files.deleteIfExists(path)`.

2. **How should a program handle an unexpected IOException during deletion?**

   Report or propagate it instead of pretending deletion succeeded.

3. **Is recursive deletion appropriate for a beginner example that only needs to remove one output file?**

   No. Delete only the exact file needed.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class DeleteKnownFile {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("delete-demo-");
        Path file = folder.resolve("temporary.txt");
        Files.writeString(file, "Temporary content");

        boolean deleted = Files.deleteIfExists(file);
        System.out.println("File deleted: " + deleted);

        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Read Text from Files](099-read-text-from-files.md) | [All chapters](../README.md) | [Next: Write Bytes with FileOutputStream](103-write-bytes-with-fileoutputstream.md) |
| --- | :---: | ---: |
## References

- [Files.delete()](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html)
