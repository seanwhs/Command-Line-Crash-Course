# **Command-Line Crash Course Quiz**

**Duration:** 20–30 minutes
**Total Marks:** 20

---

## **Section A: Multiple Choice Questions (1 mark each)**

1. Which command shows your current working directory?
   a) `ls`
   b) `pwd`
   c) `cd`
   d) `dir`

2. How do you list all files in a directory, including hidden files?
   a) `ls -a`
   b) `ls -l`
   c) `ls -h`
   d) `ls -all`

3. Which command is used to create a new directory?
   a) `touch`
   b) `mkdir`
   c) `rm`
   d) `cd`

4. What does the command `grep "error" logfile.txt` do?
   a) Counts lines in `logfile.txt`
   b) Finds all lines containing the word “error” in `logfile.txt`
   c) Deletes the word “error” from the file
   d) Creates a new file called `error`

5. What does `>` do in the command `ls > file_list.txt`?
   a) Appends output to a file
   b) Redirects output to a file (overwriting existing content)
   c) Displays output on the screen
   d) Runs the command in the background

---

## **Section B: Short Answer Questions (2 marks each)**

6. What is the difference between `cp` and `mv`?

7. Explain the difference between absolute and relative paths.

8. How can you display the contents of a file page by page? Name two commands.

9. What is the difference between `&&` and `||` when chaining commands?

10. Name one command to check running processes and one command to stop a process.

---

## **Section C: Practical / Hands-On Questions (3 marks each)**

11. Create a folder named `project_lab` and inside it create three files: `file1.txt`, `file2.txt`, `file3.txt`. Show the commands you would use.

12. Using a text file named `data.txt`, find all lines containing the word “warning”, sort them alphabetically, remove duplicates, and save the output to `warnings.txt`.

13. List all files in the current directory with detailed information, then redirect the output to a file called `file_details.txt`.

14. Check the disk usage of the current folder and display it in a human-readable format.

15. Chain two commands: create a folder called `backup` and then navigate into it, but print a message “Failed to create folder” if creation fails.

---

## **Answer Key (Trainer Reference)**

**MCQs:**

1. b) `pwd`
2. a) `ls -a`
3. b) `mkdir`
4. b) Finds lines with “error”
5. b) Redirects output to a file (overwrite)

**Short Answer:**
6. `cp` copies files; `mv` moves or renames files.
7. Absolute path specifies full path from root; relative path is from current directory.
8. `less` and `more`
9. `&&` executes second command only if first succeeds; `||` executes second command only if first fails.
10. `ps` or `top` to view, `kill <PID>` to stop a process.

**Practical:**
11.

```bash
mkdir project_lab
cd project_lab
touch file1.txt file2.txt file3.txt
```

12.

```bash
grep "warning" data.txt | sort | uniq > warnings.txt
```

13.

```bash
ls -l > file_details.txt
```

14.

```bash
du -sh .
```

15.

```bash
mkdir backup && cd backup || echo "Failed to create folder"
```

---

✅ **Trainer Notes:**

* Encourage learners to **type commands themselves**, not copy-paste.
* Practical questions assess **real CLI skills**, not just theory.
* Use the quiz to identify **areas where participants need more practice**.

---

