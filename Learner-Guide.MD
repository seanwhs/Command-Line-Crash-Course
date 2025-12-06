# **Command-Line Crash Course – Learner Guide**

**Course:** Master the Command Line: From Basics to Productivity
**Duration:** 1 Day
**Format:** Hands-on workshop with labs and mini-project
**Audience:** Beginners, developers, students, IT professionals

---

## **Table of Contents**

1. Introduction
2. Learning Objectives
3. Terminal Basics
4. Navigating the Filesystem
5. File & Directory Management
6. Text Processing
7. System Monitoring & Processes
8. Redirection, Pipes & Command Chaining
9. Lab Exercises
10. Mini Project
11. Tips & Best Practices
12. Resources

---

## **1. Introduction**

The command line is a powerful tool that allows you to **interact directly with your computer**. Mastering it can **increase productivity**, **enable automation**, and give you **more control over your system and development workflow**.

---

## **2. Learning Objectives**

By the end of this course, you should be able to:

* Navigate directories using the terminal
* Create, copy, move, and delete files
* Search, sort, and analyze text files
* Monitor system resources and manage processes
* Combine commands using pipes, redirection, and chaining
* Build mini command-line projects

---

## **3. Terminal Basics**

* **Command Syntax:** `command [options] [arguments]`
* **Common Terminals:**

  * macOS: Terminal
  * Linux: Terminal / Konsole / GNOME Terminal
  * Windows: Git Bash / PowerShell / Windows Terminal
* **Basic Commands:**

  ```bash
  pwd      # Print current directory
  ls       # List files
  cd       # Change directory
  ```

---

## **4. Navigating the Filesystem**

* **View current directory:** `pwd`
* **List files:** `ls -l`
* **Change directories:**

  ```bash
  cd /path/to/directory  # Absolute path
  cd folder_name         # Relative path
  cd ..                  # Go up one level
  ```
* **Tips:**

  * Use `Tab` for autocompletion
  * View command history: `history`

---

## **5. File & Directory Management**

* **Create files/folders:**

  ```bash
  touch file1.txt
  mkdir my_folder
  ```
* **Copy / Move / Delete:**

  ```bash
  cp file1.txt file2.txt
  mv file1.txt folder/
  rm file1.txt
  rmdir folder/
  ```
* **View file contents:** `cat file.txt`, `less file.txt`, `more file.txt`

---

## **6. Text Processing**

* **Search text:** `grep "keyword" file.txt`
* **Count lines, words, characters:** `wc file.txt`
* **Sort and remove duplicates:**

  ```bash
  sort file.txt | uniq
  ```
* **Combine commands:**

  ```bash
  cat file.txt | grep "error" | sort | uniq
  ```

---

## **7. System Monitoring & Processes**

* **Disk space:** `df -h`
* **Folder sizes:** `du -sh *`
* **Memory usage:** `free -h`
* **Processes:** `ps aux`, `top`
* **Terminate process:** `kill <PID>`

---

## **8. Redirection, Pipes & Command Chaining**

* **Redirect output to a file:**

  ```bash
  ls -l > file_list.txt
  ```
* **Append output:**

  ```bash
  echo "New line" >> file_list.txt
  ```
* **Pipes:**

  ```bash
  cat file_list.txt | grep ".txt"
  ```
* **Command chaining:**

  ```bash
  mkdir test_dir && cd test_dir || echo "Failed"
  ```

---

## **9. Lab Exercises**

### Lab 1 – Navigation

* Display current directory: `pwd`
* List files with details: `ls -l`
* Change directories and explore folders

### Lab 2 – File Management

* Create a folder `my_project` and files inside it
* Copy, move, and delete files
* View file contents

### Lab 3 – Text Processing

* Search log files for keywords
* Count lines and words
* Sort and filter duplicates

### Lab 4 – System Monitoring

* Check disk, memory, and processes
* Kill a test process safely

### Lab 5 – Redirection & Pipes

* Generate a file list report
* Filter text using pipes

---

## **10. Mini Project – Log Analyzer / File Organizer**

**Objectives:** Apply commands learned in the workshop.

**Option 1: Log Analyzer**

* Filter logs for errors/warnings
* Count occurrences and sort
* Save output to a summary file

**Option 2: File Organizer**

* Organize a folder by file type
* Move files to respective subfolders
* Generate a summary report

---

## **11. Tips & Best Practices**

* Use aliases for frequently used commands
* Be cautious with `rm` and `kill`
* Keep your shell customized (`.bashrc`, `.zshrc`)
* Practice regularly to build speed and confidence

---

## **12. Resources**

* [Linux Command Line Basics](https://linuxcommand.org/)
* [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
* [Command-Line Cheat Sheet](https://www.git-tower.com/blog/command-line-cheat-sheet/)
* Community forums: Stack Overflow, Reddit, Discord coding channels

---

✅ **Summary:**
This guide provides all the core commands, exercises, and mini-projects you need to **master the command line in one day**. Hands-on practice is key—explore, experiment, and build confidence!

---

