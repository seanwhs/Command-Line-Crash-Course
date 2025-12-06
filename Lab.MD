# **Command-Line Crash Course – Lab Exercises**

**Duration:** 3–4 hours (interspersed with theory)
**Tools Required:** Terminal (macOS/Linux) or Git Bash / Windows Terminal (Windows)

---

## **Lab Overview**

**Goal:** Gain hands-on experience with common command-line tasks. By the end of this lab, learners will:

* Navigate the filesystem efficiently
* Manage files and directories
* Use text processing and system commands
* Create a mini CLI utility project

---

## **Lab 1: Navigating the Filesystem (30 min)**

**Objectives:** Learn basic navigation and file inspection commands.

**Exercises:**

1. Display the current directory:

```bash
pwd
```

2. List files and directories with details:

```bash
ls -l
```

3. Change directories:

```bash
cd ..
cd /path/to/directory
```

4. Use tab completion to explore directories
5. Check command history:

```bash
history
```

**Deliverable:** Learners should be able to move around the filesystem confidently.

---

## **Lab 2: File & Directory Management (45 min)**

**Objectives:** Create, move, copy, and remove files/directories.

**Exercises:**

1. Create a project folder:

```bash
mkdir my_project
cd my_project
```

2. Create files:

```bash
touch file1.txt file2.txt
```

3. Copy and move files:

```bash
cp file1.txt copy_file1.txt
mv file2.txt backup_file2.txt
```

4. Delete files and directories:

```bash
rm copy_file1.txt
rmdir my_old_folder
```

5. View contents of files:

```bash
cat file1.txt
less file1.txt
```

**Deliverable:** Organize a mini project folder with at least 3 files and subdirectories.

---

## **Lab 3: Text Processing (45 min)**

**Objectives:** Search, sort, and analyze text files.

**Exercises:**

1. Search for a keyword:

```bash
grep "error" logfile.txt
```

2. Count lines, words, characters:

```bash
wc logfile.txt
```

3. Sort and remove duplicates:

```bash
sort logfile.txt | uniq
```

4. Combine commands with pipes:

```bash
cat logfile.txt | grep "warning" | sort | uniq
```

**Deliverable:** Extract unique warnings or errors from a sample log file.

---

## **Lab 4: System Monitoring & Processes (30 min)**

**Objectives:** Learn to monitor system resources and manage processes.

**Exercises:**

1. Check disk space usage:

```bash
df -h
```

2. Check folder sizes:

```bash
du -sh *
```

3. View memory usage:

```bash
free -h
```

4. List running processes:

```bash
ps aux
top
```

5. Kill a process (safe example with dummy process):

```bash
kill <PID>
```

**Deliverable:** Identify high-resource processes and terminate a test process safely.

---

## **Lab 5: Redirection, Pipes & Command Chaining (45 min)**

**Objectives:** Learn advanced command-line techniques.

**Exercises:**

1. Redirect output to a file:

```bash
ls -l > file_list.txt
```

2. Append output to a file:

```bash
echo "New line" >> file_list.txt
```

3. Use pipes to combine commands:

```bash
cat file_list.txt | grep ".txt"
```

4. Command chaining:

```bash
mkdir test_dir && cd test_dir || echo "Failed to create directory"
```

**Deliverable:** Generate a file report that lists all `.txt` files in a directory.

---

## **Lab 6: Mini Project – Log Analyzer / File Organizer (60–90 min)**

**Objective:** Apply all learned commands in a practical project.

**Option 1: Log Analyzer**

* Collect system or application logs
* Filter error/warning messages
* Count occurrences and sort by frequency
* Save output to a summary file

**Option 2: File Organizer**

* Organize a folder of mixed files by type
* Move images to `images/`, documents to `docs/`
* Create a summary report of files in each folder

**Deliverable:** A fully functional script using at least 5 commands learned in labs.

---

## **Lab Wrap-Up (15 min)**

* Share mini-project outputs
* Discuss challenges and solutions
* Recap key commands and best practices

---

✅ **Trainer Tips:**

* Encourage learners to experiment beyond instructions
* Provide small datasets for testing commands
* Demonstrate commands live before exercises
* Ensure safety when using `rm` or `kill`

---

