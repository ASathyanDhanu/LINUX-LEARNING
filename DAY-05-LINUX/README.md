# Day 05 - Install Nginx Web Server on Ubuntu Linux

## 📌 Learning Objective
Learn how to install the Nginx web server on Ubuntu Linux and manage its service using systemctl commands.

## 🛠️ Environment
- Oracle VM VirtualBox
- Ubuntu Linux
- Nginx Web Server
- Linux Terminal
- APT Package Manager

## 🚀 Practical Implementation

### Step 1: Update Package List
```bash
sudo apt update
```

### Step 2: Install Nginx
```bash
sudo apt install nginx -y
```

### Step 3: Check Nginx Version
```bash
nginx -v
```

### Step 4: Check Nginx Service Status
```bash
sudo systemctl status nginx
```

### Step 5: Start Nginx Service
```bash
sudo systemctl start nginx
```

### Step 6: Enable Nginx at Startup
```bash
sudo systemctl enable nginx
```

### Step 7: Verify Nginx Status
```bash
sudo systemctl status nginx
```


## 📚 What I Learned
- Installing Nginx on Ubuntu Linux
- Checking Nginx version
- Managing Linux services using systemctl
- Starting and stopping services
- Enabling services at system startup
- Checking service status

## 🎯 Learning Outcome
Successfully installed Nginx Web Server on Ubuntu Linux, checked its service status, enabled automatic startup, and tested the default Nginx welcome page using localhost.

**Day:** 05

**Operating System:** Ubuntu Linux

**Virtualization:** Oracle VM VirtualBox

**Web Server:** Nginx

#Linux #Ubuntu #Nginx #WebServer #LinuxAdministration #LinuxLearning #GitHub
