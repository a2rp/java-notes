# 096 - Work with Files Safely

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 095-plan-small-java-projects - Plan Small Java Projects

**Core idea:** Use Path to describe a location and Files to inspect or operate on it, while handling paths and failures deliberately.

| [Previous: Plan Small Java Projects](095-plan-small-java-projects.md) | [All chapters](../README.md) | [Next: Read Text from Files](099-read-text-from-files.md) |
| --- | :---: | ---: |

## Represent paths with Path

`Path` represents a file or directory location. Build paths with `Path.of(...)` or `Paths.get(...)`; avoid manually joining path strings because separators differ by operating system.

A relative path is interpreted from the program's working directory, which may differ from the source file's directory. Print `Path.of("").toAbsolutePath()` while learning where the process starts.

## Use Files for common operations

The `Files` class can test whether a path exists, whether it is a regular file or directory, and whether it is readable. It also offers methods for creating, reading, writing, copying, and deleting paths.

Many file operations can throw `IOException`, so handle or declare it. Prefer APIs that state the character encoding when reading or writing text.

## Check assumptions and protect data

A path supplied by a user may refer to a missing location or an unexpected file. Validate what the program intends to access, handle failures, and avoid destructive actions on unchecked paths. Do not assume a relative path points beside your Java file.

For simple examples, `Files.exists(path)` is useful, but an existence check alone does not guarantee a later operation will succeed. The operation can still fail due to permissions or concurrent changes.

## Solved review questions

1. **What does Path represent?**

   A file-system location, such as a file or directory.

2. **Why can a relative path surprise you?**

   It is resolved from the process working directory, which depends on how the program was launched.

3. **Does Files.exists guarantee a later write will succeed?**

   No. Permissions and file-system state may change or prevent the operation.

## Solved exercises

1. **Construct a path to `data/notes.txt` portably.**

   Use `Path.of("data", "notes.txt")`.

2. **Which class supplies file operations such as readString and createDirectories?**

   `java.nio.file.Files`.

3. **What should code do if a file operation throws IOException?**

   Handle it with a useful response or declare it so the caller can handle it.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class InspectPath {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("java-notes-");
        Path file = folder.resolve("sample.txt");
        Files.writeString(file, "A small file");

        System.out.println("Absolute path: " + file.toAbsolutePath());
        System.out.println("Exists: " + Files.exists(file));
        System.out.println("Regular file: " + Files.isRegularFile(file));

        Files.deleteIfExists(file);
        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Plan Small Java Projects](095-plan-small-java-projects.md) | [All chapters](../README.md) | [Next: Read Text from Files](099-read-text-from-files.md) |
| --- | :---: | ---: |
## References

- [Java File I/O](https://dev.java/learn/java-io/file-system/)
