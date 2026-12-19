# 🚀 Day 09 - Linux Ownership, Permissions & Local Website Hosting using Nginx

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-orange?logo=ubuntu)
![Linux](https://img.shields.io/badge/Linux-Administration-blue?logo=linux)
![Nginx](https://img.shields.io/badge/Web_Server-Nginx-green?logo=nginx)
![GitHub](https://img.shields.io/badge/Repository-GitHub-black?logo=github)

## 📌 Project Overview

This practical exercise demonstrates Linux file ownership, permission management and local website hosting using Nginx.

The Day 08 GitHub repository named `hotel2` is copied into `/var/www/html`. Ownership and permissions are configured, and Nginx is configured to host the website locally.

## 🎯 Objectives

- ✅ Change file and directory ownership using `chown`.
- ✅ Modify permissions using `chmod`.
- ✅ Explore the `/var/www/html` directory.
- ✅ Configure Nginx web server.
- ✅ Host the hotel2 website locally.
- ✅ Test the website using localhost.

## 🛠️ Technologies & Tools Used

| Tool | Purpose |
|---|---|
| 🐧 Ubuntu Linux | Operating System |
| 🖥️ Oracle VirtualBox | Virtual Machine |
| 🔧 Git | Version Control |
| 🌐 Nginx | Web Server |
| 💻 Terminal | Linux Commands |
| 📁 HTML | Website Files |

## ⚙️ Practical Implementation

### 🔹 Step 1: Update Ubuntu

```bash
sudo apt update -y
sudo apt upgrade -y
```

### 🔹 Step 2: Check Nginx Status

```bash
sudo systemctl status nginx

```

### 🔹 Step 3: Change Ownership

```bash
sudo chown -R www-data:www-data /var/www/html
```

### 🔹 Step 4: Change Permissions

```bash
sudo chmod -R 755 /var/www/html
```

### 🔹 Step 5: Restart Nginx

```bash
sudo systemctl restart nginx
```

### 🔹 Step 9: Test Local Website

```bash
curl http://localhost
```

Open the following URL in Ubuntu Firefox:

`http://localhost`

## 📚 Important Linux Commands

| Command | Description |
|---|---|
| `chown` | Change ownership |
| `chmod` | Change permissions |
| `sudo systemctl status nginx` | Check service status |
| `sudo systemctl restart nginx` | Restart service |
| `curl localhost` | Test local website |

## 📸 Screenshots


1. Ownership change using chown.
2. Permission change using chmod.
3. Hotel2 website files.
4. Nginx configuration.
5. Nginx configuration test.
6. Nginx service status.
7. Hotel2 website running in localhost.

## 🎓 Learning Outcomes

- 📌 Learned Linux ownership management.
- 📌 Practiced file and directory permissions.
- 📌 Understood Nginx web server configuration.
- 📌 Learned how to configure a website document root.
- 📌 Hosted a GitHub repository website locally.
- 📌 Tested website availability using localhost.

## 🏁 Conclusion

Successfully changed Linux file ownership and permissions, configured Nginx and hosted the hotel2 website locally using Ubuntu Linux.

---

**Day:** 09

**Operating System:** Ubuntu Linux

**Virtualization:** Oracle VM VirtualBox

#Linux #Ubuntu #NanoEditor #LinuxCommands #DirectoryManagement #LinuxLearning
