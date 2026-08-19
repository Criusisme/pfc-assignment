# Assignment 04: Java Imports

In this lesson, we learned how Java refers to types from other packages.

You learned the difference between a fully qualified type name and a simple type name, what an `import` declaration does, and why some common Java classes such as `String` do not require an explicit import.

---

## 🎯 Task

### 1. Use a Fully Qualified Type Name

Create:

```text
Main.java
```

Add:

```java
public class Main {

    public static void main(String[] args) {
        java.util.Scanner scanner =
                new java.util.Scanner(System.in);

        System.out.print("Enter your name: ");

        String name = scanner.nextLine();

        System.out.println("Hello, " + name);
    }
}
```

Compile and run the program.

Record the output.

---

## 2. Add an Import

Modify the file:

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter your name: ");

        String name = scanner.nextLine();

        System.out.println("Hello, " + name);
    }
}
```

Compile and run again.

Answer:

**Did importing `Scanner` change what the program does, or did it change how the type name can be written?**

---

## 3. Fully Qualified Name vs Simple Name

Complete:

```text
Fully Qualified Name:
[ ? ]

Simple Name:
[ ? ]
```

using `Scanner` as the example.

Then explain the difference.

---

## 4. What Does `import` Actually Do?

Choose the correct explanation and justify your answer.

Does `import`:

1. Download a library?
2. Copy another class into the current file?
3. Install Java software?
4. Allow a type from another package to be referred to by its simple name?

Explain your choice.

---

## 5. Why Does `String` Not Need an Import?

The program contains:

```java
String name;
System.out.println("Hello");
```

But does not contain:

```java
import java.lang.String;
import java.lang.System;
```

Answer:

1. What package contains `String`?
2. What package contains `System`?
3. Why can they be used without an explicit import?

---

## 6. Same Package

Suppose:

```java
package com.example.shop;

public class Customer {
}
```

and:

```java
package com.example.shop;

public class Main {

    Customer customer;
}
```

Answer:

**Does `Main` normally need to import `Customer`? Why or why not?**

---

## 7. Complete Java Source File Structure

Consider:

```java
package com.example.demo;

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
    }
}
```

Identify:

1. Package declaration
2. Import declaration
3. Class declaration
4. Main method
5. Statement inside the method

---

## 8. Complete the Mental Model

Explain:

```text
package
   ↓
Where does this type belong?

import
   ↓
Which external type names can I use conveniently?

class
   ↓
What type am I declaring?

main
   ↓
Where does the application start?

statements
   ↓
What does the program do?
```

---

## 📝 How to Complete the Assignment

Run both `Scanner` versions and complete every section in `solution.md`.

---

## 🚀 Submission Requirements

- Demonstrate both fully qualified and imported type names.
- Explain what `import` does and does not do.
- Explain why `java.lang` types do not require explicit imports.
- Explain same-package type access.
- Identify the complete Java source file structure.
- Complete all placeholders.

---

## 💻 Git Submission Guide

```bash
git switch -c assignment/imports

git status

git add .

git commit -m "Java Assignment: Imports"

git push origin assignment/imports
```

Create a Pull Request after pushing.

---

## ⏰ Deadline

**Due Date:** 2026-08-23