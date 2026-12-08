<div align="center">

# `Mod1- Start Your CyberSecurity Journey`

</div>

<div align="center">

**<mark style="background-color:lightgray">\<Offensive Security Intro\></mark>**

</div>

<div align="center">

\<///////……………………..\\\\\\\\\\\\\\\>

</div>

<div align="center">

**<mark style="background-color:lightgray">\<Defensive Security Intro\></mark>**

</div>

<div align="center">

\<///////……………………..\\\\\\\\\\\\\\\>

</div>

<div align="center">

**<mark style="background-color:cyan">\<Search Skills\></mark>**

</div>

- **<u>Introduction</u>**
- **<u>Shodan</u>**

Shodan is often described as a search engine for the Internet of Things (IoT), but that undersells it. Shodan continuously scans the internet, searching for networking equipment, industrial control systems, traffic cameras, and virtually anything else with a public network connection to see what's running and where.

- **<u>VirusTotal</u>**

VirusTotal collates results from over 70 antivirus engines and website scanners into a single interface. Submit a file, a URL, a domain, or a file hash. VirusTotal will tell you whether any of those engines have flagged it as malicious or not.

- **<u>Vulnerable Databases</u>**

The Common Vulnerabilities and Exposures (CVE) programme is the closest thing the industry has to a universal dictionary of known vulnerabilities.

Each confirmed vulnerability is assigned a unique identifier in the format CVE-YEAR-NUMBER, such as CVE-2025-55182. If the vulnerability is impactful enough, it may even get a moniker. You may have heard of vulnerabilities such as Heartbleed, React2Shell, and Log4Shell. These vulnerabilities are given a score (CVSS) based on a variety of factors, such as-

* Impact - What damage can this vulnerability lead to?
* Complexity - Is the vulnerability easy to exploit or not? 
* Availability - How likely is it that someone can exploit this?

- **<u>Technical Documentation</u>**
- **<u>GitHub</u>**

---

<div align="center">

# `Mod2- Linux Fundamentals`

</div>

<div align="center">

**<mark style="background-color:cyan">\<Linux Fundamentals Pt-1\></mark>**

</div>

- **<u>Introduction</u>**
- **<u>A Bit of Background on Linux</u>**
- **<u>Interacting With Your First Linux Machine</u>**
- **<u>Running Your First Few Commands</u>**
    - `echo`
    - `whoami`
- **<u>Interacting with the FileSystem</u>**
    - `ls`
    - `cd`
    - `cat`
    - `pwd`
- **<u>Searching for Files</u>**
    - `find -name filename.extension`
    - `find -name * .extension`
    - `grep “searching-item” filename.extension`
- **<u>An Introduction to Shell Operators</u>**
    - &	: This operator allows you to run commands in the background of your terminal.
    - &&	: This operator allows you to combine multiple commands together in one line of your terminal.
    - \>	: This operator is a redirector - meaning that we can take the output from a command (such as using cat to output a file) and direct it elsewhere.
    - \>\>	: This operator does the same function of the \> operator but appends the output rather than replacing (meaning nothing is overwritten).
- **<u>Conclusions and Summaries</u>**

<div align="center">

**<mark style="background-color:cyan">\< Linux Fundamentals Pt-2\></mark>**

</div>

- **<u>Introduction</u>**
- **<u>Accessing Linux Machine using SSH</u>**
    - **SSH (Secure Shell)**:- A protocol for secure remote connection to Linux machines, encrypting data during transmission.
    - **Connection Command**:- `ssh username@ip-address`.
- **<u>Introduction to Flags and Switches</u>**
    - `ls -a`: Lists all files, including hidden ones.
    - `--help`: Displays available options for a command.
    - `man <command>`: Opens the manual page for detailed documentation.
    - **Navigation**: Use arrow keys in \`man\` pages; press \`q\` to exit.
    - `-h`: Displays output in a human-readable format.
- **<u>FileSystem Interaction</u>**
    - `touch <file>`: Creates a new file.
    - `mkdir <directory>`: Creates a new folder.
    - `rm <file>`: Removes a file.
    - `rm -r <directory>`: Removes a directory.
    - `cp <source> <dest>`: Copies files.
    - `mv <source> <dest>`: Moves or renames files.
    - `file <filename>`: Identifies the file type.
    - `cat <file>`: Displays file contents.
- **<u>Permission 101</u>**
    - `ls -l`: Displays detailed file permissions.
    - **Structure**: Owner, Group, and Others.
    - **Permissions**: `r` (read), `w` (write), `x` (execute).
    - **Switching Users**: Use the `su` command to change the current user session.
- **<u>Common Directories</u>**
    - `/etc`: Contains system configuration files.
    - `/var`: Stores variable data, such as system logs.
    - `/root`: The home directory for the root user.
    - `/tmp`: Stores temporary files that are cleared upon system reboot (volatile like RAM).
- **<u>Conclusions and Summaries</u>**

<div align="center">

**<mark style="background-color:cyan">\< Linux Fundamentals Pt-3\></mark>**

</div>

- **<u>Introduction</u>**
- **<u>Connection</u>**
    - Deploying the Linux machine and connecting via SSH from the AttackBox.
    - **Command**: `ssh tryhackme@[IP_Address]`.

- **<u>Terminal Text Editor</u>**

    ```
    tryhackme@linux3:/tmp# nano myfile
    GNU nano 4.8                     myfile                     Modified

    Hello TryHackMe
    I can write things into "myfile"

    ^G Get Help  ^O Write Out ^W Where Is  ^K Cut Text  ^J Justify   ^C Cur Pos   M-U Undo    M-A Mark Text
    ^X Exit      ^R Read File ^\ Replace   ^U Paste Text ^T To Spell  ^_ Go To Line  M-E Redo    M-6 Copy Text
    ```

- **<u>Downloading & Uploading Files</u>**
    - **Downloading**: Use `wget [URL]` to fetch files.
    - **Transferring**: Use `scp (secure copy)` for file movement between machines.
    - **Serving**: Use `python3 -m http.server` to host files from the current directory.
- **<u>Processes 101</u>**
    - **View processes**: `ps` (current session), `ps aux` (system-wide), `top` (real-time monitoring).
    - **Managing processes**: `kill` `[PID]` to stop them. Signals include SIGTERM (clean) and SIGKILL (instant).
    - **Backgrounding**: Use & after a command to run in the background; `fg` to bring it back to the foreground.
- **<u>Automation</u>**
    - Use `crontab -e` to schedule automated tasks.
    - **Format**: \[Minute\] \[Hour\] \[Day\] \[Month\] \[Day of Week\] \[Command\].
- **<u>Package Management</u>**
    - APT (Advanced Package Tool) manages software installations.
    - Includes adding GPG keys for authenticity, updating repositories, and installing/removing software.
- **<u>Logs</u>**
    - Located in `/var/log`.
    - Essential for investigating system health, authentication attempts, and web server (Apache) access/error logs.
- **<u>Conclusions and Summaries</u>**

---

<div align="center">

# `Mod3- Windows and AD Fundamentals`

</div>

<div align="center">

**<mark style="background-color:cyan">\<Windows Fundamentals Pt-1\></mark>**

</div>

///

---
