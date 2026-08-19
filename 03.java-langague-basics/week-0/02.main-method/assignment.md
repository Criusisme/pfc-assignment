# Assignment 02: Understanding the main Method

In this lesson, we learned how a Java application begins execution, what the `main` method represents, and why not every class needs a `main` method.

We also explored how different classes in the same project can have their own entry points.

---

## 🎯 Task

### 1. Identify the Entry Point

Create:

```text
Application.java
```

Add:

```java
public class Application {

    public static void main(String[] args) {
        System.out.println("Application started");
        System.out.println("Application finished");
    }
}
```

Compile and run the program.

Record the output.

Then answer:

**Which method does Java use as the application entry point in this example?**

---

## 2. Understand the Parts of `main`

Consider:

```java
public static void main(String[] args)
```

Explain the purpose of each part at the level covered in the lesson:

- `public`
- `static`
- `void`
- `main`
- `String[] args`

You do not need to explain advanced object-oriented concepts yet.

---

## 3. Class Without `main`

Create:

```text
Calculator.java
```

Add:

```java
public class Calculator {

    int add(int a, int b) {
        return a + b;
    }
}
```

Compile:

```bash
javac Calculator.java
```

Answer:

1. Does the class compile?
2. Does every Java class need a `main` method?
3. What happens if you try:

```bash
java Calculator
```

Explain the difference between:

- A valid Java class
- A class that can be launched directly as an application

---

## 4. Multiple Classes with `main`

Create:

```text
First.java
```

```java
public class First {

    public static void main(String[] args) {
        System.out.println("First program");
    }
}
```

Create:

```text
Second.java
```

```java
public class Second {

    public static void main(String[] args) {
        System.out.println("Second program");
    }
}
```

Compile both files.

Then run:

```bash
java First
```

and:

```bash
java Second
```

Record both outputs.

Answer:

**Can one project contain more than one class with a `main` method?**

---

## 5. Trace the Execution Flow

Explain the following flow:

```text
java Application
       ↓
JVM Starts
       ↓
Application Class Is Loaded
       ↓
main() Is Selected
       ↓
Statements Inside main() Execute
       ↓
Program Produces Output
```

Write your explanation in your own words.

---

## 6. Short Reflection

Answer:

**Why is it incorrect to say that every class must contain a `main` method?**

---

## 📝 How to Complete the Assignment

Run each program yourself and complete `solution.md`.

---

## 🚀 Submission Requirements

- Demonstrate a class containing `main`.
- Demonstrate a valid class without `main`.
- Demonstrate two separately launchable classes.
- Explain the role of `main`.
- Complete every placeholder in `solution.md`.

---

## 💻 Git Submission Guide

```bash
git switch -c assignment/main-method

git status

git add .

git commit -m "Java Assignment: Main Method"

git push origin assignment/main-method
```

Create a Pull Request after pushing.

---

## ⏰ Deadline

**Due Date:** 2026-08-23