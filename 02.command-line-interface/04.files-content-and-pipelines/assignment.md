# Assignment 04: Files, Content, Search, and Pipelines

Welcome to Command Line Assignment 04!

In this lesson, we learned how to create and manage files and directories, write text into files, inspect file content, search for matching lines, redirect command output, and connect commands using pipelines.

The main commands and operators covered in this lesson include:

- `mkdir`
- `touch`
- `cp`
- `mv`
- `rm`
- `echo`
- `cat`
- `head`
- `tail`
- `less`
- `grep`
- `>`
- `>>`
- `|`

In this assignment, you will build a small command-line workspace and complete a practical workflow using these tools.

---

## 🎯 Task

### 1. Create Your Practice Workspace

Go to your home directory and create the following structure:

```text
cli-assignment-04/
├── logs/
├── notes/
└── backup/
```

Use command-line commands only.

After creating the structure:

1. Move into `cli-assignment-04`.
2. Run `pwd`.
3. Run `ls`.

Record the commands you used and the output of `pwd` in `solution.md`.

---

### 2. Create and Manage Files

Inside `cli-assignment-04`, create an empty file named:

```text
notes.txt
```

Then complete the following tasks:

1. Copy `notes.txt` to `backup/notes.txt`.
2. Copy `notes.txt` again as `temp-notes.txt`.
3. Move `temp-notes.txt` into the `notes` directory.
4. Rename it to `old-notes.txt`.
5. Create another temporary file called `delete-me.txt`.
6. Delete `delete-me.txt`.

Record the commands in the exact order you used them.

---

### 3. Write Content with `echo`

Write the following first line into `notes.txt` using `echo` and `>`:

```text
Command Line Notes
```

Then append the following lines using `echo` and `>>`:

```text
pwd shows the current directory
ls lists files and directories
cd changes the current directory
grep searches for matching lines
```

After writing the content, display the entire file using `cat`.

Answer the following questions:

**(a)** What does `>` do?

**(b)** What does `>>` do?

**(c)** What can happen to existing file content if you use `>` on a file that already contains data?

---

### 4. Create a Sample Log File

Create the file:

```text
logs/application.log
```

The file must contain the following lines:

```text
INFO Application started
INFO Database connected
WARN Memory usage is high
ERROR Payment service unavailable
INFO Retrying payment
ERROR Payment retry failed
WARN Disk space is low
INFO Application stopped
```

Use `echo`, `>`, and `>>` to create the file.

After creating it, use:

```bash
cat logs/application.log
```

to verify the content.

---

### 5. Inspect File Content

Use the `logs/application.log` file from Task 4.

Run commands to complete the following tasks:

**(a)** Display the first **3 lines** of the file.

**(b)** Display the last **3 lines** of the file.

**(c)** Open the file using `less`.

While inside `less`:

1. Search for `ERROR`.
2. Move to the next matching result.
3. Exit `less`.

In `solution.md`, write:

- The command used for Task (a).
- The command used for Task (b).
- The command used to open `less`.
- The key or search expression used to search for `ERROR`.
- The key used to move to the next match.
- The key used to exit.

---

### 6. Search with `grep`

Using `logs/application.log`, complete the following searches.

**(a)** Display only lines containing:

```text
ERROR
```

**(b)** Display only lines containing:

```text
WARN
```

**(c)** Display `ERROR` lines together with their line numbers.

**(d)** Count how many lines contain `INFO`.

Record both the commands and outputs in `solution.md`.

---

### 7. Redirect Search Results

Search for all `ERROR` lines in `logs/application.log` and redirect the result into:

```text
errors.txt
```

Then display `errors.txt` using `cat`.

After that, append all `WARN` lines from `logs/application.log` into the same `errors.txt` file.

Display the final contents of `errors.txt`.

Your final file should contain both `ERROR` and `WARN` entries.

---

### 8. Work with Pipelines

Complete the following tasks using the pipe operator `|`.

#### Task A

Use `ls -la` together with `grep` to display only entries containing:

```text
.txt
```

#### Task B

Use `cat` and `grep` together to display only `ERROR` lines from:

```text
logs/application.log
```

Then answer:

**Why can Task B also be written without using `cat`?**

Write the shorter command in `solution.md`.

---

### 9. Final Challenge

Complete the following workflow using as few commands as reasonably possible.

Create a file called:

```text
server.log
```

with the following content:

```text
INFO Server started
ERROR Database unavailable
INFO Retrying connection
ERROR Connection timeout
INFO Server stopped
```

Then:

1. Display the entire file.
2. Display only the last 2 lines.
3. Search for all `ERROR` lines.
4. Redirect the `ERROR` lines into `server-errors.txt`.
5. Display `server-errors.txt`.
6. Use a pipeline to display only `.txt` entries from the current directory.

Write all commands in the exact order you used them.

---

## 📝 How to Complete the Assignment

Run all commands on your own computer and record the required commands, outputs, and explanations in the provided `solution.md`.

> **⚠️ Important:** Do not write your answers in this `assignment.md` file.

---

## 🚀 Submission Requirements

- Complete every task.
- Use command-line commands only.
- Record commands in the order you actually used them.
- Use `>` correctly for overwrite/redirection.
- Use `>>` correctly for append.
- Demonstrate `head`, `tail`, `less`, and `grep`.
- Demonstrate at least one pipeline using `|`.
- Replace every `[placeholder]` in `solution.md`.
- Write explanations in your own words.
- AI-generated answers are not allowed.

> **Privacy Note:** If a copied path contains your personal username, you may replace only that portion with `<username>`.

---

## 💻 Git Submission Guide

```bash
# 1. Create and switch to a new branch
git switch -c assignment/cli-ep-04

# 2. Check your changes
git status

# 3. Stage your solution
git add .

# 4. Commit your work
git commit -m "CLI Episode 04: Files Content Search and Pipelines"

# 5. Push your branch
git push origin assignment/cli-ep-04
```

**Final Step:** Open your forked repository on GitHub and create a Pull Request from `assignment/cli-ep-04` to the main repository.

---

## ⏰ Deadline

**Due Date:** 2026-08-16