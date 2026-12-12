# 097 - Create Files and Directories

**Course section:** Section 16 - Files and I/O

**Prerequisites:** Chapter 096-work-with-files-safely - Work with Files Safely

**Core idea:** Create a single file with Files.createFile and create a directory path with Files.createDirectories.

| [Previous: Work with Files Safely](096-work-with-files-safely.md) | [All chapters](../README.md) | [Next: Delete Files Safely](100-delete-files-safely.md) |
| --- | :---: | ---: |

## Create a file when it must be new

`Files.createFile(path)` creates one file and fails if it already exists. It also fails if its parent directory is missing. Handle `FileAlreadyExistsException` if an existing file is an expected possibility.

Do not confuse create with write: a file-creation call makes an empty file; it does not add your text.

## Create parent directories

`Files.createDirectories(path)` creates any missing parent directories and succeeds if the directory already exists. It is useful when a program needs to prepare a nested output folder.

Use `Path.resolve` to add a child path to a parent path.

## Choose idempotent setup where appropriate

If rerunning a program should be safe, `createDirectories` is often a good fit. If the file must not be overwritten, `createFile` deliberately reports that it already exists. Decide which behavior the program needs instead of silently replacing data.

## Solved review questions

1. **What happens if createFile is called for an existing file?**

   It throws FileAlreadyExistsException.

2. **What does createDirectories do when intermediate parents are missing?**

   It creates the missing directory levels.

3. **Does createFile create missing parent directories?**

   No. Create the parent path first.

## Solved exercises

1. **Create a path for `output/daily/report.txt` and prepare its parent directories.**

   Build `Path file = Path.of("output", "daily", "report.txt")`, then call `Files.createDirectories(file.getParent())`.

2. **Which method is suitable for repeatable directory setup?**

   `Files.createDirectories`.

3. **Why might createFile be preferable to an overwriting write?**

   It prevents accidentally replacing a file that should be new.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

class CreateReportFile {
    public static void main(String[] args) throws IOException {
        Path folder = Files.createTempDirectory("reports-");
        Path parent = folder.resolve("daily");
        Path report = parent.resolve("report.txt");

        Files.createDirectories(parent);
        Files.createFile(report);
        System.out.println("Created: " + Files.isRegularFile(report));

        Files.deleteIfExists(report);
        Files.deleteIfExists(parent);
        Files.deleteIfExists(folder);
    }
}
```

| [Previous: Work with Files Safely](096-work-with-files-safely.md) | [All chapters](../README.md) | [Next: Delete Files Safely](100-delete-files-safely.md) |
| --- | :---: | ---: |
## References

- [Files API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Files.html)
