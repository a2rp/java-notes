# 081 - Create One-Off Behavior with Anonymous Classes

**Course section:** Inheritance and abstraction  
**Prerequisites:** Chapter 080 - Define Capabilities with Interfaces  
**Core idea:** Understand shared contracts and relationships between Java types and objects.

| [Previous: Define Capabilities with Interfaces](080-define-capabilities-with-interfaces.md) | [All chapters](../README.md) | [Next: Visualize Classes and Object Relationships](082-visualize-classes-and-object-relationships.md) |
| --- | :---: | ---: |

## 1. Create an unnamed implementation

An anonymous class is a class expression without a declared class name. It can extend a class or implement an interface for one specific use.

```java
Runnable task = new Runnable() {
    @Override
    public void run() {
        System.out.println("Task is running");
    }
};
task.run();
```

## 2. Why use one

Anonymous classes are useful when a one-off object needs a small specialized implementation, especially in older APIs that expect an interface or abstract class.

## 3. Local values captured by the class

An anonymous class can use local variables from its surrounding method only when they are final or effectively final. This means their value is not reassigned after initialization.

```java
String label = "Save complete";
Runnable task = new Runnable() {
    public void run() {
        System.out.println(label);
    }
};
```

## 4. Prefer a lambda for functional interfaces when suitable

For a functional interface with one abstract method, a lambda is often shorter in modern Java. Anonymous classes remain useful when the implementation needs more structure or when learning the underlying form.

### Solved review questions

1. Does an anonymous class have a declared name? **Answer:** No.
2. What can it implement or extend? **Answer:** An interface or a class.
3. When can it use a local variable? **Answer:** When the local is final or effectively final.

### Solved exercises

1. Make an anonymous Runnable that prints "Started". **Solution:** Create `new Runnable()` and override `run`.
2. Can an anonymous class directly extend two classes? **Answer:** No.
3. What shorter feature may replace a simple anonymous functional interface? **Answer:** A lambda expression.

### Solved coding challenge

Create an anonymous comparator that sorts words by length.

```java
import java.util.Arrays;
import java.util.Comparator;

class WordSort {
    public static void main(String[] args) {
        String[] words = {"pear", "fig", "watermelon"};
        Comparator<String> byLength = new Comparator<String>() {
            @Override
            public int compare(String left, String right) {
                return Integer.compare(left.length(), right.length());
            }
        };
        Arrays.sort(words, byLength);
        System.out.println(Arrays.toString(words));
    }
}
```

| [Previous: Define Capabilities with Interfaces](080-define-capabilities-with-interfaces.md) | [All chapters](../README.md) | [Next: Visualize Classes and Object Relationships](082-visualize-classes-and-object-relationships.md) |
| --- | :---: | ---: |
## References

- [Anonymous classes](https://dev.java/learn/classes-objects/)
