# Day-01: Who’s Home [User Accounts-Windows]

## Theory

- A Windows user account identifies a person or service on a computer and keeps that account’s files, settings, and desktop separate from other users.
- Standard users can run apps and manage their own files. Administrators have broader control, including changing system settings and managing other accounts.
- Windows uses groups to assign permissions. Membership in the **Administrators** group grants elevated privileges; membership in **Users** indicates a standard account.
- Built-in accounts such as **Administrator** and **Guest** may exist even when they are not used. Unused or suspicious accounts should be reviewed and, when appropriate, disabled rather than deleted.
- **Local Users and Groups** shows accounts and group membership. An account’s **General** properties include the **Account is disabled** checkbox.
- **Event Viewer** records security events. Event ID **4720** indicates that a user account was created; Event ID **4624** indicates a successful logon.
- Group membership changes may not take effect until the user logs on again.

## WriteUp

### PS — Problem Statement

The Wareville Workstation may have an unwanted guest account. McSkidy needs to identify which accounts have access to the machine, determine which accounts have administrator privileges, and review account creation and logon activity to find suspicious users. Notices and email on the workstation may explain why a suspect account was present. Once the account with no valid explanation is identified, it should be disabled without deleting it.

The lab uses an eLfos workstation. The connection card indicates that no AttackBox or separate VM startup is needed, a split screen and direct site link are available, and credentials for a direct RDP, VNC, or SSH connection are not provided.

### Lab Report

#### Task 1: Review the accounts

1. Open the Wareville Workstation using **View Site** and click **Power On**.
2. Open **Local Users and Groups** from the desktop.
3. Select **Users** and note the accounts listed on the machine.
4. Open an account’s **Properties** and review the **General** tab, including whether **Account is disabled** is checked.

#### Task 2: Check administrator membership

1. In **Local Users and Groups**, open **Groups**.
2. Open **Administrators** and note its members.
3. Treat accounts in this group as having elevated privileges.

#### Task 3: Find newly created accounts

1. Open **Event Viewer** from the desktop.
2. In the **Security** log, select **Filter Current Log…**.
3. Enter **4720** in the **Event ID** field and select **OK**.
4. Review each matching event’s details to identify the account that was created.

#### Task 4: Find accounts that logged in last night

1. In the Security log, select **Filter Current Log…** again.
2. Change the Event ID to **4624** and select **OK**.
3. Review the account names for successful logons between the workstation’s emptying at **18:00 on 30 Nov** and McSkidy’s own logon at **08:00 on 1 Dec**.
4. Note the lab’s date format: **01/12/2026** means **1 December 2026**.

#### Task 5: Check the suspects’ explanations

1. Consider each account identified from the account creation and logon events a suspect.
2. Open **Notice Board** and **Mail** from the desktop.
3. Look for a reason that explains each suspect’s presence. A suspect with a valid explanation is considered innocent; the account with no explanation is the unwanted guest.

#### Task 6: Disable the unwanted account

1. Return to **Local Users and Groups** and open the suspicious account’s **Properties**.
2. On the **General** tab, check **Account is disabled**.
3. Select **Apply**. The lab indicates that choosing the wrong account triggers a warning and reverses the change.