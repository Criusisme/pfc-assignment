# Assignment 02: Filesystem Tree and Your Current Location

Welcome to Command Line Assignment 02!

In this lesson, we explored how a Unix-style filesystem is organized as a **tree**, the meaning of the **root directory `/`**, the concept of a **working directory**, and how to inspect your current location and its contents using `pwd` and `ls`.

This assignment combines short concept questions with terminal practice.

---

## 🎯 Task

### 1. Understanding the Filesystem Tree

Consider the following simplified filesystem:

```text
/
├── bin
├── etc
├── home
│   └── student
│       ├── Documents
│       ├── Downloads
│       └── projects
└── usr
```

Answer the following questions:

**(a)** What does `/` represent?

**(b)** What is the parent directory of `student`?

**(c)** Write the absolute path to the `projects` directory.

**(d)** Are `Documents`, `Downloads`, and `projects` files or directories in this example?

---

### 2. Find Your Current Working Directory

Open your Terminal and run:

```bash
pwd
```

Copy the output into `solution.md`.

Then answer:

- What does `pwd` mean?
- What information did the command return?
- Is the returned path an absolute path or a relative path?

---

### 3. Inspect Your Current Directory

Run:

```bash
ls
```

Copy at least **three entries** from the output into `solution.md`.

If fewer than three entries are displayed, record all available entries instead.

Then run:

```bash
ls -l
```

Answer:

- What changed compared with plain `ls`?
- What additional information can you observe?

---

### 4. Hidden Files

Run:

```bash
ls -a
```

Compare the result with:

```bash
ls
```

Answer:

**(a)** Did additional entries appear?

**(b)** What is special about names that begin with a dot (`.`) on Unix-style systems?

**(c)** Write two examples of dot-prefixed entries from your output if available.

---

### 5. Final Observation

Explain the difference between:

- **Filesystem**
- **Directory**
- **Working Directory**

Use your own words.

---

## 📝 How to Complete the Assignment

Perform the terminal exercises on your own computer and record the required outputs and explanations in `solution.md`.

> **⚠️ Important:** Do not modify `assignment.md`.

---

## 🚀 Submission Requirements

- Run the commands yourself.
- Record your actual `pwd` output.
- Record entries from your own `ls` output.
- Explain what `ls -l` and `ls -a` changed.
- Do not copy another student's terminal output.
- Replace every `[placeholder]` in `solution.md`.
- AI-generated answers are not allowed.

> **Privacy Note:** If your path contains information you do not want to publish, you may replace only the sensitive username portion with `<username>`.

---

## 💻 Git Submission Guide

```bash
# 1. Create and switch to a new branch
git switch -c assignment/cli-ep-02

# 2. Check your changes
git status

# 3. Stage your solution
git add .

# 4. Commit your work
git commit -m "CLI Episode 02: Filesystem Tree"

# 5. Push your branch
git push origin assignment/cli-ep-02
```

**Final Step:** Open your forked repository on GitHub and create a Pull Request from `assignment/cli-ep-02`.

---

## ⏰ Deadline

**Due Date:** 2026-08-15