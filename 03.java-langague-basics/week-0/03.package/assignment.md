# Assignment 03: Java Packages

In this lesson, we learned how packages organize Java types and provide namespaces for classes.

You also learned how package names commonly correspond to directory structures in Java projects.

---

## 🎯 Task

### 1. Create a Package Structure

Create the following directories:

```text
src/
└── com/
    └── example/
        └── app/
```

Inside `app`, create:

```text
Main.java
```

Add:

```java
package com.example.app;

public class Main {

    public static void main(String[] args) {
        System.out.println("Hello from com.example.app");
    }
}
```

---

## 2. Inspect the Relationship

Answer:

**(a)** What is the package name?

**(b)** What directory structure corresponds to that package?

**(c)** What does each dot (`.`) in the package name represent when mapped to the usual directory layout?

---

## 3. Compile the Packaged Class

From the directory containing `src`, compile the program using an appropriate `javac` command.

Record the command you used.

Then record where the generated `Main.class` is located.

---

## 4. Run the Packaged Class

Run the class using its fully qualified class name.

The name should include both:

- Package name
- Class name

Record the command and output.

Then answer:

**Why is running only `java Main` not sufficient in this package structure?**

---

## 5. Package as a Namespace

Consider these two classes:

```text
com.example.customer.User

com.example.admin.User
```

Answer:

1. Do both classes have the same simple name?
2. Do they have the same fully qualified name?
3. How do packages prevent the two `User` classes from having the same identity?

---

## 6. Unnamed Package

Consider:

```java
public class Hello {
}
```

There is no `package` declaration.

Answer:

**Does the class have no package at all, or does it belong to the unnamed package?**

---

## 7. Mental Model

Complete:

```text
Package
   ↓
Groups related Java types
   ↓
Provides a namespace
   ↓
Commonly maps to directory structure
```

Explain the flow in your own words.

---

## 📝 How to Complete the Assignment

Create the directories and Java source file yourself and record the actual commands you use.

---

## 🚀 Submission Requirements

- Create the requested package structure.
- Correctly write the package declaration.
- Compile and run a packaged class.
- Explain simple names and fully qualified names.
- Explain the unnamed package.
- Complete `solution.md`.

---

## 💻 Git Submission Guide

```bash
git switch -c assignment/packages

git status

git add .

git commit -m "Java Assignment: Packages"

git push origin assignment/packages
```

Create a Pull Request after pushing.

---

## ⏰ Deadline

**Due Date:** 2026-08-23