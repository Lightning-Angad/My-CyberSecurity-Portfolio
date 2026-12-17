# Day-10: Let Myself In [Web - SQLi]

## Theory

- **Authentication bypass** occurs when an application grants access without valid credentials because of a flaw in its login process.
- **SQL injection (SQLi)** happens when an application inserts untrusted input into a database query as executable SQL instead of treating it only as data.
- A tautology is a condition that is always true. If injected into a vulnerable login query, it can make the query match records without validating the intended username and password.
- **Parameterized queries** keep user input separate from SQL command structure, preventing input from changing the query’s logic.
- Password checks and other authentication decisions must be enforced by the server using safe query construction; showing a query preview can expose how user input is handled.

## WriteUp

### PS — Problem Statement

The GET Bandits have been probing Wareville’s web endpoints, and McSkidy needs to anticipate their next move. Their target is the Bank of Wareville login portal. The lab demonstrates how SQL injection can alter a vulnerable login query and bypass authentication, then compares the vulnerable approach with parameterized queries that treat input as data.

### Lab Report

#### Task 1: Understand SQL injection and authentication bypass

1. Review how a typical login query checks for a matching username and password.
2. Observe how unsanitized input can change the query’s logic.
3. Note how a condition that is always true can bypass the intended credential check.

**Finding:** If user input is concatenated directly into a SQL query, an attacker may alter its conditions and gain access without valid credentials.

#### Task 2: Inspect the Bank of Wareville login

1. Open the site using **View Site**.
2. Review the login form and the live **Query Preview** panel.
3. Enter ordinary values and observe where they appear in the generated SQL query.

**Finding:** The portal exposes a live preview of the SQL query, making it possible to see how submitted input affects the query structure.

#### Task 3: Bypass the login

1. Experiment with input in the username and/or password fields.
2. Watch the query preview and identify when the query logic changes.
3. Submit the form once the altered query bypasses the credential check.

**Finding:** The login is bypassed and the Bank of Wareville admin dashboard opens without a valid password and the flag from here.

#### Task 4: Review the safer implementation

1. Compare the vulnerable query with the secure example on the dashboard.
2. Review how the parameterized query separates SQL structure from user-supplied values.

**Finding:** The vulnerable query concatenates input into SQL, while the secure version uses parameters so the database treats submitted values as data rather than executable SQL.