# **Command-Line Crash Course – Trainer Guide**

**Course:** Master the Command Line: From Basics to Productivity
**Duration:** 1 Day (6–8 hours)
**Audience:** Beginners, students, developers, IT professionals
**Format:** Lecture + Hands-on Labs + Mini Project

---

## **Table of Contents**

1. Course Objectives
2. Pre-requisites for Trainer & Participants
3. Session Plan
4. Lab Exercises – Trainer Notes & Answers
5. Mini Project – Guidance
6. Tips for Teaching
7. Resources

---

## **1. Course Objectives**

By the end of the course, participants will be able to:

* Navigate directories using CLI
* Create, copy, move, and delete files
* Use text processing commands (`grep`, `sort`, `uniq`)
* Monitor system resources (`top`, `df`, `du`)
* Combine commands using pipes, redirection, and chaining
* Build a mini CLI utility

---

## **2. Pre-requisites**

**Trainer Setup:**

* Familiarity with command line (bash/zsh/PowerShell)
* Sample data files for exercises
* Terminal screenshots for slides
* Pre-prepared mini project template

**Participant Requirements:**

* Laptop with terminal access
* Python optional (if extending for scripts)
* Basic computer skills

---

## **3. Session Plan**

| **Time**  | **Topic**                     | **Trainer Actions / Notes**                                                           |            |   |                             |
| --------- | ----------------------------- | ------------------------------------------------------------------------------------- | ---------- | - | --------------------------- |
| 30 min    | Introduction & Overview       | Explain CLI importance, GUI vs CLI. Live demo opening terminal.                       |            |   |                             |
| 45 min    | Navigating the Filesystem     | Demonstrate `pwd`, `ls`, `cd`. Encourage participants to explore directories.         |            |   |                             |
| 60 min    | File & Directory Management   | Show `touch`, `mkdir`, `cp`, `mv`, `rm`. Run exercises live.                          |            |   |                             |
| 60 min    | Text Processing               | Introduce `grep`, `wc`, `sort`, `uniq`. Demo text search and summarization.           |            |   |                             |
| 45 min    | System Monitoring             | Show `df`, `du`, `free`, `ps`, `top`. Discuss safe use of `kill`.                     |            |   |                             |
| 60 min    | Redirection, Pipes & Chaining | Demonstrate `>`, `>>`, `<`, `                                                         | `, `&&`, ` |   | `. Practice mini pipelines. |
| 60–90 min | Mini Project                  | Guide participants in building a log analyzer or file organizer. Circulate to assist. |            |   |                             |
| 30 min    | Wrap-Up & Q&A                 | Review commands, answer questions, suggest resources for practice.                    |            |   |                             |

---

## **4. Lab Exercises – Trainer Notes & Answers**

### **Lab 1: Navigation**

* Commands: `pwd`, `ls -l`, `cd ..`
* **Tips:** Show absolute vs relative paths, tab completion
* **Expected Outcome:** Learners can move around directories confidently

### **Lab 2: File & Directory Management**

* Commands: `touch`, `mkdir`, `cp`, `mv`, `rm`, `rmdir`, `cat`, `less`
* **Answers / Expected Outcome:**

  * Project folder created with 3+ files
  * Files copied, moved, deleted as instructed
  * Contents displayed correctly using `cat` or `less`

### **Lab 3: Text Processing**

* Commands: `grep`, `wc`, `sort`, `uniq`
* **Tips:** Encourage combining commands with pipes
* **Expected Outcome:**

  * Errors/warnings extracted from sample logs
  * Duplicate lines removed, sorted output generated

### **Lab 4: System Monitoring**

* Commands: `df -h`, `du -sh *`, `free -h`, `ps aux`, `top`, `kill <PID>`
* **Expected Outcome:**

  * Learners can check disk, memory, process info
  * Can safely terminate a test process

### **Lab 5: Redirection & Pipes**

* Commands: `>`, `>>`, `<`, `|`, `&&`, `||`
* **Expected Outcome:**

  * File lists created using redirection
  * Pipelines filter and process data
  * Command chaining works as intended

---

## **5. Mini Project – Guidance**

**Options:**

1. **Log Analyzer:**

   * Filter logs for warnings/errors
   * Count and sort occurrences
   * Save to summary file

2. **File Organizer:**

   * Organize folder by file type
   * Move files to respective folders
   * Generate a summary report

**Trainer Role:**

* Walk around to assist participants
* Encourage creativity in pipelines or command sequences
* Ensure safety when using `rm` and `kill`

---

## **6. Tips for Teaching**

* **Demonstrate live first**, then let participants try
* **Break exercises into small steps** for beginners
* **Use screenshots** for complex outputs
* Encourage **peer learning and collaboration**
* Remind participants to **practice outside the workshop**

---

## **7. Resources**

* [Linux Command Line Basics](https://linuxcommand.org/)
* [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
* Command-line cheat sheets (print for participants)
* Online communities: Stack Overflow, Reddit, Discord coding channels

---

✅ **Trainer Notes Summary:**

* Keep sessions **interactive** with frequent demos
* Use **real-world examples** to show the power of CLI
* Encourage participants to **experiment beyond exercises**

---

