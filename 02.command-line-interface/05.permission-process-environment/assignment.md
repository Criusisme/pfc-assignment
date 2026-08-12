# Assignment 05: Permissions, Processes, and Developer Environment

Welcome to Command Line Assignment 05!

In this lesson, we explored how Unix-style systems control access to files, how running programs are represented as processes, and how the shell uses environment variables such as `PATH` to locate commands.

We also introduced several command-line tools that developers commonly use.

The main commands and concepts covered in this lesson include:

* File permissions: `r`, `w`, `x`
* `ls -l`
* `chmod`
* `sudo`
* `ps`
* `kill`
* `Ctrl+C`
* Environment variables
* `HOME`
* `USER`
* `PATH`
* `echo`
* `which`
* `man`
* `--help`
* `history`
* Developer commands such as `java`, `javac`, `git`, `curl`, and `ssh`

In this assignment, you will inspect your own system and complete a series of practical command-line exercises.

---

## 🎯 Task

### 1. Inspect File Permissions

Create a practice directory inside your home directory.

Use:

```bash
mkdir cli-assignment-05
cd cli-assignment-05
```

Create a shell script file:

```bash
touch hello.sh
```

Add the following content:

```bash
echo 'echo "Hello from the shell script"' > hello.sh
```

Now inspect the file:

```bash
ls -l hello.sh
```

Record the output in `solution.md`.

Then answer:

**(a)** What do `r`, `w`, and `x` represent?

**(b)** Does `hello.sh` currently have execute permission?

**(c)** Which part of the `ls -l` output represents the file permissions?

---

### 2. Add Execute Permission

Try to execute the script:

```bash
./hello.sh
```

Record what happens.

Now add execute permission:

```bash
chmod +x hello.sh
```

Verify the permission again:

```bash
ls -l hello.sh
```

Then execute:

```bash
./hello.sh
```

Answer:

**(a)** What did `chmod +x` change?

**(b)** What was different before and after adding execute permission?

---

### 3. Understanding `sudo`

Answer the following questions in your own words.

**(a)** What is `sudo` used for?

**(b)** Why should developers avoid using `sudo` unnecessarily?

**(c)** Should every permission error be solved by adding `sudo`? Explain your answer.

> **Important:** You do not need to run a destructive or administrative command for this task.

---

### 4. Inspect Running Processes

Run:

```bash
ps
```

Record several entries from the output.

Then answer:

**(a)** What is a process?

**(b)** What is a PID?

**(c)** Why does each process need a PID?

---

### 5. Start and Stop a Process

Start a long-running command:

```bash
ping 127.0.0.1
```

Let it run for a few seconds.

Then stop it using:

```text
Ctrl+C
```

Answer:

**(a)** What happened while `ping` was running?

**(b)** What happened after pressing `Ctrl+C`?

**(c)** Why is `Ctrl+C` useful when working in a terminal?

> On some systems, the exact `ping` output may differ.

---

### 6. Inspect a Process with `ps`

Open a second Terminal window or tab.

In the first Terminal, run:

```bash
ping 127.0.0.1
```

In the second Terminal, inspect running processes.

You may use:

```bash
ps
```

or, if needed:

```bash
ps aux
```

Find the running `ping` process if it appears.

Record:

* The process name
* Its PID

Then stop the `ping` command with `Ctrl+C`.

---

### 7. Stop a Process Using `kill`

Start another long-running process:

```bash
ping 127.0.0.1
```

Find its PID from another Terminal.

Then stop it using:

```bash
kill [PID]
```

Replace `[PID]` with the actual process ID.

Record:

* The PID
* The `kill` command you used
* What happened to the running process

Then explain the difference between:

```text
Ctrl+C
```

and:

```text
kill PID
```

---

## 8. Environment Variables

Display your home directory environment variable:

```bash
echo $HOME
```

Then display your username:

```bash
echo $USER
```

Record the outputs.

Answer:

**(a)** What is an environment variable?

**(b)** What does `$HOME` contain?

**(c)** What does `$USER` contain?

> If `$USER` is not available in your environment, record that observation instead.

---

## 9. Inspect `PATH`

Run:

```bash
echo $PATH
```

Record the output.

Your output may look similar to:

```text
/usr/local/bin:/usr/bin:/bin
```

Your actual result will probably contain more directories.

Answer:

**(a)** What is `PATH`?

**(b)** Why does `PATH` contain multiple directories?

**(c)** What separator is used between directories in a Unix-style `PATH`?

---

## 10. How the Shell Finds Commands

Run:

```bash
which ls
```

Then try any available developer command, for example:

```bash
which java
```

or:

```bash
which git
```

Record the results.

Answer:

**(a)** What does `which` tell you?

**(b)** How is `which` related to `PATH`?

**(c)** What might happen if a command is installed but its directory is not included in `PATH`?

---

## 11. Getting Help

Use at least two of the following methods to inspect help information.

Example:

```bash
ls --help
```

or:

```bash
man ls
```

You may also inspect your shell command history:

```bash
history
```

Record which commands you used.

Then answer:

**(a)** Why is using help commands better than trying to memorize every option?

**(b)** What is the purpose of `man`?

**(c)** What does `history` show?

> `ls --help` may behave differently on some macOS versions. If it is unavailable, use `man ls`.

---

## 12. Developer CLI Check

Run the following commands that are available on your computer.

You do not need to install missing tools for this task.

Try:

```bash
git --version
```

```bash
java --version
```

```bash
javac --version
```

```bash
curl --version
```

If you have SSH installed:

```bash
ssh -V
```

Record the output of each available command.

For any unavailable command, write:

```text
Not available on my system.
```

Then answer:

**Why do developer tools often provide command-line interfaces?**

---

## 13. Final Challenge

Complete the following sequence.

1. Go to your home directory.
2. Enter `cli-assignment-05`.
3. Verify your current location.
4. Inspect `hello.sh` permissions.
5. Ensure `hello.sh` has execute permission.
6. Execute the script.
7. Display `$HOME`.
8. Display `$PATH`.
9. Find the location of `git` or `java`.
10. Display the version of that developer tool.
11. Display the recent command history.

Write the commands in the exact order you used them.

---

## 📝 How to Complete the Assignment

Run the required commands on your own computer and record your actual commands, outputs, and explanations in the provided `solution.md`.

> **⚠️ Important:** Do not write your answers in this `assignment.md` file.

---

## 🚀 Submission Requirements

* Complete every task.
* Record actual outputs from your own terminal.
* Correctly explain `r`, `w`, and `x`.
* Demonstrate `chmod +x`.
* Explain the purpose of `sudo`.
* Demonstrate process inspection and termination.
* Correctly explain environment variables and `PATH`.
* Demonstrate `which`.
* Use at least two help-related commands.
* Check the developer CLI tools available on your system.
* Replace all `[placeholder]` values in `solution.md`.
* Write explanations in your own words.
* AI-generated answers are not allowed.

> **Privacy Note:** You may replace personal usernames or sensitive path segments with `<username>` before submitting.

---

## 💻 Git Submission Guide

```bash

# 1. Create and switch to a new branch

git switch -c assignment/cli-ep-05

# 2. Check your changes

git status

# 3. Stage your solution

git add .

# 4. Commit your work

git commit -m "CLI Episode 05: Permissions Processes and Environment"

# 5. Push your branch

git push origin assignment/cli-ep-05
```

**Final Step:** Open your forked repository on GitHub and create a Pull Request from `assignment/cli-ep-05` to the main repository.

---

## ⏰ Deadline

**Due Date:** 2026-08-16
