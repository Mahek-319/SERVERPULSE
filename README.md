
   # SERVERPULSE
### Enterprise Linux Server Administration, Monitoring & Incident Management Lab

**Monitor. Manage. Troubleshoot.**

SERVERPULSE is a hands-on Linux server administration project designed to practice essential Linux system administration, service management, server monitoring, security, and troubleshooting activities.

## Project Overview

This project demonstrates practical Linux administration tasks in an Ubuntu WSL2 lab environment, including user management, SSH configuration, Nginx web server setup, permissions, and system service checks.

## Dashboard Preview

The project includes a web-based dashboard with a purple and neon-pink interface.

## Features

- Linux user and group management
- Sudo privileges and access control
- Shared directory and file permissions
- SSH server installation and configuration checks
- Nginx web server installation and hosting
- Linux service management using systemctl
- Server resource monitoring concepts
- Log inspection and troubleshooting practice
- Backup and recovery preparation

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Ubuntu Linux | Operating system |
| WSL2 | Linux lab environment |
| Nginx | Web server |
| OpenSSH | Remote administration |
| Bash | Linux command-line operations |
| systemctl | Service management |
| journalctl | Log analysis |
| Git & GitHub | Version control |

## Project Structure

```text
enterprise-linux-operations-lab/
├── backups/
├── docs/
├── logs/
├── screenshots/
├── scripts/
├── index.html
└── README.md
```


## Project Architecture

The following architecture represents the SERVERPULSE Linux administration lab.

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


## Dashboard Preview

### Overview
![SERVERPULSE Dashboard](screenshots/dashboard-overview.webp)

### Server Services
![Server Services](screenshots/server-services.webp)

### Administration Tools
![Administration Tools](screenshots/administration-tools.webp)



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

