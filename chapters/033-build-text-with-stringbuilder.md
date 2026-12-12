# 033 - Build Text with StringBuilder

**Course section:** Text and numeric tools  
**Prerequisites:** Chapter 032 - Write Special Characters in Strings  
**Core idea:** Apply Java text and numeric tools to short, understandable problems.

| [Previous: Write Special Characters in Strings](032-write-special-characters-in-strings.md) | [All chapters](../README.md) | [Next: Solve Number Problems with Math](034-solve-number-problems-with-math.md) |
| --- | :---: | ---: |

## 1. Why StringBuilder exists

Strings are immutable, so repeated concatenation creates new string objects. For a small fixed message, `+` is readable. For building text repeatedly in a loop, `StringBuilder` is a mutable helper.

```java
StringBuilder message = new StringBuilder();
message.append("Hello");
message.append(", ");
message.append("Java");
System.out.println(message.toString());
```

## 2. Add and insert text

`append` adds text at the end. `insert` adds text at an index.

```java
StringBuilder line = new StringBuilder("Java");
line.append(" notes");
line.insert(0, "Beginner ");
System.out.println(line);
```

## 3. Change or remove content

Methods such as `delete`, `deleteCharAt`, `replace`, and `reverse` modify the builder.

```java
StringBuilder code = new StringBuilder("Jvaa");
code.replace(1, 3, "av");
code.append("!");
System.out.println(code); // Java!
```

## 4. Convert the finished result

Call `toString()` when you need an immutable `String`, such as returning a final result or passing it to an API.

### Solved review questions

1. Is a StringBuilder mutable? **Answer:** Yes.
2. Which method adds text at the end? **Answer:** `append`.
3. How do you get a String from it? **Answer:** Call `toString()`.

### Solved exercises

1. Append `" World"` to a builder containing `"Hello"`. **Solution:** `builder.append(" World");`
2. Add `"Start "` before text at index zero. **Solution:** `builder.insert(0, "Start ");`
3. Reverse a builder. **Solution:** `builder.reverse();`

### Solved coding challenge

Build a comma-separated list from three names.

```java
class NameList {
    public static void main(String[] args) {
        StringBuilder names = new StringBuilder();
        names.append("Ava");
        names.append(", ").append("Noah");
        names.append(", ").append("Mina");

        String result = names.toString();
        System.out.println(result);
    }
}
```

| [Previous: Write Special Characters in Strings](032-write-special-characters-in-strings.md) | [All chapters](../README.md) | [Next: Solve Number Problems with Math](034-solve-number-problems-with-math.md) |
| --- | :---: | ---: |
## References

- [StringBuilder API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/StringBuilder.html)
