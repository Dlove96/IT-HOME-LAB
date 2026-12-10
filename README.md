# IT Infrastructure Home Lab

## Project Overview

This repository documents the design, deployment, configuration, and ongoing development of a hands-on IT infrastructure home lab.

The project focuses on developing practical experience in Linux system administration, virtualization, networking, remote server management, cybersecurity, and technical troubleshooting.

The lab incorporates both ARM64 and x86_64 environments to explore different system architectures and infrastructure configurations.

## Project Objectives

- Deploy and administer virtualized server environments.
- Develop Linux system administration skills.
- Configure and troubleshoot network connectivity.
- Implement remote server access using SSH.
- Practice version control and technical documentation using Git and GitHub.
- Expand into Windows Server, Active Directory, cybersecurity, and IT automation.

**Project Status:** In Progress

## Technologies & Tools

| Category | Technologies |
| --- | --- |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Host Environments | Windows, macOS |
| Virtualization | Oracle VirtualBox |
| CPU Architectures | ARM64 (aarch64), x86_64 |
| Networking | TCP/IP, NAT, Port Forwarding |
| Remote Administration | OpenSSH, Windows PowerShell |
| Version Control | Git, GitHub |
| Documentation | Markdown |
| System Administration | Linux CLI, Resource Monitoring, Storage Inspection |

## Lab Architecture

The home lab consists of two virtualized Ubuntu Server environments deployed across ARM64 and x86_64 host architectures.

```text
MacBook M3 (ARM64)
    |
    +-- Oracle VirtualBox
            |
            +-- Ubuntu Server A (ARM64)

Windows PC (x86_64)
    |
    +-- Oracle VirtualBox
            |
            +-- Ubuntu Server B (x86_64)
                    |
                    +-- SSH Remote Administration
                    +-- Git / GitHub
```

The Windows-based environment supports remote server administration through SSH using NAT port forwarding. Git and GitHub are used to maintain version-controlled technical documentation.

## Ubuntu Server Home Lab

### Server A — MacBook M3 (ARM64)

- Host Operating System: macOS
- Virtualization Platform: Oracle VirtualBox
- Guest Operating System: Ubuntu Server 24.04.5 LTS
- CPU Architecture: ARM64 (aarch64)
- Allocated Virtual CPUs: 2
- Allocated Memory: 2 GB
- Virtual Disk: 25 GB
- Networking: NAT

### Server B — Windows PC (x86_64)

- Host Operating System: Windows
- Virtualization Platform: Oracle VirtualBox
- Guest Operating System: Ubuntu Server 24.04.5 LTS
- CPU Architecture: x86_64
- Hostname: ubuntu-server-pc
- Virtual CPUs: 2
- Usable Memory: 3.8 GiB
- Virtual Disk: 40 GB
- Root Logical Volume: 19 GiB
- Networking: NAT
- Remote Access: OpenSSH
- Host Port: 2222
- Guest Port: 22
- Remote Administration: Windows PowerShell

## Linux Commands Practiced

| Command | Purpose |
| --- | --- |
| `pwd` | Display current directory |
| `ls -a` | List files, including hidden files |
| `whoami` | Identify current user |
| `hostname` | Display server hostname |
| `uptime` | Check server uptime |
| `free -h` | Monitor memory usage |
| `uname -m` | Identify CPU architecture |
| `lscpu` | Display CPU information |
| `nproc` | Display available processing units |
| `df -h` | Check filesystem usage |
| `lsblk` | Inspect disk and partition layout |

## Git & GitHub Experience

- Repository creation and management.
- Local repository cloning.
- Branch creation and management.
- File staging and commits.
- Pushing local changes to GitHub.
- Pulling remote repository updates.
- Pull request creation, review, and merging.
- Personal access token authentication.
- Markdown technical documentation.

## Skills Developed

- Linux command-line navigation.
- Server resource monitoring.
- CPU architecture identification.
- Filesystem and storage inspection.
- Virtual machine deployment and configuration.
- SSH remote administration.
- NAT and port forwarding.
- Version control and collaborative workflows.
- Technical documentation.

## Project Documentation

- [Linux Administration](./Linux/)
- [Ubuntu Server Documentation](./Linux/ubuntu-server.md)
- [Networking Fundamentals](./Networking/)

## Future Development

- Advanced Linux system administration.
- User and group management.
- File permissions and access controls.
- Network troubleshooting.
- Windows Server deployment.
- Active Directory administration.
- PowerShell and Bash scripting.
- Cybersecurity and system hardening.
- IT infrastructure automation.

---

*Committed to continuous learning, technical excellence, and professional growth.*
