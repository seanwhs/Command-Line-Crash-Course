# **Command Line Crash Course – 2025 Workbook**

**Goal:** Learn the CLI from scratch and build practical skills for development, automation, and workflow efficiency.

---

## **Module 1: Getting Started**

### **Objective:** Understand what a shell is and basic command syntax.

**Step 1:** Open your shell

* Windows: PowerShell or CMD
* Linux/macOS: Terminal or Bash

**Step 2:** Print a message

```bash
echo "Hello CLI!"
```

**Exercise 1.1:**

* Run the command above.
* Try changing the text.

**Checkpoint:**
Output displays your custom message.

**Hint:**
`echo` prints text to the terminal.

---

## **Module 2: Navigating the File System**

### **2.1 Current Directory**

```bash
pwd           # Linux/macOS
cd            # Windows PowerShell/CMD
```

**Exercise 2.1:**

* Check your current folder.
* Navigate to the desktop folder using `cd`.

**Checkpoint:**
`pwd` or `cd` shows the correct path.

**Hint:**
`cd ..` goes up one directory level.

---

### **2.2 Listing Files**

```bash
ls -la       # Linux/macOS
dir /q       # Windows
```

**Exercise 2.2:**

* List all files, including hidden ones.
* Identify file sizes and modification dates.

**Checkpoint:**
You can see all files in long format.

**Hint:**
Use `ls -lh` for human-readable sizes (Linux/macOS).

---

## **Module 3: File and Folder Operations**

### **3.1 Create Files and Folders**

```bash
mkdir project
touch file.txt      # Linux/macOS
New-Item file.txt   # PowerShell
```

**Exercise 3.1:**

* Create a folder called `cli-practice`.
* Add three files inside it: `file1.txt`, `file2.txt`, `file3.txt`.

**Checkpoint:**
Verify with `ls` / `dir`.

---

### **3.2 Copy, Move, Rename**

```bash
cp file1.txt file1_copy.txt   # Linux/macOS
copy file1.txt file1_copy.txt # Windows
mv file2.txt file2_renamed.txt
```

**Exercise 3.2:**

* Copy `file1.txt` to `file1_copy.txt`.
* Rename `file2.txt` to `file2_renamed.txt`.

**Checkpoint:**
Files exist with correct names.

---

### **3.3 Delete Files and Folders**

```bash
rm file3.txt          # Linux/macOS
Remove-Item file3.txt # PowerShell
```

**Exercise 3.3:**

* Delete `file3.txt`.
* Try deleting the folder `cli-practice`.

**Hint:**
Use caution—deletion is permanent.

---

## **Module 4: Viewing and Editing Files**

### **4.1 Display File Content**

```bash
cat file1.txt      # Linux/macOS
type file1.txt     # Windows
more file1.txt     # Paginated output
less file1.txt     # Scrollable view
```

**Exercise 4.1:**

* Create a text file with some lines of text.
* Display the content using `cat`, `more`, and `less`.

**Checkpoint:**
Text displays correctly, scrollable with `less`.

---

### **4.2 Searching Text**

```bash
grep "keyword" file1.txt        # Linux/macOS
findstr "keyword" file1.txt     # Windows
```

**Exercise 4.2:**

* Add multiple lines containing the word “TODO”.
* Search for “TODO”.

**Checkpoint:**
Only lines with “TODO” appear.

**Hint:**
Use `-i` to ignore case.

---

### **4.3 Counting Lines, Words, Characters**

```bash
wc -l file1.txt   # Lines
wc -w file1.txt   # Words
wc -c file1.txt   # Characters
```

**Exercise 4.3:**

* Count the number of lines, words, and characters in your file.

**Checkpoint:**
Counts match expectations.

---

## **Module 5: Redirection and Pipes**

### **5.1 Redirect Output**

```bash
ls > files.txt       # Save output
ls >> files.txt      # Append
```

**Exercise 5.1:**

* List files and redirect output to `files.txt`.

**Checkpoint:**
`files.txt` contains the list of files.

---

### **5.2 Piping**

```bash
cat files.txt | grep ".txt"
```

**Exercise 5.2:**

* Filter files ending with `.txt`.
* Save output to `txt-files.txt`.

**Checkpoint:**
Only `.txt` files appear in `txt-files.txt`.

---

## **Module 6: Environment Variables**

### **6.1 View and Set Variables**

```bash
echo $HOME              # Linux/macOS
echo %USERPROFILE%      # Windows
export PROJECT="CLI"    # Linux/macOS
set PROJECT=CLI         # Windows
```

**Exercise 6.1:**

* Create a variable named `PROJECT`.
* Use it to create a folder and a file inside.

**Checkpoint:**
Folder and file are created successfully.

---

## **Module 7: Scripting Basics**

### **7.1 Bash Script (Linux/macOS)**

```bash
#!/bin/bash
echo "Hello from script"
```

```bash
chmod +x script.sh
./script.sh
```

---

### **7.2 PowerShell Script**

```powershell
Write-Output "Hello from PowerShell"
```

---

### **7.3 Batch Script (Windows)**

```bat
@echo off
echo Hello from CMD
pause
```

**Exercise 7.1:**

* Write a script that creates a folder and a file inside automatically.
* Run it.

---

## **Module 8: Advanced Text Processing**

### **8.1 Grep with Regular Expressions**

```bash
grep -E "TODO|FIXME" *.txt
```

### **8.2 Sort & Unique**

```bash
sort files.txt
uniq files.txt
```

### **8.3 Count Occurrences**

```bash
grep -c "function" *.js
```

**Exercise 8.1:**

* Count how many times “TODO” appears in all text files.

---

## **Module 9: Mini Projects**

### **9.1 CLI Portfolio Scaffold**

* Automate creation of folders: `index`, `css`, `js`, `assets`
* Create files: `index.html`, `styles.css`, `script.js`
* Output: “Project ready!”

**Exercise 9.1:**

* Build a shell script that does this automatically.

---

### **9.2 Log Analyzer Script**

* Parse `.log` file
* Count errors, warnings, and summary
* Output formatted report

**Exercise 9.2:**

* Write a script for your own logs.
* Add color-coded output (optional, advanced).

---

### ✅ **Tips & Best Practices**

1. Double-check commands like `rm` and `rmdir`.
2. Use tab completion to save time.
3. Combine commands with `|`, `>`, `<`.
4. Write reusable scripts for automation.
5. Learn keyboard shortcuts (`Ctrl+C`, `Ctrl+L`, `Ctrl+R`).


