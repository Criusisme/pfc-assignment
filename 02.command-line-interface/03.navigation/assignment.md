# Assignment 03: Filesystem Navigation

Welcome to Command Line Assignment 03!

In this lesson, we learned how to move through the filesystem using `cd`, how to distinguish **absolute paths** from **relative paths**, and how to use the special path symbols `/`, `~`, `.`, and `..`.

In this assignment, you will navigate your own filesystem using only the Terminal.

---

## 🎯 Task

### 1. Return to Your Home Directory

Run:

```bash
cd ~
```

Then verify your location:

```bash
pwd
```

Record the output in `solution.md`.

Answer:

- What does `~` represent?
- Why is `pwd` useful after changing directories?

---

### 2. Navigate into an Existing Directory

First list the contents of your home directory:

```bash
ls
```

Choose **one existing directory** from the output.

Examples might include:

- `Documents`
- `Downloads`
- `Desktop`
- another directory that exists on your system

Move into that directory using `cd`.

Example:

```bash
cd Documents
```

> Use a directory that actually exists on your computer.

Then run:

```bash
pwd
```

Record:

- The directory name you selected.
- The command you used.
- The resulting path.

---

### 3. Move Back to the Parent Directory

From inside the directory selected in Task 2, run:

```bash
cd ..
```

Then:

```bash
pwd
```

Answer:

**(a)** What does `..` represent?

**(b)** Where did you move after running `cd ..`?

---

### 4. Absolute Path Navigation

Return to your home directory:

```bash
cd ~
pwd
```

Copy the path returned by `pwd`.

Now move away from your home directory into an existing directory.

Then use the complete home-directory path from `pwd` to return home.

Example only:

```bash
cd /home/student
```

or on macOS:

```bash
cd /Users/student
```

Record the actual command you used.

---

### 5. Relative Path Navigation

From your home directory, choose an existing child directory.

Navigate into it using only its directory name.

Example:

```bash
cd Documents
```

Explain why this is a **relative path** instead of an absolute path.

---

### 6. Path Symbols

Match each symbol with its meaning.

| Symbol | Meaning |
|--------|---------|
| `/`    | ?       |
| `~`    | ?       |
| `.`    | ?       |
| `..`   | ?       |

Then answer:

**What is the difference between `.` and `..`?**

---

### 7. Navigation Challenge

Complete the following sequence using the Terminal.

1. Go to your home directory.
2. Verify the location.
3. List its contents.
4. Enter one existing child directory.
5. Verify the new location.
6. Return to the parent directory.
7. Verify that you are back.
8. Clear the terminal.

Write the commands you used **in the exact order** in `solution.md`.

---

## 📝 How to Complete the Assignment

Run each navigation exercise on your own system and record your actual commands and relevant output in `solution.md`.

> **⚠️ Important:** Directory names differ between computers. Do not blindly copy example paths from this assignment.

---

## 🚀 Submission Requirements

- Use directories that actually exist on your machine.
- Record your actual commands.
- Correctly explain absolute and relative paths.
- Correctly identify `/`, `~`, `.`, and `..`.
- Complete the Navigation Challenge.
- Replace all `[placeholder]` texts in `solution.md`.
- AI-generated answers are not allowed.

> **Privacy Note:** You may replace a personal username in copied paths with `<username>` before submitting.

---

## 💻 Git Submission Guide

```bash
# 1. Create and switch to a new branch
git switch -c assignment/cli-ep-03

# 2. Check your changes
git status

# 3. Stage your solution
git add .

# 4. Commit your work
git commit -m "CLI Episode 03: Filesystem Navigation"

# 5. Push your branch
git push origin assignment/cli-ep-03
```

**Final Step:** Create a Pull Request from `assignment/cli-ep-03` to the main repository.

---

## ⏰ Deadline

**Due Date:** 2026-08-16