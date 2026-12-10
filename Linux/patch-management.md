# Linux Patch Management

## Project Overview

Performed routine system maintenance and package updates on an Ubuntu Server to improve system security, stability, and reliability.

## Lab Environment

- Operating System: Ubuntu Server 24.04.5 LTS
- Hostname: ubuntu-server-pc
- Architecture: x86_64
- Virtualization: Oracle VirtualBox
- Remote Administration: OpenSSH via Windows PowerShell
- Maintenance Date: December 10, 2026

## Maintenance Procedure

### 1. Refresh Package Information

Command: `sudo apt update`

Refreshed the package index and identified 40 packages available for upgrade.

### 2. Review Available Updates

Command: `apt list --upgradable`

Reviewed available package versions before installing updates.

### 3. Install Package Updates

Command: `sudo apt upgrade`

- 39 packages upgraded
- 7 standard LTS security updates included
- 0 packages removed
- 1 package deferred due to phased updates (tmux)

### 4. Verify System Services

Command: `systemctl --failed`

Confirmed that no systemd units were in a failed state.

### 5. Reboot the Server

Command: `sudo reboot`

Restarted the server and successfully re-established the SSH connection.

### 6. Post-Maintenance Verification

Commands executed:

- `uptime`
- `systemctl --failed`
- `apt list --upgradable`

Results:

- Server successfully restarted.
- SSH connectivity restored.
- Zero failed systemd units.
- One phased package update remaining.

## Skills Developed

- Linux package management
- Security patch management
- System maintenance
- Service health verification
- Remote server administration
- Post-maintenance validation
- Technical documentation

## Project Status

Completed successfully. One phased package update remains pending.
1~Xx							xxxXX# Linux Patch Management
