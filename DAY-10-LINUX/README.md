# 🚀 Day 10 - Ubuntu Linux Firewall Management using UFW

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-orange?logo=ubuntu)
![Linux](https://img.shields.io/badge/Linux-Firewall-blue?logo=linux)
![UFW](https://img.shields.io/badge/Firewall-UFW-red)
![Learning](https://img.shields.io/badge/Linux-Learning-success)

## 📌 Project Overview

This practical exercise demonstrates firewall management in Ubuntu Linux using UFW (Uncomplicated Firewall).

The project covers firewall installation, status verification, enabling and disabling the firewall, allowing and denying network ports, and managing firewall rules.

## 🎯 Objectives

- ✅ Install UFW in Ubuntu Linux.
- ✅ Check firewall status.
- ✅ Enable and disable the firewall.

## 🛠️ Technologies & Tools Used

| Tool | Purpose |
|---|---|
| 🐧 Ubuntu Linux | Operating System |
| 🔥 UFW | Firewall Management |
| 💻 Terminal | Execute Linux Commands |
| 🖥️ Oracle VirtualBox | Virtual Machine |

## ⚙️ Practical Implementation

### 🔹 Step 1: Update Ubuntu

```bash
sudo apt update -y
sudo apt upgrade -y
```

### 🔹 Step 2: Install UFW

```bash
sudo apt install ufw -y
```

### 🔹 Step 3: Check UFW Version

```bash
sudo ufw version
```

### 🔹 Step 4: Check Firewall Status

```bash
sudo ufw status
sudo ufw status verbose
```


### 🔹 Step 5: Enable Firewall

```bash
sudo ufw enable
```

### 🔹 Step 6: Disable Firewall

```bash
sudo ufw disable
```

### 🔹 Step 7: Enable Firewall Again

```bash
sudo ufw enable
sudo ufw status
```

## 📚 Important UFW Commands

| Command | Description |
|---|---|
| `ufw status` | Check firewall status |
| `ufw enable` | Enable firewall |
| `ufw disable` | Disable firewall |

## 🌐 Common Network Ports

| Port | Service |
|---|---|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 8080 | Alternative HTTP |

## 📸 Screenshots

Add your practical screenshots in the SCREENSHOTS folder:

1. UFW installation.
2. UFW version verification.
3. Firewall inactive status.
4. Firewall enabled status.
5. Final firewall status.

## 🎓 Learning Outcomes

- 📌 Understood Ubuntu firewall management.
- 📌 Learned UFW installation and configuration.
- 📌 Practiced enabling and disabling the firewall.
- 📌 Understood basic network security.

## 🏁 Conclusion

Successfully practiced Ubuntu Linux firewall management using UFW by configuring firewall rules, allowing and denying ports, and managing network access.

---

**Day:** 10

**Operating System:** Ubuntu Linux

**Virtualization:** Oracle VM VirtualBox

#Linux #Ubuntu #NanoEditor #LinuxCommands #DirectoryManagement #LinuxLearning
