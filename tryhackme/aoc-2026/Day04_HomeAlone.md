# Day-04: Home Alone [Linux CLI]

## Theory

- `pwd` prints the current working directory, while `ls` lists its contents. The `-l` option shows details such as permissions and size, and `-a` includes hidden files.
- `whoami` displays the current user; `hostname` displays the machine’s network name. `uptime -p` gives a readable summary of how long the system has been running.
- `lsb_release -a` reports Linux distribution details. `free -h` and `df -h` show memory and disk usage in human-readable units.
- `systemctl status` shows overall service manager status; `systemctl status <service>` shows the state of a specific service, such as Apache.
- `cd` changes directories. Apache’s default web content location is commonly `/var/www/`.
- A Bash script is a file of shell commands, often ending in `.sh`. Piping with `|` passes one command’s output to another; for example, `cat file | less` lets you scroll through a file.

## WriteUp

### PS — Problem Statement

McSkidy has found an old machine and is trying to determine what it is, how long it has been running, and what it contains. A note suggests it may be a forgotten web project. Inspect the machine using Linux command-line tools, check its basic system health and services, then investigate the web directory and script to reveal the secret.

The provided environment is already set up. You can start the target machine and use the split-screen session, which logs you in automatically, or connect over SSH using the supplied credentials.

### Lab Report

#### Task 1: Identify the user, host, and working directory

1. Run `pwd` to print the current directory.
2. Run `ls` to list its contents.
3. Run `whoami` to identify the logged-in user.
4. Run `hostname` to identify the machine.

**Finding:** The working directory is `/home/mcskidy`, the logged-in user is `mcskidy`, and the host is `ECTO1-WEB`. The home directory contains `notes.txt`.

#### Task 2: Check system age and health

1. Run `uptime -p` to check how long the machine has been running.
2. Run `lsb_release -a` to identify the Linux distribution and version.
3. Run `free -h` to review memory usage.
4. Run `df -h` to review disk usage.

**Finding:** The machine has been running for **397 days, 16 hours, and 51 minutes**. It runs **Ubuntu 24.04.4 LTS**; the root filesystem is **88% used**, with **2.5 GB available**.

#### Task 3: Inspect system services

1. Run `systemctl status` to review the overall system status.
2. Run `systemctl status apache2` to check the Apache web server service.

**Finding:** The overall system state is shown as **degraded**, with one failed unit. Apache is enabled and running.

#### Task 4: Inspect the web project and script

1. Change to Apache’s web directory with `cd /var/www/`.
2. Run `ls` to find the project directory, then change into it.
3. Run `ls` again to list the project files.
4. View the script with `cat call-ecto1.sh | less`.
5. Scroll through the script to inspect its contents and identify the secret it reveals.

**Finding:** The project is in `/var/www/ecto1`; it contains `call-ecto1.sh`, `index.html`, and `quotes.txt`. The script reveals the secret.