# **Command-Line Cheat Sheet**

**Course:** Master the Command Line: From Basics to Productivity

---

## **1. Navigation**

| **Command** | **Description**                  |
| ----------- | -------------------------------- |
| `pwd`       | Print current working directory  |
| `ls`        | List files in current directory  |
| `ls -l`     | List files with details          |
| `ls -a`     | List all files, including hidden |
| `cd <dir>`  | Change directory                 |
| `cd ..`     | Move up one directory level      |
| `cd ~`      | Go to home directory             |
| `tab`       | Auto-complete file/folder names  |

---

## **2. File & Directory Management**

| **Command**                   | **Description**                 |
| ----------------------------- | ------------------------------- |
| `mkdir <dir>`                 | Create a new directory          |
| `touch <file>`                | Create a new empty file         |
| `cp <src> <dest>`             | Copy a file or directory        |
| `mv <src> <dest>`             | Move or rename a file/directory |
| `rm <file>`                   | Delete a file                   |
| `rmdir <dir>`                 | Delete an empty directory       |
| `cat <file>`                  | Display file contents           |
| `less <file>` / `more <file>` | View file page by page          |

---

## **3. Text Processing**

| **Command**               | **Description**                |      |       |                                 |
| ------------------------- | ------------------------------ | ---- | ----- | ------------------------------- |
| `grep "<pattern>" <file>` | Search for a pattern in a file |      |       |                                 |
| `wc <file>`               | Count lines, words, characters |      |       |                                 |
| `sort <file>`             | Sort lines alphabetically      |      |       |                                 |
| `uniq <file>`             | Remove duplicate lines         |      |       |                                 |
| `cat <file>               | grep "<pattern>"               | sort | uniq` | Combine commands for processing |

---

## **4. System Monitoring**

| **Command**  | **Description**                   |
| ------------ | --------------------------------- |
| `df -h`      | Check disk space (human-readable) |
| `du -sh *`   | Check folder sizes                |
| `free -h`    | Check memory usage                |
| `ps aux`     | List running processes            |
| `top`        | Monitor processes in real time    |
| `kill <PID>` | Terminate a process by PID        |

---

## **5. Redirection & Pipes**

| **Command** | **Description**                            |                                       |                                         |
| ----------- | ------------------------------------------ | ------------------------------------- | --------------------------------------- |
| `>`         | Redirect output to a file (overwrite)      |                                       |                                         |
| `>>`        | Append output to a file                    |                                       |                                         |
| `<`         | Use file as input to a command             |                                       |                                         |
| `           | `                                          | Pipe output of one command to another |                                         |
| `&&`        | Run next command only if previous succeeds |                                       |                                         |
| `           |                                            | `                                     | Run next command only if previous fails |

---

## **6. Handy Tips**

* Use `history` to see previously executed commands
* Use `Ctrl + C` to stop a running command
* Use `Tab` for auto-completion
* Use aliases for frequently used commands (`alias ll='ls -l'`)
* Keep your shell customized (`.bashrc`, `.zshrc`)

---

## **7. Mini Project Commands (Examples)**

**Create folder & files:**

```bash
mkdir project_lab && cd project_lab
touch file1.txt file2.txt file3.txt
```

**Log Analyzer:**

```bash
grep "error" logfile.txt | sort | uniq > error_summary.txt
```

**File Organizer:**

```bash
mkdir images docs && mv *.jpg images/ && mv *.txt docs/
```

---

✅ **Tip:** Print this cheat sheet and keep it by your computer while practicing—the more you use it, the faster you’ll master the command line!

---

