# Assignment 01: Java Source File and Class

Welcome to your first Java structure assignment!

In this lesson, we explored the relationship between a Java source file, a class declaration, compilation with `javac`, generated `.class` files, and running a compiled class with the `java` launcher.

You also learned that a Java source file may contain more than one top-level class, and that the source file name does not always have to match every class declared inside it.

---

## 🎯 Task

### 1. Create and Compile a Java Class

Create a file named:

```text
Hello.java
```

Add the following program:

```java
public class Hello {

    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

Compile the source file:

```bash
javac Hello.java
```

Then inspect the current directory.

Answer:

1. Which new file was created?
2. What is the extension of the compiled file?
3. What does the `.java` file contain?
4. What does the `.class` file contain conceptually?

---

## 2. Run the Compiled Class

Run:

```bash
java Hello
```

Record the output.

Then explain:

**Why do we write `java Hello` instead of `java Hello.class`?**

---

## 3. Public Class and File Name

Create a file named:

```text
Demo.java
```

Add:

```java
public class Hello {

    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

Try to compile:

```bash
javac Demo.java
```

Record the compiler result.

Then answer:

**Why does this program fail to compile?**

---

## 4. Remove `public`

Modify `Demo.java`:

```java
class Hello {

    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
```

Compile again:

```bash
javac Demo.java
```

Then inspect the directory.

Answer:

1. Did the program compile successfully?
2. Which `.class` file was generated?
3. Is the generated class file named `Demo.class` or `Hello.class`?
4. What does this demonstrate about source file names and non-public top-level classes?

---

## 5. Multiple Classes in One Source File

Create:

```text
Multiple.java
```

Add:

```java
class First {
}

class Second {
}

class Third {
}
```

Compile:

```bash
javac Multiple.java
```

Inspect the generated files.

Record all `.class` files created by the compiler.

Then answer:

**Does one `.java` file always produce exactly one `.class` file? Explain.**

---

## 6. Complete the Flow

Complete this flow in your own words:

```text
Hello.java
    ↓
javac Hello.java
    ↓
[ ? ]
    ↓
java Hello
    ↓
[ ? ]
    ↓
Program Output
```

---

## 📝 How to Complete the Assignment

Perform every experiment yourself and write your commands, outputs, and explanations in `solution.md`.

> **Important:** Do not modify `assignment.md`.

---

## 🚀 Submission Requirements

- Run every compilation experiment.
- Record actual compiler output where requested.
- Correctly distinguish `.java` and `.class`.
- Explain the public class/file-name relationship.
- Demonstrate multiple classes in a single source file.
- Replace every placeholder in `solution.md`.
- Write explanations in your own words.

---

## 💻 Git Submission Guide

```bash
git switch -c assignment/source-file-and-class

git status

git add .

git commit -m "Java Assignment: Source File and Class"

git push origin assignment/source-file-and-class
```

Create a Pull Request from `assignment/source-file-and-class` after pushing.

---

## ⏰ Deadline

**Due Date:** 2026-08-23