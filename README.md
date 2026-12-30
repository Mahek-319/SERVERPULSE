
  <div align="center">

<img src="screenshots/SERVERPULSE-logo-only.gif" width="6000" alt="SERVERPULSE Animated Logo">

# SERVERPULSE

### Enterprise Linux Server Administration, Monitoring & Incident Management Lab

**Monitor • Manage • Troubleshoot**

![Linux](https://img.shields.io/badge/Linux-Ubuntu-8B5CF6?style=for-the-badge&logo=linux&logoColor=white)
![Nginx](https://img.shields.io/badge/Web_Server-Nginx-EC4899?style=for-the-badge&logo=nginx&logoColor=white)
![SSH](https://img.shields.io/badge/SSH-Administration-A78BFA?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-WSL2-7C3AED?style=for-the-badge)

</div>

---

## 💜 About the Project

SERVERPULSE is a hands-on Linux server administration project designed to practice essential Linux system administration, service management, server monitoring, security, and troubleshooting activities.

This project demonstrates practical Linux administration tasks in an Ubuntu WSL2 lab environment, including user management, SSH configuration, Nginx web server setup, permissions, and system service checks.

## ✨ Key Features

| Feature | Description |
|---|---|
| User Management | Linux users and group administration |
| Access Control | Sudo privileges and permissions |
| SSH Administration | SSH server configuration checks |
| Web Server | Nginx installation and hosting |
| Service Management | systemctl service operations |
| Monitoring | Server resource monitoring concepts |
| Troubleshooting | Log inspection and issue investigation |
| Backup & Recovery | Backup preparation and recovery practice |

## 🖥️ Dashboard Gallery

<div align="center">

### Dashboard Overview

<img src="screenshots/dashboard-overview.webp" width="90%" alt="SERVERPULSE Dashboard Overview">

### Server Services

<img src="screenshots/server-services.webp" width="90%" alt="SERVERPULSE Server Services">

### Administration Tools

<img src="screenshots/administration-tools.webp" width="90%" alt="SERVERPULSE Administration Tools">

</div>

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Ubuntu Linux | Operating system |
| WSL2 | Linux lab environment |
| Nginx | Web server |
| OpenSSH | Remote administration |
| Bash | Command-line operations |
| systemctl | Service management |
| journalctl | Log analysis |
| Git & GitHub | Version control |

## 🏗️ Project Architecture

```mermaid
flowchart TD
    A["User / Web Browser"] --> B["SERVERPULSE Dashboard"]
    B --> C["Nginx Web Server"]
    C --> D["Ubuntu Linux - WSL2"]

    D --> E["User & Group Management"]
    D --> F["SSH Administration"]
    D --> G["System Services"]
    D --> H["Logs & Troubleshooting"]
    D --> I["Backup & Recovery"]

    E --> J["Linux Administration"]
    F --> J
    G --> J
    H --> J
    I --> J
```


## Environment

- OS: Ubuntu 26.04 LTS
- Environment: WSL2
- Web Server: Nginx 1.28.3
- Architecture: x86-64

## Learning Objectives

- Understand Linux server administration.
- Practice users, groups and permissions.
- Configure and verify SSH access.
- Host a website using Nginx.
- Understand Linux services and logs.
- Develop practical troubleshooting skills.

## Important Note

This is a learning and portfolio project running in a local Ubuntu WSL2 environment. Dashboard resource indicators are currently visual placeholders and are not connected to live system metrics.

## Author

**Mahek Gupta**

---

*SERVERPULSE – Enterprise Linux Server Administration, Monitoring & Incident Management Lab.*
