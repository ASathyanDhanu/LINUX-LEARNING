# 🚀 Day 08 - Linux Directory Management, File Operations & Repository Copying

![Linux](https://img.shields.io/badge/OS-Ubuntu-orange?logo=ubuntu)
![Linux Commands](https://img.shields.io/badge/Linux-Commands-blue?logo=linux)
![GitHub](https://img.shields.io/badge/Platform-GitHub-black?logo=github)

## 📌 Project Overview

This practical exercise demonstrates Linux directory management and file operations using Ubuntu terminal. It includes creating the `/var/www/html` directory, navigating through folders, listing and deleting files, creating multiple directories and copying a GitHub repository into the web root directory.

## 🎯 Objectives

- ✅ Create and access `/var/www/html`.
- ✅ List files and directories.
- ✅ Create and delete files.
- ✅ Create directories A, B, C and D.
- ✅ Delete a single empty directory.
- ✅ Copy a GitHub repository into `/var/www/html`.
- ✅ Verify the copied repository.

## 🛠️ Tools & Environment

| Tool | Purpose |
|---|---|
| 🐧 Ubuntu Linux | Operating System |
| 🖥️ Oracle VirtualBox | Virtual Machine |
| 💻 Terminal | Execute Linux commands |
| 📁 File System | Directory and file management |
| 🐙 GitHub | Repository hosting |

## ⚙️ Practical Implementation

### 🔹 Step 1: Create `/var/www/html`

```bash
sudo mkdir -p /var/www/html
```

### 🔹 Step 2: Move to the Directory

```bash
cd /var/www/html
```

### 🔹 Step 3: List Files and Directories

```bash
ls
```

### 🔹 Step 4: Create Multiple Directories

```bash
sudo mkdir A
sudo mkdir B
sudo mkdir C
sudo mkdir D
ls -l
```

### 🔹 Step 5: Delete a Single Empty Directory

```bash
sudo rmdir A
ls
```

### 🔹 Step 6: Copy GitHub Repository

```bash
cd ~
ls
sudo cp -r REPOSITORY-NAME /var/www/html/
```

### 🔹 Step 7: Verify the Copied Repository

```bash
cd /var/www/html
ls 
cd hotel2/
ls
```

## 📚 Important Commands Learned

| Command | Description |
|---|---|
| `sudo mkdir` | Create directories |
| `cd` | Navigate directories |
| `ls` | List detailed file information |
| `sudo rm -rf*` | Delete files |
| `sudo rmdir` | Delete empty directories |
| `sudo rm -rr A` | Delete empty directory |
| `sudo cp -r hotel2/* /var/www/html` | Copy directories recursively |

## 📸 Screenshots

Add your practical screenshots in the SCREENSHOTS folder:

1. `/var/www/html` directory creation.
2. File and directory listing.
3. File creation and deletion.
4. Directories A, B, C and D creation.
5. Single directory deletion.
6. GitHub repository copying.
7. Final repository listing inside `/var/www/html`.

## 🎓 Learning Outcomes

- 📌 Practiced Linux directory navigation.
- 📌 Learned file creation and deletion.
- 📌 Understood directory creation and removal.
- 📌 Learned recursive directory copying.
- 📌 Explored the Linux web root directory.
- 📌 Verified a copied Git repository.

## 🏁 Conclusion

Successfully practiced Linux file and directory management in Ubuntu and copied a GitHub repository into `/var/www/html`.

---

**Day:** 08

**Operating System:** Ubuntu Linux

**Virtualization:** Oracle VM VirtualBox

#Linux #Ubuntu #NanoEditor #LinuxCommands #DirectoryManagement #LinuxLearning
