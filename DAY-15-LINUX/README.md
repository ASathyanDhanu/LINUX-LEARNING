# 🐧 DAY 15 – Ubuntu Linux Process & Network Monitoring Commands

## 📌 Project Overview
This project demonstrates basic process monitoring and network port checking commands in Ubuntu Linux. It covers checking running processes, searching for specific processes like Nginx, and viewing listening network ports.

## 🎯 Objectives
- View all running processes.
- Search for a specific process using `grep`.
- Check listening network ports.
- Identify which processes are using network ports.
- Understand basic Linux process and network monitoring.

## 🛠️ Commands Used

| Command | Description |
|---|---|
| `sudo ps aux` | Displays all running processes. |
| `sudo ps aux \| grep nginx` | Searches for Nginx-related processes. |
| `sudo ss -tlnp` | Displays listening TCP ports and associated process information. |

## 🚀 Project Implementation

### Step 1: Check Running Processes
```bash
sudo ps aux
```
Displays information about all running processes, including:
- USER – Process owner.
- PID – Process ID.
- %CPU – CPU usage.
- %MEM – Memory usage.
- COMMAND – Process command.

### Step 2: Search for Nginx Process
```bash
sudo ps aux | grep nginx
```
Searches the running process list for Nginx-related processes.

**Note:** If Nginx is not installed or running, the command may not show an active Nginx process.

### Step 3: Check Listening Network Ports
```bash
sudo ss -tlnp
```
Displays listening TCP ports and their associated process information.

**Command Options:**
- `-t` – Display TCP connections.
- `-l` – Display listening sockets.
- `-n` – Show numerical addresses and port numbers.
- `-p` – Show process information.

## 📚 Learning Outcomes
- Learned how to monitor running Linux processes.
- Practiced searching for specific processes using `grep`.
- Understood process IDs (PID).
- Learned how to check listening TCP ports.
- Understood the relationship between running services and network ports.

## 👨‍💻 Environment
- Operating System: Ubuntu Linux
- Terminal: Ubuntu Terminal
- Learning Type: Linux Process & Network Monitoring

**Day:** **15**

**Operating System:** **Ubuntu Linux**

**Virtualization:** **Oracle VM VirtualBox**

---
**#Linux #Ubuntu #LinuxCommands #ProcessManagement #Nginx #Networking #DevOps #GitHub #LinuxLearning**
