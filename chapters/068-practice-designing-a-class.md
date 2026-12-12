# 068 - Practice Designing a Class

**Course section:** Object-oriented programming  
**Prerequisites:** Chapter 067 - Add Behavior with Class Methods  
**Core idea:** Design objects with meaningful state, behavior, and controlled access.

| [Previous: Add Behavior with Class Methods](067-add-behavior-with-class-methods.md) | [All chapters](../README.md) | [Next: Initialize Objects with Constructors](069-initialize-objects-with-constructors.md) |
| --- | :---: | ---: |

## 1. Turn requirements into a class

A small class-design task can be solved by identifying the thing being modeled, the data it needs, and the behavior it should provide.

For a study card, possible fields are a question and an answer. A method can display the question, and another can check a proposed answer.

## 2. Keep data and behavior connected

```java
class StudyCard {
    String question;
    String answer;

    void showQuestion() {
        System.out.println(question);
    }

    boolean isCorrect(String guess) {
        return answer.equalsIgnoreCase(guess);
    }
}
```

This example is intentionally simple. A later lesson will make fields private and validate object state.

## 3. Create and use an instance

```java
StudyCard card = new StudyCard();
card.question = "Which type stores true or false?";
card.answer = "boolean";
card.showQuestion();
System.out.println(card.isCorrect("BOOLEAN"));
```

### Solved review questions

1. What is a useful first step in class design? **Answer:** Identify the concept being modeled.
2. What does an instance method use? **Answer:** The state and behavior of a particular object.
3. How can a method return whether an answer matches? **Answer:** Return a boolean comparison.

### Solved exercises

1. Suggest fields for a recipe. **Solution:** `name`, `servings`, and perhaps `preparationMinutes`.
2. Suggest a behavior for a timer. **Solution:** `start`, `stop`, or `reset`.
3. What type should `isCorrect` return? **Answer:** `boolean`.

### Solved coding challenge

Build a simple `Task` class with a title, completion state, and a method to mark it done.

```java
class Task {
    String title;
    boolean completed;

    void markDone() {
        completed = true;
    }
}

class TaskDemo {
    public static void main(String[] args) {
        Task task = new Task();
        task.title = "Review methods";
        task.markDone();
        System.out.println(task.title + " complete: " + task.completed);
    }
}
```

| [Previous: Add Behavior with Class Methods](067-add-behavior-with-class-methods.md) | [All chapters](../README.md) | [Next: Initialize Objects with Constructors](069-initialize-objects-with-constructors.md) |
| --- | :---: | ---: |
## References

- [Classes and objects tutorial](https://dev.java/learn/classes-objects/)
