# 134 - Implement equals, hashCode, and toString

**Course section:** Section 20 - Core Java extensions

**Prerequisites:** Chapter 133-throw-and-declare-java-exceptions - Throw and Declare Java Exceptions

**Core idea:** Define value equality and readable object text consistently so custom objects behave correctly in collections and debugging.

| [Previous: Throw and Declare Java Exceptions](133-throw-and-declare-java-exceptions.md) | [All chapters](../README.md) | [Next: Work with Java Queues and Priority Queues](135-work-with-java-queues-and-priority-queues.md) |
| --- | :---: | ---: |

## Define logical equality with equals

The default Object.equals checks whether two references identify the same object. Override it when two separate objects with the same identifying data should count as equal. Follow the equality rules: reflexive, symmetric, transitive, consistent, and false for null.

## Keep hashCode consistent

Whenever two objects are equal according to equals, they must return the same hashCode. Unequal objects may share a hash code. HashSet and HashMap use both methods, so a mismatch can make an item difficult to find after insertion.

Use `Objects.equals` and `Objects.hash` to reduce common mistakes. Do not mutate fields used for equality while the object is a key in a hash collection.

## Make toString useful

Override `toString` to provide a concise representation useful in logs and debugging. Avoid exposing secrets such as passwords or tokens. IDEs can generate these methods, but you should still understand and review the contract.

Records generate value-based equals, hashCode, and toString automatically from their components.

## Solved review questions

1. **What must be true when two objects are equal?**

   They must have the same hashCode.

2. **Does the default Object.equals compare field values?**

   No. By default, it checks object identity.

3. **What is toString commonly used for?**

   A readable representation for debugging and logging.

## Solved exercises

1. **Which utility can compare two possibly null fields?**

   `Objects.equals(first, second)`.

2. **Can unequal objects have the same hash code?**

   Yes. The required direction is that equal objects have equal hash codes.

3. **Why avoid changing a hash key's equality fields after insertion?**

   The collection may search a different hash bucket and fail to find the object.

## Solved coding challenge

**Challenge:** Demonstrate the chapter idea in a small runnable Java program.

**Solution:**

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class Member {
    private final int id;
    private final String name;

    Member(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object other) {
        if (this == other) return true;
        if (!(other instanceof Member)) return false;
        Member member = (Member) other;
        return id == member.id && Objects.equals(name, member.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, name);
    }

    @Override
    public String toString() {
        return "Member{id=" + id + ", name='" + name + "'}";
    }
}

class ObjectMethodsDemo {
    public static void main(String[] args) {
        Set<Member> members = new HashSet<>();
        members.add(new Member(7, "Ari"));
        members.add(new Member(7, "Ari"));
        System.out.println("Unique members: " + members.size());
        System.out.println(members.iterator().next());
    }
}
```

| [Previous: Throw and Declare Java Exceptions](133-throw-and-declare-java-exceptions.md) | [All chapters](../README.md) | [Next: Work with Java Queues and Priority Queues](135-work-with-java-queues-and-priority-queues.md) |
| --- | :---: | ---: |
## References

- [Object API](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html)
