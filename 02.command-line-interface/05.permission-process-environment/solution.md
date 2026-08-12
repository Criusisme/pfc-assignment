# 📝 Solution: Permissions, Processes, and Developer Environment

**Student Name:** [Your Name]
**Date:** [YYYY-MM-DD]

---

## 1. Inspect File Permissions

### Commands Used

```bash
mkdir cli-assignment-05
cd cli-assignment-05
touch hello.sh
echo 'echo "Hello from the shell script"' > hello.sh
ls -l hello.sh
```

### `ls -l` Output

```text
[Paste your actual output here]
```

### (a) `r`, `w`, and `x`

* `r` = [answer]
* `w` = [answer]
* `x` = [answer]

### (b) Does the File Have Execute Permission?

> [Write your answer here...]

### (c) Permission Section

> [Identify the permission section from your output...]

---

## 2. Add Execute Permission

### Before Adding Execute Permission

Command:

```bash
./hello.sh
```

Result:

```text
[Write or paste what happened]
```

---

### Add Permission

```bash
chmod +x hello.sh
```

### Permission After `chmod`

```bash
ls -l hello.sh
```

Output:

```text
[Paste your output here]
```

---

### Execute the Script

```bash
./hello.sh
```

Output:

```text
[Paste the output here]
```

### (a) What Did `chmod +x` Change?

> [Write your answer here...]

### (b) Before vs After

> [Explain the difference...]

---

## 3. Understanding `sudo`

### (a) What Is `sudo` Used For?

> [Write your answer here...]

### (b) Why Should It Be Used Carefully?

> [Write your answer here...]

### (c) Should Every Permission Error Be Solved with `sudo`?

> [Explain your answer...]

---

## 4. Inspect Running Processes

Command:

```bash
ps
```

### Sample Output from My System

```text
[Paste several lines from your output here]
```

### (a) What Is a Process?

> [Write your answer here...]

### (b) What Is a PID?

> [Write your answer here...]

### (c) Why Does a Process Need a PID?

> [Write your answer here...]

---

## 5. Start and Stop a Process

Command:

```bash
ping 127.0.0.1
```

### What Happened?

> [Describe the output while the command was running...]

### Stop Command

```text
Ctrl+C
```

### After Pressing `Ctrl+C`

> [Describe what happened...]

### Why Is `Ctrl+C` Useful?

> [Write your answer here...]

---

## 6. Inspect a Running Process

### Command Started

```bash
ping 127.0.0.1
```

### Process Inspection Command

```bash
[Write the ps command you used]
```

### Process Found

**Process Name:** [process name]

**PID:** [PID]

### Observation

> [Explain how you identified the process...]

---

## 7. Stop a Process with `kill`

### Process PID

```text
[PID]
```

### Command Used

```bash
kill [actual PID]
```

### Result

> [Describe what happened...]

### `Ctrl+C` vs `kill`

**Ctrl+C:**

> [Explain...]

**kill PID:**

> [Explain...]

---

## 8. Environment Variables

### `$HOME`

Command:

```bash
echo $HOME
```

Output:

```text
[Paste your output here]
```

### `$USER`

Command:

```bash
echo $USER
```

Output:

```text
[Paste your output here]
```

### (a) What Is an Environment Variable?

> [Write your answer here...]

### (b) What Does `$HOME` Represent?

> [Write your answer here...]

### (c) What Does `$USER` Represent?

> [Write your answer here...]

---

## 9. Inspect `PATH`

Command:

```bash
echo $PATH
```

Output:

```text
[Paste your PATH here]
```

### (a) What Is `PATH`?

> [Write your answer here...]

### (b) Why Does It Contain Multiple Directories?

> [Write your answer here...]

### (c) Directory Separator

> [Write your answer here...]

---

## 10. How the Shell Finds Commands

### `ls`

Command:

```bash
which ls
```

Output:

```text
[Paste your output here]
```

### Developer Tool

Command:

```bash
[Write which java, which git, or another command]
```

Output:

```text
[Paste your output here]
```

### (a) What Does `which` Show?

> [Write your answer here...]

### (b) Relationship Between `which` and `PATH`

> [Explain...]

### (c) Command Not Included in `PATH`

> [Explain what may happen...]

---

## 11. Getting Help

### Help Method 1

Command:

```bash
[Write your command here]
```

Observation:

> [What information did you find?]

---

### Help Method 2

Command:

```bash
[Write your command here]
```

Observation:

> [What information did you find?]

---

### Command History

Command:

```bash
history
```

Observation:

> [Describe what was displayed...]

### (a) Why Use Help Instead of Memorizing Everything?

> [Write your answer here...]

### (b) Purpose of `man`

> [Write your answer here...]

### (c) Purpose of `history`

> [Write your answer here...]

---

## 12. Developer CLI Check

### Git

Command:

```bash
git --version
```

Output:

```text
[Paste output or write "Not available on my system."]
```

---

### Java

Command:

```bash
java --version
```

Output:

```text
[Paste output or write "Not available on my system."]
```

---

### Java Compiler

Command:

```bash
javac --version
```

Output:

```text
[Paste output or write "Not available on my system."]
```

---

### curl

Command:

```bash
curl --version
```

Output:

```text
[Paste output or write "Not available on my system."]
```

---

### SSH

Command:

```bash
ssh -V
```

Output:

```text
[Paste output or write "Not available on my system."]
```

---

### Why Do Developer Tools Provide CLI Interfaces?

> [Write your answer here...]

---

## 13. Final Challenge

Write the commands in the exact order you used them.

```bash
[go to home directory]

[enter cli-assignment-05]

[verify current location]

[inspect hello.sh permissions]

[add execute permission if necessary]

[execute hello.sh]

[display HOME]

[display PATH]

[find git or java]

[display its version]

[display command history]
```

---

## Final Reflection

### 1. Permissions

Explain the following permission symbols in your own words:

```text
r = [answer]
w = [answer]
x = [answer]
```

---

### 2. Processes

Complete the mental model:

```text
Process = [answer]

PID = [answer]

Ctrl+C = [answer]

kill = [answer]
```

---

### 3. Developer Environment

Complete the mental model:

```text
Environment Variable = [answer]

HOME = [answer]

PATH = [answer]

which = [answer]
```

---

### 4. Final Question

Explain this flow in your own words:

```text
Type a command
↓
Shell reads the command
↓
Shell searches PATH
↓
Executable is found
↓
Program runs as a process
↓
Program produces output
```

> [Write your explanation here...]
