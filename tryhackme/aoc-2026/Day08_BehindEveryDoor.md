# Day-08: Behind Every Door [Web Directory Brute-Forcing]

## Theory

- Websites often contain folders and files that are not linked from the homepage. If their addresses are predictable, they may still be accessible directly.
- **Directory brute-forcing** tests a list of common paths against a website to discover existing folders or files.
- A **dictionary attack** tries likely names from a wordlist, while **pure brute-force** tries every possible combination. Dictionary attacks are usually faster when the target uses common names.
- Gobuster’s directory mode (`dir`) can check a target URL using a wordlist (`-w`). The `-x` option adds file extensions to the names being checked.
- HTTP status codes help interpret results: **200** means the resource was found, **301** indicates a redirect, and **403** means access is forbidden.
- Publicly exposed configuration files can reveal sensitive information, including application credentials, and may allow access to administrative areas.

## WriteUp

### PS — Problem Statement

The GET Bandits may be behind the phishing website and the wider operation. McSkidy investigates the Wareville Gazette, whose public homepage shows no staff login or admin panel. The lab uses Gobuster to search for hidden website paths and exposed files, then uses discovered configuration information to access the Gazette’s staff portal.

### Lab Report

#### Task 1: Understand hidden website paths

1. Open the Gazette homepage at the target machine’s IP address.
2. Review why a website may have folders or files that are not linked from its homepage.
3. Compare dictionary attacks, which try likely names, with pure brute-force, which tries every combination.

**Finding:** The public homepage does not link to a staff login or admin panel, but hidden paths may still be reachable directly.

#### Task 2: Find hidden directories

1. Open a terminal on the AttackBox.
    
2. Run Gobuster with the supplied target and common directory wordlist:
    
    ```
    gobuster dir -u http://10.49.128.41 -w /usr/share/wordlists/dirb/common.txt
    ```
    
3. Review the results and their HTTP status codes.
    
4. Visit the discovered `/admin` path in the browser.
    

**Finding:** Gobuster finds `/admin` with a **301** redirect to `/admin/`. The path opens the Gazette staff login page. The scan also reports other paths, including entries with **403** responses.

#### Task 3: Search for exposed configuration files

1. Run Gobuster again, adding the `env` extension:
    
    ```
    gobuster dir -u http://10.49.128.41 -w /usr/share/wordlists/dirb/common.txt -x env
    ```
    
2. Review the results for configuration files.
    
3. Open the discovered `config.env` file directly in the browser.
    

**Finding:** The scan finds `config.env`, which is publicly readable and contains the Gazette CMS username and password.

#### Task 4: Access the staff portal

1. Return to the `/admin/` login page.
2. Enter the credentials found in `config.env`.
3. Log in to the staff dashboard.

**Finding:** The credentials provide access to the Gazette staff dashboard and got the flag from there.