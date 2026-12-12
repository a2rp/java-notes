# 146 - Organize Java Code with Modules

**Course section:** Section 22 - Applied Java development

**Prerequisites:** Chapter 145 - Log and Document Java Programs

**Core idea:** Use the Java Platform Module System to declare dependencies and expose only the packages a module intends other modules to use.

| [Previous: Log and Document Java Programs](145-log-and-document-java-programs.md) | [All chapters](../README.md) |
| --- | :---: |

## Describe a module with `module-info.java`

A named Java module has a `module-info.java` file at the root of its source tree. The declaration gives the module a name, lists required modules, and can export packages for other modules to access.

```java
module com.example.catalog {
    requires java.sql;
    exports com.example.catalog.api;
}
```

`requires` declares a module dependency. `exports` makes a package's public types accessible to other modules. A public class in a package that is not exported is not automatically part of the module's public API.

## Organize a small modular application

A modular source tree commonly looks like this:

```text
src/
  com.example.catalog/
    module-info.java
    com/example/catalog/api/Catalog.java
    com/example/catalog/internal/CatalogStore.java
```

The `api` package can be exported, while `internal` remains an implementation detail. Keep module boundaries purposeful. A very small learning program may not need modules yet, but named modules help larger applications state dependencies explicitly and reduce accidental access to internals.

## Compile and run modular code

The Java compiler and launcher support module paths. For example, compile sources into an output directory with `javac -d out --module-source-path src ...`, then launch with `java --module-path out -m module.name/package.Main`. Build tools such as Maven and Gradle can also compile modular projects.

Do not confuse the module system with packages. Packages organize related types and name them; modules group packages, declare module dependencies, and control which packages are exposed.

## Solved review questions

1. **What file declares a named Java module?**

   `module-info.java`.

2. **What does `requires java.sql;` declare?**

   It declares a dependency on the `java.sql` module.

3. **What is the purpose of `exports`?**

   It makes a package available to other modules as part of the module's exposed API.

## Solved exercises

1. **Write a declaration for a module named `com.example.store`.**

   `module com.example.store { }`

2. **Which directive exposes `com.example.store.api`?**

   `exports com.example.store.api;`

3. **Are packages and modules the same thing?**

   No. A module groups packages and can declare dependencies and package exports.

## Solved coding challenge

Check whether the running JDK has the standard `java.sql` module in its boot layer. This Java program demonstrates module discovery without connecting to a database.

```java
import java.util.Optional;

class FindSqlModule {
    public static void main(String[] args) {
        Optional<Module> sqlModule = ModuleLayer.boot().findModule("java.sql");
        if (sqlModule.isEmpty()) {
            throw new IllegalStateException("The java.sql module is unavailable");
        }

        System.out.println("Found module: " + sqlModule.orElseThrow().getName());
    }
}
```

| [Previous: Log and Document Java Programs](145-log-and-document-java-programs.md) | [All chapters](../README.md) |
| --- | :---: |
## References

- [Java modules](https://dev.java/learn/modules/)
