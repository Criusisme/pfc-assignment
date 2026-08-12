# 📝 Solution: Files, Content, Search, and Pipelines

**Student Name:** [Your Name]
**Date:** [YYYY-MM-DD]

---

## 1. Practice Workspace

### Commands Used

```bash
[command 1]
[command 2]
[command 3]
[command 4]
[command 5]
```

### `pwd` Output

```text
[Paste your output here]
```

### Directory Contents

```text
[Paste or describe your ls output here]
```

---

## 2. Create and Manage Files

Write the commands in the exact order you used them.

```bash
[create notes.txt]

[copy notes.txt to backup/notes.txt]

[copy notes.txt to temp-notes.txt]

[move temp-notes.txt into notes/]

[rename it to old-notes.txt]

[create delete-me.txt]

[delete delete-me.txt]
```

### Final Check

```bash
[Write the commands you used to verify the final files/directories]
```

### Observation

> [Briefly explain the difference between `cp` and `mv`.]

---

## 3. Writing Content with `echo`

### Commands Used

```bash
[Write the command that creates/overwrites notes.txt]

[Write the append commands here]
```

### `notes.txt` Content

```text
[Paste the output of cat notes.txt]
```

### (a) What Does `>` Do?

> [Write your answer here...]

### (b) What Does `>>` Do?

> [Write your answer here...]

### (c) What Happens When `>` Is Used on an Existing File?

> [Write your answer here...]

---

## 4. Sample Log File

### Commands Used

```bash
[Write your echo > command here]

[Write your echo >> commands here]
```

### Verification

Command:

```bash
cat logs/application.log
```

Output:

```text
[Paste the complete output here]
```

---

## 5. Inspecting File Content

### (a) First 3 Lines

Command:

```bash
[Write your command here]
```

Output:

```text
[Paste the output here]
```

---

### (b) Last 3 Lines

Command:

```bash
[Write your command here]
```

Output:

```text
[Paste the output here]
```

---

### (c) Using `less`

Command:

```bash
[Write the command used to open the file]
```

Search expression:

```text
[Write how you searched for ERROR]
```

Next match key:

```text
[Write the key here]
```

Exit key:

```text
[Write the key here]
```

### Short Explanation

What is the advantage of using `less` instead of `cat` for a very large file?

> [Write your answer here...]

---

## 6. Searching with `grep`

### (a) ERROR Lines

Command:

```bash
[Write your command here]
```

Output:

```text
[Paste the output here]
```

---

### (b) WARN Lines

Command:

```bash
[Write your command here]
```

Output:

```text
[Paste the output here]
```

---

### (c) ERROR Lines with Line Numbers

Command:

```bash
[Write your command here]
```

Output:

```text
[Paste the output here]
```

---

### (d) Count INFO Lines

Command:

```bash
[Write your command here]
```

Output:

```text
[Paste the output here]
```

---

## 7. Redirecting Search Results

### Redirect ERROR Lines

Command:

```bash
[Write your command here]
```

### Initial `errors.txt`

```text
[Paste the output of cat errors.txt]
```

---

### Append WARN Lines

Command:

```bash
[Write your command here]
```

### Final `errors.txt`

```text
[Paste the final file content here]
```

### Explanation

Why did you use `>>` instead of `>` for the WARN lines?

> [Write your answer here...]

---

## 8. Pipelines

### Task A — Find `.txt` Entries

Command:

```bash
[Write your pipeline here]
```

Output:

```text
[Paste the output here]
```

---

### Task B — `cat` and `grep`

Command:

```bash
[Write your pipeline here]
```

Output:

```text
[Paste the output here]
```

### Shorter Version

```bash
[Write the shorter grep command here]
```

### Why Is `cat` Not Required Here?

> [Write your explanation here...]

---

## 9. Final Challenge

### Commands Used

Write the commands in the exact order you used them.

```bash
[create server.log]

[append the remaining lines]

[display the file]

[display the last 2 lines]

[search ERROR lines]

[redirect ERROR lines]

[display server-errors.txt]

[pipeline for .txt entries]
```

---

### `server.log`

```text
[Paste the final server.log content here]
```

### `server-errors.txt`

```text
[Paste the final server-errors.txt content here]
```

---

## Final Reflection

### 1. Which command was the most useful in this assignment?

> [Write your answer here...]

### 2. Explain the following workflow in your own words:

```text
command → output → pipe/redirection → another command or file
```

> [Write your explanation here...]

### 3. Complete the Mental Model

```text
head = [answer]

tail = [answer]

less = [answer]

grep = [answer]

> = [answer]

>> = [answer]

| = [answer]
```