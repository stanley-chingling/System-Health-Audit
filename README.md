# System Health Audit Script

A Bash-based system diagnostic utility developed as part of the Google IT Support Professional Certificate. This script automates the retrieval of critical system specifications to help IT Support Specialists quickly identify performance bottlenecks and security vulnerabilities.

## What It Does

This script performs a comprehensive health check on Linux systems by gathering:

- **CPU & Uptime**: System load and time since last reboot
- **RAM/Memory Usage**: Active memory consumption to detect potential shortages
- **Disk Storage**: Available space to prevent update failures and system crashes
- **Security & User Access**: Current user verification and recent login attempts

## Why It Matters

In an IT Support role, quickly identifying hardware bottlenecks is essential for reducing system downtime. A disk at 97% capacity (as discovered during testing) can stop OS updates, crash applications, and corrupt data. Proactive monitoring prevents these issues before they impact users.

## Commands Used

| Component | Command | Purpose |
|-----------|---------|---------|
| CPU | `uptime` | Check system load and uptime |
| RAM | `free -m` | Identify memory shortages |
| Disk | `df -h` | Check available storage space |
| Users | `who`, `last` | Verify authorized access |

## Troubleshooting Framework Applied

This project follows the standard 6-step troubleshooting methodology:
1. **Gather Information** - Collect system metrics
2. **Identify Obvious Causes** - Check disk space, memory, CPU load
3. **Test Theories** - Run diagnostic commands
4. **Develop Plan** - Prioritize fixes based on severity
5. **Implement Solution** - Clean logs, free space, restart services
6. **Document & Prevent** - Record findings for future reference

## What I Learned

- Linux system diagnostics and command-line navigation
- How hardware components interact with the operating system
- The importance of proactive maintenance over reactive break-fix
- Security auditing: identifying unauthorized user accounts

## Usage

```bash
chmod +x hardware_audit.sh
./hardware_audit.sh

Environment
 • Platform: Linux (Alpine/ISH Environment)
 • Shell: Bash
 • Date: February 2026
