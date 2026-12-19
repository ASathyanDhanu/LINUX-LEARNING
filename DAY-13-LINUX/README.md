# 🐧 DAY 13 – Ubuntu Linux File & Directory Management

## 📌 Project Overview
This project demonstrates basic file and directory management in Ubuntu Linux using terminal commands. It covers creating directories, creating and editing files, removing directories and files, checking file types, displaying file contents, and moving files between directories.

## 🎯 Objectives
- Create and manage directories using `mkdir`
- Create and edit files using `nano`
- Remove files and directories using `rm` and `rmdir`
- List directory contents using `ls`
- Display file contents using `cat`
- Create shell scripts using `.sh`
- Check file types using `file`
- Move files between directories using `mv`
- Practice administrative commands using `sudo`

## 🛠️ Commands Used

| Command | Description |
|---|---|
| `mkdir` | Create directories |
| `cd` | Change directory |
| `nano` | Create and edit files |
| `ls` | List files and directories |
| `rmdir` | Remove empty directories |
| `rm` | Remove files |
| `cat` | Display file contents |
| `sudo` | Execute commands with elevated privileges |
| `file` | Identify file types |
| `mv` | Move files and directories |

## 🚀 Project Implementation

### Step 1: Create Directories A, B, D
```bash
sudo mkdir A B D
ls
```

### Step 2: Create a File Inside A
```bash
cd A
sudo nano sample
```
Enter content, save the file, and exit Nano.

### Step 3: Remove Directories B and D
```bash
cd ..
sudo rmdir B D
ls
```

### Step 4: Create sample2 and Check
```bash
sudo nano sample2
ls
```

### Step 5: Remove sample2
```bash
sudo rm sample2
ls
```

### Step 6: Edit sample and Display Content
```bash
cd A
sudo nano sample
sudo cat sample

Content:
Hello world
Vanakkam
H r U
```

### Step 7: Create a Shell Script
```bash
sudo nano sample3.sh
```

Script content:
```bash
#!/bin/bash
echo "Welcome to Day 13 Linux Project"
date
pwd
```

### Step 8: Check File Type
```bash
sudo file sample
file sample3.sh
```

### Step 9: Move to Parent Directory
```bash
cd ..
```

### Step 10: Move Files from B to C
```bash
mkdir B C
sudo mv B/* C/
```


## 📚 Learning Outcomes
- Learned basic Ubuntu Linux file and directory management.
- Practiced creating, editing, and deleting files.
- Understood how to display file contents using `cat`.
- Learned how to identify file types using `file`.
- Practiced moving files between directories using `mv`.
- Gained basic experience with shell script creation.

## 👨‍💻 Environment
- Operating System: Ubuntu Linux
- Terminal: Ubuntu Terminal
- Text Editor: Nano
- Learning Type: Linux Command Line Practice

---

**Day:** 13

**Operating System:** Ubuntu Linux

**Virtualization:** Oracle VM VirtualBox

**#Linux #Ubuntu #LinuxCommands #DevOps #ShellScripting #GitHub #LinuxLearning**
