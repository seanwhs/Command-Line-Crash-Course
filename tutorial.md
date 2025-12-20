# **Command Line Crash Course – 2025**

**Objective:** Master the command line for development, automation, and system administration.

**Key Skills Covered:**

* File system navigation and manipulation
* Text processing, pipes, and redirection
* Environment variables and shell configuration
* Scripting and automation (Bash & Batch)
* Git & CLI workflows
* Debugging and productivity tips

---

## **Module 1: Understanding the CLI**

### **1.1 What is a Shell?**

* **Shell:** Interface between user and operating system kernel.
* Examples: Bash (Linux/macOS), CMD (Windows), PowerShell (Windows/macOS/Linux).
* Responsibilities:

  1. Parse user input
  2. Execute commands
  3. Return output or errors

**Why CLI Matters:**

* Faster workflows than GUI
* Scriptable for automation
* Remote system management via SSH

**Exercise 1.1:** Open your shell and run:

```bash
echo "Welcome to CLI!"
```

**Checkpoint:** Output should print `Welcome to CLI!`

---

### **1.2 Anatomy of a Command**

```bash
command -option argument
```

* `command` → program or shell built-in
* `-option` / `--flag` → modifies behavior
* `argument` → target of command (file, directory, URL)

**Example:**

```bash
ls -la /home/user
```

* Lists all files, including hidden ones, in long format

---

### **1.3 Command History & Autocomplete**

* **History navigation:** `↑` / `↓` arrow keys
* **Autocomplete:** `Tab` key
* **View history:**

```bash
history          # Linux/macOS
Get-History      # PowerShell
doskey /history  # CMD
```

**Exercise 1.2:** Use history to rerun a previous command and autocomplete folder names.

---

## **Module 2: Navigating the File System**

### **2.1 Current Directory**

```bash
pwd       # Print working directory (Linux/macOS)
cd        # Current folder (Windows)
```

* Shows your location in the file system hierarchy

---

### **2.2 Listing Files**

```bash
ls -l        # Linux/macOS
dir /q       # Windows
```

**Flags & Explanation:**

* `-l` → long format, shows permissions, size, modified date
* `-a` → show hidden files (`.` prefix in Linux)

**Exercise 2.1:** List files, sort by modification date:

```bash
ls -lt
```

---

### **2.3 Changing Directories**

```bash
cd folder_name   # Enter folder
cd ..            # Go up one level
cd ~             # Go to home directory
```

**Tips:**

* Use absolute path (`/Users/Sean/Documents`) or relative path (`../Documents`)
* Tab completion saves time

**Exercise 2.2:** Navigate to Desktop, then back to home using relative paths.

---

## **Module 3: File & Folder Operations**

### **3.1 Creating Files & Folders**

```bash
mkdir project
touch file.txt      # Linux/macOS
type nul > file.txt # Windows CMD
New-Item file.txt   # PowerShell
```

---

### **3.2 Copying, Moving, Renaming**

```bash
cp source.txt dest.txt       # Linux/macOS
copy source.txt dest.txt     # Windows
mv old.txt new.txt           # Move / rename
```

**Exercise 3.1:** Create folder `cli-practice`, add 3 files, copy one, rename one.

**Hint:** Use `ls` / `dir` to verify changes

---

### **3.3 Deleting Files & Folders**

```bash
rm file.txt           # Linux/macOS
rmdir /s folder       # Windows
Remove-Item file.txt  # PowerShell
```

**Pitfall:** Deletion is permanent (use `-i` in Linux for interactive delete).

**Exercise 3.2:** Delete one file, verify using `ls` / `dir`.

---

## **Module 4: Viewing & Editing File Content**

### **4.1 Displaying Files**

```bash
cat file.txt     # Linux/macOS
type file.txt    # Windows
more file.txt    # Paginated output
less file.txt    # Scrollable view
```

---

### **4.2 Searching & Filtering Text**

```bash
grep "keyword" file.txt          # Linux/macOS
findstr "keyword" file.txt       # Windows
```

* Search is case-sensitive by default (`-i` for ignore-case)

**Exercise 4.1:** Search for “TODO” in a source code folder.

---

### **4.3 Counting Lines & Words**

```bash
wc -l file.txt         # Count lines
wc -w file.txt         # Count words
```

* Windows alternative: `find /c /v "" file.txt`

---

## **Module 5: Redirection & Piping**

### **5.1 Redirect Output**

```bash
ls > files.txt       # Save output
ls >> files.txt      # Append
```

---

### **5.2 Redirect Input**

```bash
sort < unsorted.txt
```

---

### **5.3 Piping**

```bash
cat file.txt | grep "keyword"
```

**Exercise 5.1:** Filter files containing `.js` and save to `js-files.txt`.

---

## **Module 6: Environment Variables**

### **6.1 Viewing & Setting Variables**

```bash
echo $HOME          # Linux/macOS
echo %USERPROFILE%  # Windows
export PROJECT="CLI-Workshop"   # Linux/macOS
set PROJECT=CLI-Workshop        # Windows
```

---

### **6.2 Using Variables in Commands**

```bash
mkdir $PROJECT
cd $PROJECT
touch README.md
```

**Exercise 6.1:** Create a folder named after your variable and add a file.

---

## **Module 7: File Permissions (Linux/macOS)**

### **7.1 Viewing Permissions**

```bash
ls -l
```

* Shows `rwx` for owner, group, others

---

### **7.2 Changing Permissions**

```bash
chmod 755 script.sh   # Owner full, others read+execute
chmod +x script.sh    # Make executable
```

**Exercise 7.1:** Make a script executable and run it.

---

## **Module 8: Scripting Basics**

### **8.1 Bash Script (Linux/macOS)**

```bash
#!/bin/bash
echo "Hello CLI!"
```

```bash
chmod +x script.sh
./script.sh
```

---

### **8.2 Batch Script (Windows)**

```bat
@echo off
echo Hello CLI!
pause
```

---

### **8.3 PowerShell Script**

```powershell
Write-Output "Hello CLI!"
```

**Exercise 8.1:** Write a script to create a folder and a file inside it.

---

## **Module 9: Advanced Text Processing**

### **9.1 Grep & Regular Expressions**

```bash
grep -E "TODO|FIXME" *.js
```

### **9.2 Sorting & Unique Values**

```bash
sort file.txt
uniq file.txt
```

### **9.3 Counting Occurrences**

```bash
grep -c "function" *.js
```

**Exercise 9.1:** Count how many times "console.log" appears in a folder of JS files.

---

## **Module 10: Mini Projects**

### **10.1 CLI Portfolio Scaffold**

* Automate folder creation: `index`, `css`, `js`, `assets`
* Create `index.html`, `styles.css`, `script.js`
* Print “Project ready!”

---

### **10.2 Log Analyzer**

* Script parses a `.log` file
* Counts number of errors, warnings
* Outputs summary report

---

### ✅ **Tips & Best Practices**

1. Always double-check `rm` and `rmdir` commands.
2. Use tab completion to avoid typos.
3. Combine commands with `|`, `>`, and `<` for pipelines.
4. Write reusable scripts for repetitive tasks.
5. Learn keyboard shortcuts (`Ctrl+C`, `Ctrl+L`, `Ctrl+R`).

