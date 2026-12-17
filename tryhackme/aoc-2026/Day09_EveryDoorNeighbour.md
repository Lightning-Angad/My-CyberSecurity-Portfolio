# Day-09: Every Door Neighbour [Web IDOR]

## Theory

- **IDOR** (Insecure Direct Object Reference) occurs when an application uses a user-controlled identifier to access an object but fails to check whether the signed-in user is authorized to view it.
- Web addresses can include query parameters after `?`, written as name-value pairs such as `user_id=54`. Changing a parameter may make the server return a different user’s information.
- **Enumeration** means systematically trying identifiers, such as sequential account numbers, to discover accessible records.
- Authentication confirms who has signed in; authorization checks what that user is allowed to access. A valid login does not by itself grant permission to view every account.

## WriteUp

### PS — Problem Statement

McSkidy investigates a flaw in the Wareville Gazette subscriber portal. After signing in with her own subscriber details, she sees her account information in a page whose address includes a user ID. The lab demonstrates how changing that number can expose other subscribers’ private details, and how sequential account IDs may allow accounts to be enumerated. The final target is the Gazette’s head of security account and its private notes.

### Lab Report

#### Task 1: Sign in and inspect your account

1. Sign in to the subscriber portal using McSkidy’s credentials: `mcskidy:h0meAl0ne2026`.
2. Review the account page and the information shown.
3. Inspect the address bar and note the `user_id` value in the URL.

**Finding:** McSkidy’s account page shows her subscriber reference as **54**, along with her email, delivery address, subscription, and private account notes. The URL uses `account.php?user_id=54`.

#### Task 2: Change the account ID

1. Click the address bar.
2. Change the `user_id` value from `54` to a different number and load the page.
3. Observe whether the portal displays a different subscriber’s account information.

**Finding:** Changing the ID loads another subscriber’s details, including private account notes. The server does not properly check that the requested account belongs to the signed-in user.

#### Task 3: Enumerate accounts and inspect the target

1. Try additional account numbers to observe how the returned account changes.
2. Work down to `user_id=1`, as directed by the lab.
3. Review the head of security’s account notes for the flag and information about what has been happening in Wareville.

**Finding:** Sequential account IDs expose other Gazette subscriber records. Account `user_id=1` belongs to the Gazette’s head of security and contains a flag in the private notes.