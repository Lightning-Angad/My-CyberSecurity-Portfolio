# ==🟣Mod1 - Start Your CyberSecurity Journey==

## > ==🔵Offensive Security Intro==

## > ==🔵Defensive Security Intro==

## > ==🔵Search Skills==

### => Introduction
### => Shodan
Shodan is often described as a search engine for the Internet of Things (IoT), but that undersells it. Shodan continuously scans the internet, searching for networking equipment, industrial control systems, traffic cameras, and virtually anything else with a public network connection to see what's running and where.
### => VirusTotal
VirusTotal collates results from over 70 antivirus engines and website scanners into a single interface. Submit a file, a URL, a domain, or a file hash. VirusTotal will tell you whether any of those engines have flagged it as malicious or not.
### => Vulnerable Databases
The Common Vulnerabilities and Exposures (CVE) programme is the closest thing the industry has to a universal dictionary of known vulnerabilities.
Each confirmed vulnerability is assigned a unique identifier in the format CVE-YEAR-NUMBER, such as CVE-2025-55182. If the vulnerability is impactful enough, it may even get a moniker. You may have heard of vulnerabilities such as Heartbleed, React2Shell, and Log4Shell. These vulnerabilities are given a score (CVSS) based on a variety of factors, such as:
- Impact - What damage can this vulnerability lead to?
- Complexity - Is the vulnerability easy to exploit or not?
- Availability - How likely is it that someone can exploit this?
### => Technical Documentation
### => GitHub

---
---
---
# ==🟣Mod2 - Linux Fundamentals==

## > ==🔵Linux Fundamentals Pt-1==
### => Introduction
### => A Bit of Background on Linux
### => Interacting With Your First Linux Machine
### => Running Your First Few Commands
- `echo`
- `whoami`
### => Interacting with the FileSystem
- `ls`
- `cd`
- `cat`
- `pwd`
### => Searching for Files
- `find -name filename.extension`
- `find -name *.extension`
- `grep "searching-item" filename.extension`
### => An Introduction to Shell Operators
- `&`: Runs commands in the background of your terminal.
- `&&`: Combines multiple commands together in one line of your terminal.
- `>`: A redirector - takes the output from a command (such as using cat to output a file) and directs it elsewhere.
- `>>`: Does the same as `>` but appends the output rather than replacing it (nothing is overwritten).
### => Conclusions and Summaries

---
---
## > ==🔵Linux Fundamentals Pt-2==
### => Introduction
### => Accessing Linux Machine using SSH
- **SSH (Secure Shell)**: A protocol for secure remote connection to Linux machines, encrypting data during transmission.
- **Connection command**: `ssh username@ip-address`
### => Introduction to Flags and Switches
- `ls -a`: Lists all files, including hidden ones.
- `--help`: Displays available options for a command.
- `man <command>`: Opens the manual page for detailed documentation.
- **Navigation**: Use arrow keys in `man` pages; press `q` to exit.
- `-h`: Displays output in a human-readable format.
### => File System Interaction
- `touch <file>`: Creates a new file.
- `mkdir <directory>`: Creates a new folder.
- `rm <file>`: Removes a file.
- `rm -r <directory>`: Removes a directory.
- `cp <source> <dest>`: Copies files.
- `mv <source> <dest>`: Moves or renames files.
- `file <filename>`: Identifies the file type.
- `cat <file>`: Displays file contents.
### => Permission 101
- `ls -l`: Displays detailed file permissions.
- **Structure**: Owner, Group, and Others.
- **Permissions**: `r` (read), `w` (write), `x` (execute).
- **Switching users**: Use the `su` command to change the current user session.
### => Common Directories
- `/etc`: Contains system configuration files.
- `/var`: Stores variable data, such as system logs.
- `/root`: The home directory for the root user.
- `/tmp`: Stores temporary files that are cleared upon system reboot (volatile like RAM).
### => Conclusions and Summaries

---
---
## > ==🔵Linux Fundamentals Pt-3==
### => Introduction
### => Connection
- **Command**: `ssh tryhackme@[IP_Address]`
### => Terminal Text Editor
```
tryhackme@linux3:/tmp# nano myfile
GNU nano 4.8                     myfile                     Modified

Hello TryHackMe
I can write things into "myfile"

^G Get Help  ^O Write Out ^W Where Is  ^K Cut Text  ^J Justify   ^C Cur Pos   M-U Undo    M-A Mark Text
^X Exit      ^R Read File ^\ Replace   ^U Paste Text ^T To Spell  ^_ Go To Line  M-E Redo    M-6 Copy Text
```
### => Downloading & Uploading Files
- **Downloading**: Use `wget [URL]` to fetch files.
- **Transferring**: Use `scp` (secure copy) for file movement between machines.
- **Serving**: Use `python3 -m http.server` to host files from the current directory.
### => Processes 101
- **View processes**: `ps` (current session), `ps aux` (system-wide), `top` (real-time monitoring).
- **Managing processes**: `kill [PID]` to stop them. Signals include SIGTERM (clean) and SIGKILL (instant).
- **Backgrounding**: Use `&` after a command to run in the background; `fg` to bring it back to the foreground.
### => Automation
- Use `crontab -e` to schedule automated tasks.
- **Format**: `[Minute] [Hour] [Day] [Month] [Day of Week] [Command]`
### => Package Management
- APT (Advanced Package Tool) manages software installations.
- Includes adding GPG keys for authenticity, updating repositories, and installing/removing software.
### => Logs
- Located in `/var/log`.
- Essential for investigating system health, authentication attempts, and web server (Apache) access/error logs.
### => Conclusions and Summaries

---
---
---
# ==🟣Mod3 - Windows and AD Fundamentals==

## > ==🔵Windows Fundamentals Pt-1==
hii

---
---

