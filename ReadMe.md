# Debian Login & System Identifiers Guide

## Instructions

1. **Start the VM** to boot the previously installed Debian system.

2. For **both a user and the superuser (root)**, perform the following steps:
    - Login in the console.
    - Clear the console using the keyboard shortcut.
    - Change the password to: `michelle`
    - Show the command history using five keystrokes or less (using autocompletion).
    - Log out using the keyboard shortcut.

---

## Console Tasks

- **Login as root** on the third Linux console.
- **Check Internet connectivity**:
    - Run: `ping google.com`
    - Interrupt after a few hops with: <kbd>Ctrl</kbd> + <kbd>C</kbd>

---

## System Identifiers

Behind every name in a computer system, there is a number (ID, index, address, etc):

| Type         | Name/Address         | Number/ID         |
|--------------|---------------------|-------------------|
| User ID      | root                | 0                 |
|              | student             | 1000              |
| IP Address   | google.com          | 216.58.214.14     |
|              |                     | 3627734542        |
|              | tencent.com         | 117.169.101.44    |
|              |                     | 1974035756        |
| File Inode   | /etc/fstab          | 44696029          |
|              | .profile            | 59639363          |
| Port         | HTTP                | 80                |
|              | HTTPS               | 443               |
| Process ID   | cron                | 254               |

> Names are human-readable, but behind the scenes they are converted into unique numbers in their namespace.

- A domain name can have several IP addresses, but an IP address can only identify one domain name.
- Several processes may have the same name, but a PID identifies a single process.

---

## Useful Commands

- **Get the inode of a specific file:**
  ```bash
  ls -i /path/to/file
  ```