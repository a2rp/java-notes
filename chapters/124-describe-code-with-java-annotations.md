# 124 - Describe Code with Java Annotations

**Course section:** Section 18 - Advanced Java tools

**Prerequisites:** Chapter 123-write-reusable-code-with-generics - Write Reusable Code with Generics

**Core idea:** Use annotations to attach structured information to declarations and let the compiler or tools act on it.

| [Previous: Write Reusable Code with Generics](123-write-reusable-code-with-generics.md) | [All chapters](../README.md) | [Next: Match Text with Java Regular Expressions](125-match-text-with-java-regex.md) |
| --- | :---: | ---: |

## Recognize built-in annotations

`@Override` tells the compiler that a method is intended to override a superclass or interface method. `@Deprecated` marks an API that callers should avoid when possible. `@SuppressWarnings` requests suppression of specific compiler warnings and should be kept narrow.

Annotations provide metadata; they do not automatically change a method's behavior unless a compiler, framework, or program reads them.

## Create a custom annotation

Declare an annotation with `@interface`. Use `@Target` to limit where it can appear and `@Retention` to define how long it is kept. SOURCE retention is for source processing, CLASS is stored in class files, and RUNTIME can be read through reflection.

## Read runtime metadata

A runtime-retained annotation can be obtained with reflection. Frameworks use this pattern to discover configuration. Reflection adds complexity, so use annotations when metadata is useful to tooling or the application rather than as decoration.

## Solved review questions

1. **What does @Override help the compiler check?**

   That the method really overrides a superclass or interface method.

2. **What retention policy is needed for runtime reflection?**

   RetentionPolicy.RUNTIME.

3. **Do custom annotations automatically execute behavior?**

   No. Some tool or code must interpret them.

## Solved exercises

1. **Which annotation marks an older API?**

   `@Deprecated`.

2. **Where do you declare a custom annotation?**

   With an `@interface` declaration.

3. **Which annotation controls allowed declaration locations?**

   `@Target`.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Method;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Tip {
    String value();
}

class AnnotatedExample {
    @Tip("Keep this method focused")
    void greet() {
        System.out.println("Hello from an annotated method");
    }

    public static void main(String[] args) throws ReflectiveOperationException {
        Method method = AnnotatedExample.class.getDeclaredMethod("greet");
        Tip tip = method.getAnnotation(Tip.class);
        System.out.println(tip.value());
        new AnnotatedExample().greet();
    }
}
```

| [Previous: Write Reusable Code with Generics](123-write-reusable-code-with-generics.md) | [All chapters](../README.md) | [Next: Match Text with Java Regular Expressions](125-match-text-with-java-regex.md) |
| --- | :---: | ---: |
## References

- [Annotations tutorial](https://dev.java/learn/annotations/)
