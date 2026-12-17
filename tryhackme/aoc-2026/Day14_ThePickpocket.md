# Day-14: The Pickpocket [Malware Analysis]

## Theory

- **Malware** is software designed to act against a user’s interests. An information stealer is a type of malware that quietly collects data such as passwords saved in a browser.
- Passwords saved in a browser may be accessible to malware running on the same machine, especially if they are not protected by an additional secret.
- A password manager stores credentials in a vault protected by a master password. If the master password is not stored on the device, stealing the vault file alone may not reveal its contents.
- Multi-factor authentication (MFA) adds another verification step beyond a password and can help protect accounts if a password is stolen.
- Downloading software carefully helps reduce the risk of installing malware disguised as a useful or free application.

## WriteUp

### PS — Problem Statement

McSkidy has quarantined a recovered information-stealing tool in a locked-down practice machine. The machine contains made-up logins for fictional Wareville residents, so the lab can safely demonstrate what the tool does without accessing real browsers or accounts. First, inspect the credentials it can steal from browser storage; then compare that with a resident’s password-manager vault, which requires a master password not stored on the machine.

### Lab Report

#### Task 1: Inspect the recovered tool

1. Open a terminal on the practice machine.
    
2. Change to the quarantined tool’s folder:
    
    ```
    cd ~/recovered-tool
    ```
    
3. List the files:
    
    ```
    ls
    ```
    
4. Identify `peek-passwords.sh` and its helper, `peek-passwords.py`.
    

**Finding:** The quarantined folder contains the shell script `peek-passwords.sh` and helper script `peek-passwords.py`. The lab instructed to run the shell script.

#### Task 2: Check browser-saved credentials

1. Run:
    
    ```
    ./peek-passwords.sh
    ```
    
2. Review the output for the fictional residents’ saved logins.
    
3. Identify the room flag shown in one resident’s password entry.
    

**Finding:** The script prints browser-saved usernames and passwords in plain text. The screenshot shows credentials for fictional Wareville sites, but does not show the room flag clearly enough to transcribe reliably.

#### Task 3: Test the password-manager vault

1. Run the tool against the password-manager vault:
    
    ```
    ./peek-passwords.sh --target vault
    ```
    
2. Review the result.
    

**Finding:** The vault is locked and requires a master password that is not stored on the machine; the tool reports that nothing was stolen.

#### Task 4: Review the protective measures

1. Compare browser-stored credentials with credentials kept in a password-manager vault.
2. Review the lab’s recommendations to use a password manager, enable MFA, and download software carefully.

**Finding:** A vault protected by a separate master password prevents this tool from reading its contents from the machine alone. The lab also highlights MFA and cautious downloads as protective habits.